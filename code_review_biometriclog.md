# Code Review: `GetPagedEmployeeAttenadance`

> [!NOTE]
> Review scope: [BiometricLogService.cs](file:///c:/CogainProject/cogain-core/backend/src/Services/HR/HR.Services/Implement/HR/BiometricLogService.cs#L190-L330), [BiometricLogDto.cs](file:///c:/CogainProject/cogain-core/backend/src/BuildingBlocks/Shared/Dto/HR/BiometricLogDto.cs), [IBiometricLogService.cs](file:///c:/CogainProject/cogain-core/backend/src/Services/HR/HR.Services/Interface/HR/IBiometricLogService.cs)

---

## 1. 🐛 Bugs & Logic Errors

### 1.1. Typo trong tên method
Tên `GetPagedEmployeeAttenadance` bị sai chính tả → `Attenadance` thay vì `Attendance`. Ảnh hưởng cả interface, service, và controller nếu có. Nên sửa sớm trước khi có nhiều consumer gọi.

### 1.2. `daysCount` Week = 6, nhưng loop chạy 0..5 → mất ngày thứ 7

```csharp
var daysCount = eTime == ETimeUnit.Week ? 6 : DateTime.DaysInMonth(...);
for (int i = 0; i < daysCount; i++) // Chỉ chạy 6 lần cho Week (0→5)
```

Một tuần có **7 ngày**, `daysCount` nên là `7` nếu intent là hiển thị cả tuần (CN → T7). Nếu logic nghiệp vụ đúng là bỏ CN thì cần comment rõ.

### 1.3. `isWorker == false && !orgId` → filter `!x.Offices.Any()`

```csharp
query.Where(x => !x.Offices.Any()); // Line 223
```

Logic này trả về NV **không có bất kỳ office nào**, có vẻ sai ý định. So sánh với nhánh `isWorker == true` dùng `x.Workers.Any()` (có worker). Có thể ý muốn là `x.Offices.Any()` (có office, không lọc theo org)?

### 1.4. `periodStart` tính sai cho locale non-US

```csharp
date.AddDays(-(int)date.DayOfWeek) // DayOfWeek.Sunday = 0
```

`DayOfWeek.Sunday = 0` → nếu `date` là Chủ Nhật, `periodStart = date` (đúng cho US: tuần bắt đầu từ CN). Nhưng ở VN/EU, tuần bắt đầu từ **Thứ Hai**. Cần xác nhận nghiệp vụ.

---

## 2. ⚡ Performance Issues

### 2.1. Load toàn bộ Employee entity vào RAM

```csharp
var employees = await finalQuery.ToListAsync(); // Line 265
```

Đang load **toàn bộ Employee entity + includes** vào RAM, nhưng cuối cùng chỉ dùng `Id, Code, Name, EnrollNo`. Rất tốn memory nếu Employee có nhiều navigation properties.

**Fix**: Nếu chỉ cần 4 field → project trước khi `ToListAsync()`:

```csharp
var employees = await finalQuery
    .Select(e => new { e.Id, e.Code, e.Name, e.EnrollNo })
    .ToListAsync();
```

> [!WARNING]
> Tuy nhiên nếu `includeString` dùng cho mục đích khác (filter phía autoFilterService cần navigation), thì cần giữ nguyên. Đánh giá lại `includeString` có thực sự cần thiết trong context này không.

### 2.2. Load toàn bộ BiometricLog entity vào RAM

```csharp
var logs = await _repository.Query(...)
    .ToListAsync(); // Line 272-273
```

Tương tự, chỉ dùng `EnrollNo, Record, MachineNo` nhưng load toàn bộ entity. Nên project:

```csharp
var logs = await _repository.Query(x => enrollNos.Contains(x.EnrollNo) 
        && x.Record >= periodStart && x.Record < periodEnd)
    .Select(x => new { x.EnrollNo, x.Record, x.MachineNo })
    .ToListAsync();
```

### 2.3. Double loop O(N × D) scan trên `empLogs`

```csharp
for (int i = 0; i < daysCount; i++)
{
    var dayRecords = empLogs
        .Where(x => x.Record >= dayStart && x.Record < dayEnd) // Full scan mỗi ngày
```

Mỗi employee loop qua toàn bộ `empLogs` × `daysCount` lần. Khi data lớn (VD: 30 ngày × hàng trăm logs/NV), hiệu năng kém.

**Fix**: Group logs theo ngày 1 lần rồi lookup:

```csharp
var empLogsByDay = empLogs.ToLookup(x => (x.Record - periodStart).Days);
for (int i = 0; i < daysCount; i++)
{
    var dayRecords = empLogsByDay[i]
        .Select(x => new AttendanceRecordDto { Record = x.Record, MachineNo = x.MachineNo })
        .OrderBy(x => x.Record)
        .ToList();
}
```

### 2.4. `enrollNos.Contains()` trong SQL query

```csharp
_repository.Query(x => enrollNos.Contains(x.EnrollNo) && ...)
```

Nếu `enrollNos` lớn (hàng trăm), EF sẽ generate SQL `WHERE EnrollNo IN (...)` rất dài. Không phải bug nhưng cần monitor. PageSize thường nhỏ (10-50) nên chấp nhận được.

---

## 3. 🏗️ SOLID Violations

### 3.1. **Single Responsibility Principle (SRP)** — Vi phạm nặng

Method `GetPagedEmployeeAttenadance` đang làm **quá nhiều việc** trong ~140 dòng:

1. Include mapping
2. Build Employee query + org filter
3. Tính period (week/month)  
4. Sort setup
5. Count + paging
6. Query BiometricLog
7. Transform DTO

Mỗi bước nên được tách thành private method riêng.

### 3.2. **Open/Closed Principle (OCP)** — Vi phạm nhẹ

Logic `ETimeUnit.Week` vs `Month` được hardcode bằng `if/else`. Nếu sau này thêm `Quarter`, `Year` → phải sửa method. Nên dùng strategy pattern hoặc ít nhất tách method tính period:

```csharp
private static (DateTimeOffset Start, DateTimeOffset End, int DaysCount) CalculatePeriod(
    DateTimeOffset date, ETimeUnit eTime)
```

### 3.3. **Interface Segregation (ISP)** — Vi phạm nhẹ

`IBiometricLogService` kế thừa `IBaseService<BiometricLog, ...>` nhưng method `GetPagedEmployeeAttenadance` chủ yếu query **Employee**, không phải BiometricLog. Nghiệp vụ chấm công phân trang theo employee thuộc về **AttendanceService** hoặc **EmployeeAttendanceService** hơn.

### 3.4. **Dependency Inversion (DIP)**

`employeeRepo` inject trực tiếp qua primary constructor thay vì thông qua interface typed `IBaseRepository<Employee>` → OK về DI nhưng service đang phụ thuộc vào **2 repositories** (`_repository` cho BiometricLog + `employeeRepo` cho Employee), signal rõ SRP violation.

---

## 4. 🧹 Clean Code Issues

### 4.1. Mutate input parameter

```csharp
parameters.Sorts = "Code";           // Line 237
parameters.Sorts = parameters.Sorts + ",Id"; // Line 241
```

**Đang mutate object input** → side effect không mong muốn cho caller. Nên tạo bản copy hoặc dùng local variable:

```csharp
var sorts = string.IsNullOrEmpty(parameters.Sorts) ? "Code" : parameters.Sorts;
if (!sorts.Contains("Id", StringComparison.OrdinalIgnoreCase))
    sorts += ",Id";
// Dùng sorts riêng cho AutoFilter, không sửa parameters
```

### 4.2. Magic strings / numbers

```csharp
var daysCount = eTime == ETimeUnit.Week ? 6 : ...
parameters.Sorts = "Code";
"Id"
```

Nên dùng constants:

```csharp
private const string DefaultSortField = "Code";
private const string StableSortField = "Id";
private const int DaysInWeek = 7;
```

### 4.3. Naming inconsistencies

| Issue | Hiện tại | Nên |
|-------|----------|-----|
| Method name typo | `GetPagedEmployeeAttenadance` | `GetPagedEmployeeAttendance` |
| DTO property casing | `dayOfWeek` (camelCase) | `DayOfWeek` (PascalCase per C# convention) |
| Biến `eTime` | Hungarian-ish notation | `timeUnit` |
| `orgId` là string | Parse thủ công | Nhận `Guid?` từ đầu |

### 4.4. Empty line padding thiếu

Các step 1→5 nên có blank line giữa mỗi section cho dễ đọc. Hiện tại các block dính sát nhau.

### 4.5. Redundant code

```csharp
// Line 235-241: Sort check
if (string.IsNullOrEmpty(parameters.Sorts))
    parameters.Sorts = "Code";
if (!parameters.Sorts.Contains("Id", ...))
    parameters.Sorts = string.IsNullOrEmpty(parameters.Sorts) ? "Id" : parameters.Sorts + ",Id";
    //                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ Luôn false vì đã set ở trên
```

Check `string.IsNullOrEmpty` lần 2 ở dòng 241 luôn `false` vì dòng 237 đã đảm bảo không empty.

---

## 5. 🔒 Security & Robustness

### 5.1. `Guid.Parse` có thể throw

```csharp
Guid? parsedOrgId = hasOrg ? Guid.Parse(orgId) : null; // Line 210
```

Nếu `orgId` là string bất kỳ (do client gửi lên) → `FormatException`. Nên dùng `Guid.TryParse`:

```csharp
var parsedOrgId = Guid.TryParse(orgId, out var oid) && oid != Guid.Empty ? oid : (Guid?)null;
```

### 5.2. Catch-all `throw` mà không wrap

```csharp
catch (Exception ex)
{
    _logger.Error(ex, "...");
    throw; // → client nhận raw exception
}
```

Đã log + rethrow → OK cho global exception handler. Nhưng nếu không có middleware catch → client nhận stack trace. Xem xét return `PagedResult.Failure()` hoặc đảm bảo có global exception middleware.

---

## 6. 🏛️ Architecture Concerns

### 6.1. BiometricLogService query Employee — Cross-aggregate

Service này là `BaseService<BiometricLog, ...>` nhưng method chính query **Employee** table và chỉ dùng BiometricLog làm data phụ. Đây là **domain boundary violation**.

**Đề xuất**: Tạo `EmployeeAttendanceService` hoặc đặt method này vào `EmployeeService` (nếu có), inject `IBaseRepository<BiometricLog>` vào đó.

### 6.2. `BeforeGetPagedAsync` được gọi nhưng context sai

```csharp
var newIncludeStringForPaged = await BeforeGetPagedAsync(parameters, includeString);
```

`BeforeGetPagedAsync` là hook của `BaseService<BiometricLog>`, nhưng đang dùng cho Employee query. Hook này có thể modify include cho **BiometricLog** (entity chính), không phải Employee. Potential bug nếu hook được override.

### 6.3. DTO design — `EmployeeDailyAttendanceDto` có 2 field trùng mục đích

```csharp
public List<AttendanceRecordDto> Records { get; set; } = [];        // Dùng cho daily
public List<PagedEmployeeAttendanceResponse> Attendances { get; set; } // Dùng cho paged
```

Cùng 1 DTO phục vụ 2 API khác nhau (`GetDailyAttendance` dùng `Records`, `GetPaged` dùng `Attendances`). Nên tách thành 2 DTO riêng biệt.

---

## 7. ✅ Đề xuất refactor

### 7.1. Tách method `GetPagedEmployeeAttenadance`

```csharp
public async Task<PagedResult<EmployeeDailyAttendanceDto>> GetPagedEmployeeAttendance(
    AutoFilterPaging parameters,
    DateTimeOffset date,
    string includeString,
    Guid? orgId,          // ← Nhận Guid? thay vì string
    bool? isWorker,
    ETimeUnit timeUnit = ETimeUnit.Week)
{
    try
    {
        ArgumentNullException.ThrowIfNull(parameters);

        // 1. Build employee query
        var query = BuildEmployeeQuery(includeString, orgId, isWorker);

        // 2. Calculate period
        var (periodStart, periodEnd, daysCount) = CalculatePeriod(date, timeUnit);

        // 3. Paging
        var (employees, totalCount) = await GetPagedEmployees(query, parameters);
        if (totalCount == 0)
            return EmptyPagedResult(parameters);

        // 4. Fetch attendance logs
        var logLookup = await FetchAttendanceLogs(employees, periodStart, periodEnd);

        // 5. Build DTOs
        var dtos = BuildAttendanceDtos(employees, logLookup, periodStart, daysCount);

        return PagedResult<EmployeeDailyAttendanceDto>.Success(new PagedResult<EmployeeDailyAttendanceDto>
        {
            Data = dtos,
            TotalCount = totalCount,
            PageNumber = parameters.Page,
            PageSize = parameters.PageSize
        });
    }
    catch (Exception ex)
    {
        _logger.Error(ex, "Lỗi khi lấy dữ liệu chấm công phân trang");
        throw;
    }
}
```

### 7.2. Tách private methods

```csharp
private IQueryable<Employee> BuildEmployeeQuery(
    string includeString, Guid? orgId, bool? isWorker)
{
    var query = employeeRepo.QueryWithIncludes(
        x => x.Status == EStatus.Active, includeString);

    if (!isWorker.HasValue) return query;

    if (isWorker.Value)
    {
        return orgId.HasValue
            ? query.Where(x => x.Workers.Any(w => w.OrganizationId == orgId.Value))
            : query.Where(x => x.Workers.Any());
    }

    return orgId.HasValue
        ? query.Where(x => x.Offices.Any(o => o.OrganizationId == orgId.Value))
        : query.Where(x => x.Offices.Any());
}

private static (DateTimeOffset Start, DateTimeOffset End, int DaysCount) CalculatePeriod(
    DateTimeOffset date, ETimeUnit timeUnit)
{
    if (timeUnit == ETimeUnit.Month)
    {
        var start = new DateTimeOffset(date.Year, date.Month, 1, 0, 0, 0, date.Offset);
        return (start, start.AddMonths(1), DateTime.DaysInMonth(date.Year, date.Month));
    }

    // Week (Monday-based for VN)
    var daysFromMonday = ((int)date.DayOfWeek + 6) % 7;
    var weekStart = date.AddDays(-daysFromMonday);
    return (weekStart, weekStart.AddDays(7), 7);
}

private async Task<ILookup<string, AttendanceRecordDto>> FetchAttendanceLogs(
    IReadOnlyList<EmployeeProjection> employees,
    DateTimeOffset periodStart,
    DateTimeOffset periodEnd)
{
    var enrollNos = employees
        .Where(e => !string.IsNullOrEmpty(e.EnrollNo))
        .Select(e => e.EnrollNo!)
        .Distinct()
        .ToList();

    if (enrollNos.Count == 0)
        return Enumerable.Empty<AttendanceRecordDto>()
            .ToLookup(x => string.Empty);

    var logs = await _repository.Query(x =>
            enrollNos.Contains(x.EnrollNo)
            && x.Record >= periodStart
            && x.Record < periodEnd)
        .Select(x => new { x.EnrollNo, x.Record, x.MachineNo })
        .ToListAsync();

    return logs
        .Where(x => !string.IsNullOrEmpty(x.EnrollNo))
        .ToLookup(
            x => x.EnrollNo!,
            x => new AttendanceRecordDto { Record = x.Record, MachineNo = x.MachineNo },
            StringComparer.OrdinalIgnoreCase);
}
```

### 7.3. Tách DTO

```csharp
// Dùng cho GetPaged → có Attendances theo ngày
public class PagedEmployeeAttendanceDto
{
    public Guid EmployeeId { get; set; }
    public string EmployeeCode { get; set; }
    public string EmployeeName { get; set; }
    public string? EnrollNo { get; set; }
    public List<DayAttendance> Attendances { get; set; } = [];
}

public class DayAttendance
{
    public int DayIndex { get; set; }            // PascalCase
    public DateTimeOffset Date { get; set; }     // Thêm ngày cụ thể cho FE dễ render
    public List<AttendanceRecordDto> Records { get; set; } = [];
}

// Dùng cho GetDailyAttendance → flat records
public class EmployeeDailyAttendanceDto
{
    public Guid EmployeeId { get; set; }
    public string EmployeeCode { get; set; }
    public string EmployeeName { get; set; }
    public string? EnrollNo { get; set; }
    public List<AttendanceRecordDto> Records { get; set; } = [];
}
```

---

## 8. 📊 Tổng kết

| Hạng mục | Điểm | Nhận xét |
|----------|------|----------|
| **Correctness** | 6/10 | Bug `daysCount=6`, filter `!Offices.Any()` đáng ngờ, locale issue |
| **SOLID** | 5/10 | SRP violation nặng (140 dòng, method làm 7 việc), cross-aggregate query |
| **Clean Code** | 6/10 | Mutate input, magic numbers, naming inconsistent, typo |
| **Performance** | 6/10 | Load full entity khi chỉ cần 4 fields, O(N×D) double loop |
| **Security** | 7/10 | `Guid.Parse` throw trên bad input |
| **Architecture** | 5/10 | Wrong service boundary, DTO multi-purpose, hook misuse |
| **Overall** | **5.8/10** | Code hoạt động được nhưng cần refactor đáng kể |

> [!IMPORTANT]
> **Ưu tiên sửa theo thứ tự:**
> 1. 🐛 Fix bugs: `daysCount`, `!Offices.Any()` logic, `Guid.Parse` safety
> 2. ⚡ Performance: Project query fields thay vì load full entity
> 3. 🧹 Clean: Tách method, không mutate input, fix naming
> 4. 🏗️ Architecture: Tách DTO, xem xét move sang EmployeeAttendanceService
