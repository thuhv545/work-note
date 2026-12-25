Đây là những lệnh gặp nhiều trong dự án thường ngày (không phải xếp hạng theo số liệu), giả sử `db` là `DbContext` của bạn.

**Đọc dữ liệu:**

```csharp
var list = await db.Users
    .AsNoTracking()                  // chỉ đọc thì thêm cho nhẹ
    .Where(u => u.Age >= 18)
    .OrderBy(u => u.Name)
    .Skip(20).Take(10)               // phân trang (trang 3)
    .Select(u => new { u.Id, u.Name })
    .ToListAsync();

var user  = await db.Users.FindAsync(id);                  // theo khóa chính
var first = await db.Users.FirstOrDefaultAsync(u => u.Email == email);
var exist = await db.Users.AnyAsync(u => u.Email == email);
var count = await db.Users.CountAsync();
```

**Lấy kèm bảng liên quan:**

```csharp
var orders = await db.Orders
    .Include(o => o.Customer)
    .Include(o => o.Items)
        .ThenInclude(i => i.Product)
    .ToListAsync();
```

**Thêm, sửa, xóa:**

```csharp
db.Users.Add(newUser);       // thêm
user.Name = "An";            // sửa: entity đang được theo dõi
db.Users.Remove(oldUser);    // xóa
await db.SaveChangesAsync(); // lúc này mới ghi xuống DB
```

**Sửa, xóa hàng loạt (EF Core 7+),** chạy ngay, không cần `SaveChanges`:

```csharp
await db.Users.Where(u => u.Age < 18)
    .ExecuteUpdateAsync(s => s.SetProperty(u => u.IsActive, false));

await db.Users.Where(u => !u.IsActive).ExecuteDeleteAsync();
```

Giống LINQ lúc nãy, query chỉ **chạy SQL** khi gọi `ToListAsync`, `FirstOrDefaultAsync`, `CountAsync`... nên hãy đặt `Where` và `Select` **trước** đó để database lọc giúp.
