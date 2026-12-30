Đây là những nhóm cú pháp nên luyện cho thuộc tay, xếp theo mức độ hay gặp.

Tips: Luyện theo cụm: (Collection, LINQ, Generics)  (Class, Interface, PatternMatching) (Async, File, TryCatch, Event)

## 1. Nền tảng

```csharp
// Biến, var, kiểu nullable
int a = 5;
var s = "hi";
int? maybe = null;
string? name = null;

// Nội suy chuỗi
Console.WriteLine($"{a} - {s}");

// Điều kiện, switch expression
var label = a switch { < 0 => "âm", 0 => "không", _ => "dương" };

// Toán tử null
var len = name?.Length ?? 0;     // ?. và ??
name ??= "mặc định";             // ??=
```

## 2. Collection và vòng lặp

```csharp
var list = new List<int> { 1, 2, 3 };
var set = new HashSet<string> { "a", "b" };
var dict = new Dictionary<string, int> { ["a"] = 1, ["b"] = 2 };

foreach (var x in list) { }
foreach (var (key, value) in dict) { }   // deconstruct

dict.TryGetValue("a", out var v);        // out var
dict.GetValueOrDefault("z", 0);
```

## 3. LINQ (dùng cực nhiều)

```csharp
using System.Linq;

var kq = list
    .Where(x => x > 1)
    .Select(x => x * 2)
    .OrderByDescending(x => x)
    .ToList();

list.Any(x => x > 2);
list.FirstOrDefault(x => x > 5);
list.GroupBy(x => x % 2);
dict.ToDictionary(kv => kv.Key, kv => kv.Value);
```

## 4. Class, record, property

Phân biệt nhanh Class và Method: Method thường bắt đầu bằng động từ, Class: danh từ (hoặc di chuột vào xem hiện class ko)

```csharp
public class Person
{
    public string Name { get; set; } = "";
    public int Age { get; init; }
    public Person(string name, int age) { Name = name; Age = age; }
}

public record Point(int X, int Y);          // bất biến, so sánh theo giá trị
var p2 = new Point(1, 2) with { Y = 5 };    // with-expression
```

## 5. Interface, kế thừa, đa hình

```csharp
public interface IShape { double Area(); }

public abstract class Base { public abstract void Run(); }
public class Child : Base { public override void Run() { } }

Đây là các phần nên nắm chắc, xếp theo thứ tự nên học. "Buộc phải" là theo đánh giá của mình.

1. Class cơ bản

Class và object: class là khuôn, new tạo ra object.
Field, property, method, constructor.
static: thuộc về class, không thuộc object nào.
Access modifier: public, private, protected, internal.

2. Kế thừa và đa hình

Một class cha, nhiều interface; base để gọi lên cha.
virtual / override: biến kiểu cha trỏ object con thì chạy hàm của con. Đây là phần quan trọng nhất.
"new che hàm"" khác override: che thì gọi theo kiểu của biến.
abstract bắt con viết, sealed cấm kế thừa.
csharp
Animal a = new Dog();
a.Speak();   // Speak là virtual/override → chạy của Dog

3. Interface

Là hợp đồng, không new trực tiếp được.
Abstract class vs interface: có code, dữ liệu chung và cùng họ thì abstract class; chỉ cần "làm được gì" thì interface.
Hay gặp: IEnumerable<T>, IDisposable (đi với using), IComparable<T>.

4. Kiểu liên quan

class vs struct: gán class là chép tham chiếu, gán struct là chép giá trị.
record: so sánh theo giá trị, có with.
Equals / GetHashCode / ToString, đến từ object.

5. Thiết kế

Đóng gói: giấu dữ liệu, kiểm soát khi sửa.
Composition hơn inheritance.
Dependency injection: phụ thuộc vào interface, nhận qua constructor.
SOLID: học sau cùng, khi đã viết kha khá code.

Để biết mình nắm chưa, thử viết một chương trình nhỏ tính diện tích nhiều loại hình: có interface, hai ba class, một property kiểm tra giá trị(khi set), và một vòng foreach gọi chung.
```

## 6. Generics (đúng chỗ bạn đang học)

```csharp
public static T Max<T>(T a, T b) where T : IComparable<T>
    => a.CompareTo(b) >= 0 ? a : b;

public class Repo<T> where T : class, new() { }
```

Luyện kỹ `where` constraint, vì nó quyết định bạn được làm gì với `T`, đúng như câu hỏi `item.Key` ở trên.

## 7. Delegate, lambda, Func/Action

Action, Pred, Func chính là delegate, ko có tên riêng thôi

Delegate void MyDele(int x); 

MyDele act =  doSomething; // <=> Action<int> act = doSomething;  // doSomething là một đoạn chỉ thị/mã; doSomething() là lời gọi; act là địa chỉ

```csharp
Func<int, int, int> add = (a, b) => a + b;
Action<string> log = msg => Console.WriteLine(msg);
Predicate<int> isEven = x => x % 2 == 0;
```

## 8. Pattern matching

```csharp
if (obj is string s && s.Length > 0) { }
if (obj is not null) { }

var r = shape switch
{
    Circle c => c.R * c.R * Math.PI,
    Rect { W: > 0, H: > 0 } r => r.W * r.H,
    _ => 0
};
```

## 9. Xử lý lỗi và tài nguyên

```csharp
try { }
catch (IOException ex) when (ex.HResult == 5) { }
finally { }

using var file = File.OpenRead("a.txt");   // tự Dispose
```

## 10. async/await

```csharp
public async Task<string> GetAsync(HttpClient c, string url)
{
    var res = await c.GetStringAsync(url);
    return res;
}

await Task.WhenAll(task1, task2);
```

## Cách luyện hiệu quả

- **Viết lại từ trí nhớ**, không copy. Ví dụ mỗi ngày tự gõ lại hàm `Print` cho list/set/dict.
- **Làm bài nhỏ có mục tiêu**: đếm tần suất từ trong chuỗi (Dictionary + LINQ), quản lý danh sách sinh viên (class + List + LINQ), gọi API lấy JSON (async).
- **Ưu tiên theo thứ tự**: collection + LINQ, class/interface, generics, async. Bốn nhóm này chiếm phần lớn code C# thực tế.

Bạn đang học C# để làm gì (web, game Unity, desktop, hay phỏng vấn)? Mình sẽ gợi ý bộ bài tập sát mục tiêu hơn.
