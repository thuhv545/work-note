Đây là phần nên nắm chắc, xếp theo thứ tự nên học. "Buộc phải" là theo đánh giá của mình.

**1. Class cơ bản**

* **Class và object:** class là khuôn, `new` tạo ra object.
* **Field, property, method, constructor.**
* **`static`:** thuộc về class, không thuộc object nào.
* **Access modifier:** `public`, `private`, `protected`, `internal`.

**2. Kế thừa và đa hình**

* Một class cha, nhiều interface; `base` để gọi lên cha.

* **`virtual` / `override`:** biến kiểu cha trỏ object con thì chạy hàm của con. Đây là phần quan trọng nhất.
  
  Vì nó cho phép **viết code một lần cho kiểu cha, rồi chạy đúng với mọi kiểu con**, kể cả kiểu viết sau này. Đó là **đa hình** (_polymorphism_).
  Không có nó, bạn phải hỏi loại ở khắp nơi:
  csharp
  
      if (shape is Circle c)       total += c.CircleArea();
      else if (shape is Square s)  total += s.SquareArea();
      // thêm Triangle → phải tìm và sửa mọi chỗ như thế này
  
  Có `virtual` / `override`:
  csharp
  
      foreach (var shape in shapes)    total += shape.Area();    // mỗi object tự chạy Area() của mình
  
  Thêm `Triangle` chỉ cần viết một class mới, vòng lặp **không sửa gì**.
  Nó cũng là nền của nhiều thứ bạn đã hỏi:
  
  * **Interface và dependency injection:** `OrderService` gọi `notifier.Send()` mà không biết là email hay SMS.
  * **Framework:** .NET gọi `ExecuteAsync` của bạn dù nó được viết trước khi class của bạn tồn tại.
  * **Test:** thay bản thật bằng bản giả.

* **`new` che hàm** khác `override`: che thì gọi theo kiểu của biến.

* **`abstract`** bắt con viết, **`sealed`** cấm kế thừa.

```csharp
Animal a = new Dog();
a.Speak();   // Speak là virtual/override → chạy của Dog
```

**3. Interface**

* Là hợp đồng, không `new` trực tiếp được.
* **Abstract class vs interface:** có code, dữ liệu chung và cùng họ thì abstract class; chỉ cần "làm được gì" thì interface.
* Hay gặp: `IEnumerable<T>`, `IDisposable` (đi với `using`), `IComparable<T>`.

**4. Kiểu liên quan**

* **`class` vs `struct`:** gán class là chép tham chiếu, gán struct là chép giá trị.
* **`record`:** so sánh theo giá trị, có `with`.
* **`Equals` / `GetHashCode` / `ToString`**, đến từ `object`.

**5. Thiết kế**

* **Đóng gói:** giấu dữ liệu, kiểm soát khi sửa.
* **Composition hơn inheritance.**
* **Dependency injection:** phụ thuộc vào interface, nhận qua constructor.
* **SOLID:** học sau cùng, khi đã viết kha khá code.

Để biết mình nắm chưa, thử viết một chương trình nhỏ tính diện tích nhiều loại hình: có interface, hai ba class, một property kiểm tra giá trị, và một vòng `foreach` gọi chung.
