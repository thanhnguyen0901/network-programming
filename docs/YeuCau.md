# YÊU CẦU XÂY DỰNG WEBSITE ÔN THI INT1427

## 1. Mục tiêu

Xây dựng lại file `index.html` thành một website tĩnh dùng để ôn thi thực hành môn **Kiến trúc và Thiết kế phần mềm – INT1427**.

Website cung cấp bài làm hoàn chỉnh cho ba mã đề:

- **Đề 04:** Xử lý thanh toán — Factory Method Pattern.
- **Đề 05:** Tạo đơn hàng trực tuyến — Builder Pattern.
- **Đề 06:** Tạo sản phẩm từ mẫu có sẵn — Prototype Pattern.

Người dùng phải có thể:

1. Chọn một trong ba mã đề bằng tab.
2. Xem Class Diagram được render bằng Mermaid.
3. Copy toàn bộ nội dung file `Cau1_ClassDiagram.md`.
4. Copy riêng từng file C# để tạo project Console.
5. Copy toàn bộ nội dung `README.md`.
6. Dùng phần source code đã copy để build và chạy ngay.

---

## 2. Cấu trúc repository

```text
/
├── index.html
└── docs/
    └── YeuCau.md
```

Yêu cầu kỹ thuật:

- Chỉ sửa file `index.html`.
- Không tạo backend.
- Không dùng database.
- Không dùng React, Vue, Angular hoặc framework frontend.
- Không cần npm.
- Không cần bước build.
- Sử dụng HTML, CSS và JavaScript thuần.
- Có thể dùng Mermaid CDN để render Class Diagram.
- Website phải chạy khi mở trực tiếp `index.html`.

---

## 3. Bố cục giao diện tổng thể

Trang web có phần tiêu đề:

```text
Ôn thi thực hành INT1427
Kiến trúc và Thiết kế phần mềm
```

Ngay bên dưới là ba tab:

1. `Đề 04 – Factory Method`
2. `Đề 05 – Builder`
3. `Đề 06 – Prototype`

Quy tắc tab:

- Chỉ hiển thị nội dung của một tab tại một thời điểm.
- Tab được chọn phải có trạng thái active rõ ràng.
- Mặc định mở Đề 04.
- Chuyển tab không được tải lại trang.
- Chuyển tab không làm mất trạng thái render Mermaid.
- Hoạt động tốt trên desktop và mobile.

---

## 4. Cấu trúc bắt buộc trong mỗi tab

Mỗi tab phải có đúng thứ tự sau:

1. **Thông tin đề**
2. **Section 1 – `Cau1_ClassDiagram.md`**
3. **Section 2 – Source Code C#**
4. **Section 3 – `README.md`**

---

## 5. Yêu cầu chung cho chức năng Copy

Tất cả button Copy phải:

- Copy đúng nội dung gốc.
- Không copy HTML.
- Không copy ký tự escape HTML như `&lt;`, `&gt;`, `&amp;`.
- Hiển thị trạng thái `Đã copy` sau khi thành công.
- Sau khoảng 1,5 giây đổi về nội dung button ban đầu.
- Có fallback khi `navigator.clipboard` không dùng được.
- Không làm thay đổi nội dung code block.

Quy tắc riêng:

- Button copy diagram: copy toàn bộ nội dung file Markdown, gồm tiêu đề và block Mermaid.
- Button copy file C#: chỉ copy source code, không copy tên file và không copy dấu code fence.
- Button copy README: copy toàn bộ Markdown của README.

---

# PHẦN A – ĐỀ 04

## 6. Thông tin đề 04

Hiển thị:

| Nội dung | Giá trị |
|---|---|
| Mã đề | 04 |
| Bài toán | Xử lý thanh toán |
| Pattern | Factory Method Pattern |
| Diagram | Class Diagram |
| Ngôn ngữ | C# |
| Project | .NET Console Application |
| Dữ liệu | Mock trực tiếp trong code |
| Database | Không sử dụng |

Tên project đề xuất:

```text
PaymentProcessing
```

---

## 7. Nội dung `Cau1_ClassDiagram.md` của đề 04

Phải hiển thị Mermaid preview và một code block chứa nguyên văn nội dung dưới đây:

````markdown
# Câu 1 – Class Diagram

## Mã đề 04 – Xử lý thanh toán

Pattern áp dụng: **Factory Method Pattern**

```mermaid
classDiagram
    direction LR

    class Payment {
        <<interface>>
        +Process(decimal amount) void
    }

    class CashPayment {
        +Process(decimal amount) void
    }

    class EWalletPayment {
        +Process(decimal amount) void
    }

    class PaymentFactory {
        <<Factory>>
        +CreatePayment(string type) Payment$
    }

    class PaymentService {
        <<Client-Service>>
        +Pay(string paymentType, decimal amount) void
    }

    CashPayment ..|> Payment : implements
    EWalletPayment ..|> Payment : implements

    PaymentFactory ..> Payment : returns
    PaymentFactory ..> CashPayment : creates
    PaymentFactory ..> EWalletPayment : creates

    PaymentService ..> PaymentFactory : uses
    PaymentService ..> Payment : processes
```

## Giải thích quan hệ

- `CashPayment` implements `Payment`.
- `EWalletPayment` implements `Payment`.
- `PaymentFactory` tạo `CashPayment` hoặc `EWalletPayment`.
- `PaymentFactory` trả kết quả dưới kiểu `Payment`.
- `PaymentService` sử dụng `PaymentFactory`.
- `PaymentService` gọi hành vi thanh toán thông qua `Payment`.
````

---

## 8. Source code đề 04

Phải có từng file riêng và button Copy riêng.

### `Payment.cs`

```csharp
namespace PaymentProcessing;

public interface Payment
{
    void Process(decimal amount);
}
```

### `CashPayment.cs`

```csharp
namespace PaymentProcessing;

public class CashPayment : Payment
{
    public void Process(decimal amount)
    {
        Console.WriteLine("Phương thức thanh toán: Tiền mặt");
        Console.WriteLine($"Số tiền: {amount:N0} VND");
        Console.WriteLine("Kết quả: Thanh toán tiền mặt thành công.");
    }
}
```

### `EWalletPayment.cs`

```csharp
namespace PaymentProcessing;

public class EWalletPayment : Payment
{
    public void Process(decimal amount)
    {
        Console.WriteLine("Phương thức thanh toán: Ví điện tử");
        Console.WriteLine($"Số tiền: {amount:N0} VND");
        Console.WriteLine("Kết quả: Thanh toán ví điện tử thành công.");
    }
}
```

### `PaymentFactory.cs`

```csharp
namespace PaymentProcessing;

public static class PaymentFactory
{
    public static Payment CreatePayment(string type)
    {
        if (string.IsNullOrWhiteSpace(type))
        {
            throw new ArgumentException(
                "Loại thanh toán không được để trống.");
        }

        return type.Trim().ToUpperInvariant() switch
        {
            "CASH" => new CashPayment(),
            "EWALLET" => new EWalletPayment(),
            _ => throw new ArgumentException(
                $"Loại thanh toán '{type}' không được hỗ trợ.")
        };
    }
}
```

### `PaymentService.cs`

```csharp
namespace PaymentProcessing;

public class PaymentService
{
    public void Pay(string paymentType, decimal amount)
    {
        if (amount <= 0)
        {
            throw new ArgumentException(
                "Số tiền thanh toán phải lớn hơn 0.");
        }

        Payment payment = PaymentFactory.CreatePayment(paymentType);
        payment.Process(amount);
    }
}
```

### `Program.cs`

```csharp
using PaymentProcessing;

var paymentService = new PaymentService();

RunPaymentCase(
    "CASE 1: CASH THÀNH CÔNG",
    paymentService,
    "CASH",
    500_000m);

RunPaymentCase(
    "CASE 2: EWALLET THÀNH CÔNG",
    paymentService,
    "EWALLET",
    750_000m);

RunPaymentCase(
    "CASE 3: LOẠI KHÔNG HỢP LỆ",
    paymentService,
    "CREDIT_CARD",
    1_000_000m);

static void RunPaymentCase(
    string title,
    PaymentService paymentService,
    string paymentType,
    decimal amount)
{
    Console.WriteLine();
    Console.WriteLine($"=== {title} ===");
    Console.WriteLine($"Input type: {paymentType}");
    Console.WriteLine($"Input amount: {amount:N0} VND");

    try
    {
        paymentService.Pay(paymentType, amount);
    }
    catch (ArgumentException ex)
    {
        Console.WriteLine("Kết quả: Thất bại");
        Console.WriteLine($"Lỗi: {ex.Message}");
    }
}
```

---

## 9. Nội dung `README.md` của đề 04

````markdown
# README – Mã đề 04

## 1. Tên bài toán

Xử lý thanh toán.

## 2. Ngôn ngữ sử dụng

- C#
- .NET Console Application
- Không sử dụng database
- Dữ liệu được mock trực tiếp trong source code

## 3. Pattern/kỹ thuật áp dụng

Bài làm áp dụng **Factory Method Pattern**.

Hệ thống có nhiều phương thức thanh toán. Nếu `PaymentService` trực tiếp tạo `CashPayment` hoặc `EWalletPayment`, service sẽ phụ thuộc chặt vào concrete class và logic tạo object dễ bị lặp lại.

`PaymentFactory` tập trung trách nhiệm tạo đối tượng thanh toán và trả về dưới kiểu `Payment`.

Các vai trò:

- `Payment`: Product interface.
- `CashPayment`: Concrete Product thanh toán bằng tiền mặt.
- `EWalletPayment`: Concrete Product thanh toán bằng ví điện tử.
- `PaymentFactory`: Factory tạo đối tượng theo loại thanh toán.
- `PaymentService`: Client/Service sử dụng factory.

Factory Method phù hợp vì các phương thức thanh toán có cùng hành vi chung nhưng cách xử lý khác nhau.

Nếu không áp dụng đúng pattern, service sẽ tự khởi tạo concrete class ở nhiều nơi, làm tăng phụ thuộc, lặp logic và khó mở rộng.

## 4. Danh sách lớp/interface chính và vai trò

| Lớp/Interface | Vai trò |
|---|---|
| `Payment` | Product interface, khai báo `Process()` |
| `CashPayment` | Concrete Product thanh toán tiền mặt |
| `EWalletPayment` | Concrete Product thanh toán ví điện tử |
| `PaymentFactory` | Tạo `Payment` theo loại |
| `PaymentService` | Client/Service sử dụng factory |
| `Program` | Chạy các case demo |

## 5. Luồng hoạt động chương trình

1. `Program` truyền loại thanh toán và số tiền cho `PaymentService`.
2. `PaymentService` kiểm tra số tiền.
3. `PaymentService` gọi `PaymentFactory.CreatePayment()`.
4. Factory tạo `CashPayment` hoặc `EWalletPayment`.
5. Factory trả đối tượng dưới kiểu `Payment`.
6. Service gọi `Process()` thông qua interface.
7. Loại không hợp lệ phát sinh `ArgumentException`.

## 6. Kết quả demo

### Case 1 – CASH

Thanh toán tiền mặt thành công với số tiền 500.000 VND.

### Case 2 – EWALLET

Thanh toán ví điện tử thành công với số tiền 750.000 VND.

### Case 3 – Không hợp lệ

Loại `CREDIT_CARD` không được hỗ trợ và chương trình hiển thị lỗi.

## 7. Lợi ích thiết kế

- Giảm phụ thuộc giữa client và concrete class.
- Tập trung logic tạo object.
- Dễ bảo trì.
- Dễ mở rộng.
- Client làm việc thông qua abstraction.
- Xử lý loại không hợp lệ rõ ràng.

## 8. Hướng dẫn chạy chương trình

```bash
dotnet restore
dotnet build
dotnet run
```
````

---

# PHẦN B – ĐỀ 05

## 10. Thông tin đề 05

Hiển thị:

| Nội dung | Giá trị |
|---|---|
| Mã đề | 05 |
| Bài toán | Tạo đơn hàng trực tuyến |
| Pattern | Builder Pattern |
| Diagram | Class Diagram |
| Ngôn ngữ | C# |
| Project | .NET Console Application |
| Dữ liệu | Mock trực tiếp trong code |
| Database | Không sử dụng |

Tên project đề xuất:

```text
OnlineOrderApp
```

---

## 11. Nội dung `Cau1_ClassDiagram.md` của đề 05

````markdown
# Câu 1 – Class Diagram

## Mã đề 05 – Tạo đơn hàng trực tuyến

Pattern áp dụng: **Builder Pattern**

```mermaid
classDiagram
    direction LR

    class Order {
        +string OrderId
        +string CustomerName
        +string ShippingAddress
        +List~string~ Products
        +decimal ShippingFee
        +string DiscountCode
        +string Note
        +string PaymentMethod
        +ToString() string
    }

    class OrderBuilder {
        <<interface>>
        +SetOrderId(string orderId) OrderBuilder
        +SetCustomer(string customerName) OrderBuilder
        +SetShippingAddress(string address) OrderBuilder
        +AddProduct(string product) OrderBuilder
        +SetShippingFee(decimal fee) OrderBuilder
        +SetDiscountCode(string code) OrderBuilder
        +SetNote(string note) OrderBuilder
        +SetPaymentMethod(string method) OrderBuilder
        +Build() Order
    }

    class OnlineOrderBuilder {
        -Order order
        +SetOrderId(string orderId) OrderBuilder
        +SetCustomer(string customerName) OrderBuilder
        +SetShippingAddress(string address) OrderBuilder
        +AddProduct(string product) OrderBuilder
        +SetShippingFee(decimal fee) OrderBuilder
        +SetDiscountCode(string code) OrderBuilder
        +SetNote(string note) OrderBuilder
        +SetPaymentMethod(string method) OrderBuilder
        +Build() Order
    }

    class OrderDirector {
        +CreateStandardOrder(OrderBuilder builder) Order
    }

    OnlineOrderBuilder ..|> OrderBuilder : implements
    OnlineOrderBuilder *-- Order : builds
    OrderDirector ..> OrderBuilder : uses
    OrderBuilder ..> Order : returns
```

## Giải thích quan hệ

- `OnlineOrderBuilder` implements `OrderBuilder`.
- `OnlineOrderBuilder` xây dựng đối tượng `Order`.
- `OrderDirector` sử dụng abstraction `OrderBuilder`.
- Phương thức `Build()` trả về `Order`.
````

---

## 12. Source code đề 05

### `Order.cs`

```csharp
namespace OnlineOrderApp;

public class Order
{
    public string OrderId { get; set; } = string.Empty;
    public string CustomerName { get; set; } = string.Empty;
    public string ShippingAddress { get; set; } = string.Empty;
    public List<string> Products { get; set; } = new();
    public decimal ShippingFee { get; set; }
    public string? DiscountCode { get; set; }
    public string? Note { get; set; }
    public string PaymentMethod { get; set; } = string.Empty;

    public override string ToString()
    {
        return $"OrderId: {OrderId}\n" +
               $"Customer: {CustomerName}\n" +
               $"Address: {ShippingAddress}\n" +
               $"Products: {string.Join(", ", Products)}\n" +
               $"Shipping fee: {ShippingFee:N0} VND\n" +
               $"Discount code: {DiscountCode ?? "None"}\n" +
               $"Note: {Note ?? "None"}\n" +
               $"Payment method: {PaymentMethod}";
    }
}
```

### `OrderBuilder.cs`

```csharp
namespace OnlineOrderApp;

public interface OrderBuilder
{
    OrderBuilder SetOrderId(string orderId);
    OrderBuilder SetCustomer(string customerName);
    OrderBuilder SetShippingAddress(string address);
    OrderBuilder AddProduct(string product);
    OrderBuilder SetShippingFee(decimal fee);
    OrderBuilder SetDiscountCode(string? code);
    OrderBuilder SetNote(string? note);
    OrderBuilder SetPaymentMethod(string method);
    Order Build();
}
```

### `OnlineOrderBuilder.cs`

```csharp
namespace OnlineOrderApp;

public class OnlineOrderBuilder : OrderBuilder
{
    private readonly Order _order = new();

    public OrderBuilder SetOrderId(string orderId)
    {
        _order.OrderId = orderId;
        return this;
    }

    public OrderBuilder SetCustomer(string customerName)
    {
        _order.CustomerName = customerName;
        return this;
    }

    public OrderBuilder SetShippingAddress(string address)
    {
        _order.ShippingAddress = address;
        return this;
    }

    public OrderBuilder AddProduct(string product)
    {
        if (!string.IsNullOrWhiteSpace(product))
        {
            _order.Products.Add(product.Trim());
        }

        return this;
    }

    public OrderBuilder SetShippingFee(decimal fee)
    {
        _order.ShippingFee = fee;
        return this;
    }

    public OrderBuilder SetDiscountCode(string? code)
    {
        _order.DiscountCode = code;
        return this;
    }

    public OrderBuilder SetNote(string? note)
    {
        _order.Note = note;
        return this;
    }

    public OrderBuilder SetPaymentMethod(string method)
    {
        _order.PaymentMethod = method;
        return this;
    }

    public Order Build()
    {
        if (string.IsNullOrWhiteSpace(_order.OrderId))
        {
            throw new InvalidOperationException(
                "OrderId là bắt buộc.");
        }

        if (string.IsNullOrWhiteSpace(_order.CustomerName))
        {
            throw new InvalidOperationException(
                "CustomerName là bắt buộc.");
        }

        if (string.IsNullOrWhiteSpace(_order.ShippingAddress))
        {
            throw new InvalidOperationException(
                "ShippingAddress là bắt buộc.");
        }

        if (_order.Products.Count == 0)
        {
            throw new InvalidOperationException(
                "Đơn hàng phải có ít nhất một sản phẩm.");
        }

        if (_order.ShippingFee < 0)
        {
            throw new InvalidOperationException(
                "ShippingFee không được âm.");
        }

        if (string.IsNullOrWhiteSpace(_order.PaymentMethod))
        {
            throw new InvalidOperationException(
                "PaymentMethod là bắt buộc.");
        }

        return _order;
    }
}
```

### `OrderDirector.cs`

```csharp
namespace OnlineOrderApp;

public class OrderDirector
{
    public Order CreateStandardOrder(OrderBuilder builder)
    {
        return builder
            .SetOrderId("ORD-001")
            .SetCustomer("Nguyen Viet Thanh")
            .SetShippingAddress("Ho Chi Minh City")
            .AddProduct("Laptop")
            .AddProduct("Mouse")
            .SetShippingFee(30_000m)
            .SetPaymentMethod("COD")
            .SetNote("Giao giờ hành chính")
            .Build();
    }
}
```

### `Program.cs`

```csharp
using OnlineOrderApp;

Console.WriteLine(
    "=== CASE 1: ĐƠN HÀNG CHUẨN BẰNG DIRECTOR ===");

try
{
    var director = new OrderDirector();

    var standardOrder = director.CreateStandardOrder(
        new OnlineOrderBuilder());

    Console.WriteLine(standardOrder);
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Lỗi: {ex.Message}");
}

Console.WriteLine();
Console.WriteLine(
    "=== CASE 2: ĐƠN HÀNG TÙY CHỈNH ===");

try
{
    var customOrder = new OnlineOrderBuilder()
        .SetOrderId("ORD-002")
        .SetCustomer("Tran Minh An")
        .SetShippingAddress("Da Nang")
        .AddProduct("Keyboard")
        .SetShippingFee(20_000m)
        .SetDiscountCode("SALE10")
        .SetPaymentMethod("EWALLET")
        .Build();

    Console.WriteLine(customOrder);
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Lỗi: {ex.Message}");
}

Console.WriteLine();
Console.WriteLine(
    "=== CASE 3: THIẾU DỮ LIỆU BẮT BUỘC ===");

try
{
    var invalidOrder = new OnlineOrderBuilder()
        .SetOrderId("ORD-003")
        .AddProduct("Monitor")
        .SetPaymentMethod("CASH")
        .Build();

    Console.WriteLine(invalidOrder);
}
catch (InvalidOperationException ex)
{
    Console.WriteLine("Kết quả: Thất bại");
    Console.WriteLine($"Lỗi: {ex.Message}");
}
```

---

## 13. Nội dung `README.md` của đề 05

````markdown
# README – Mã đề 05

## 1. Tên bài toán

Tạo đơn hàng trực tuyến.

## 2. Ngôn ngữ sử dụng

- C#
- .NET Console Application
- Không sử dụng database
- Dữ liệu được mock trực tiếp trong source code

## 3. Pattern/kỹ thuật áp dụng

Bài làm áp dụng **Builder Pattern** để tạo đối tượng `Order` qua nhiều bước.

`Order` có nhiều thuộc tính bắt buộc và tùy chọn. Nếu sử dụng một constructor dài, code sẽ khó đọc, khó nhớ thứ tự tham số và khó thay đổi.

Các vai trò:

- `Order`: Product cần được xây dựng.
- `OrderBuilder`: Builder interface, định nghĩa các bước tạo đơn.
- `OnlineOrderBuilder`: Concrete Builder, triển khai từng bước.
- `OrderDirector`: Director, điều phối quy trình tạo đơn hàng chuẩn.
- `Program`: Client sử dụng Director hoặc builder trực tiếp.

Builder phù hợp vì đơn hàng được tạo qua nhiều bước và có nhiều thuộc tính tùy chọn.

Nếu không áp dụng đúng pattern, constructor dễ trở nên quá dài, validation bị phân tán và việc tạo các biến thể đơn hàng khó kiểm soát.

## 4. Danh sách lớp/interface chính và vai trò

| Lớp/Interface | Vai trò |
|---|---|
| `Order` | Product cần được xây dựng |
| `OrderBuilder` | Builder interface |
| `OnlineOrderBuilder` | Concrete Builder |
| `OrderDirector` | Điều phối tạo đơn hàng chuẩn |
| `Program` | Tạo và demo các đơn hàng |

## 5. Luồng hoạt động chương trình

1. Client tạo `OnlineOrderBuilder`.
2. Director hoặc client gọi các bước cấu hình.
3. Mỗi phương thức setter trả về builder để hỗ trợ chaining.
4. `Build()` kiểm tra dữ liệu bắt buộc.
5. Nếu hợp lệ, builder trả về `Order`.
6. Nếu thiếu dữ liệu, chương trình hiển thị lỗi.

## 6. Kết quả demo

### Case 1 – Đơn hàng chuẩn

Tạo đơn hàng chuẩn bằng `OrderDirector`.

### Case 2 – Đơn hàng tùy chỉnh

Tạo trực tiếp bằng builder, có sản phẩm, phí giao hàng và mã giảm giá.

### Case 3 – Không hợp lệ

Đơn hàng thiếu khách hàng và địa chỉ. `Build()` phát sinh lỗi.

## 7. Lợi ích thiết kế

- Tránh constructor dài.
- Tạo object qua nhiều bước rõ ràng.
- Hỗ trợ method chaining.
- Hỗ trợ thuộc tính tùy chọn.
- Validation tập trung trong `Build()`.
- Dễ bảo trì và mở rộng.

## 8. Hướng dẫn chạy chương trình

```bash
dotnet restore
dotnet build
dotnet run
```
````

---

# PHẦN C – ĐỀ 06

## 14. Thông tin đề 06

Hiển thị:

| Nội dung | Giá trị |
|---|---|
| Mã đề | 06 |
| Bài toán | Tạo sản phẩm từ mẫu có sẵn |
| Pattern | Prototype Pattern |
| Diagram | Class Diagram |
| Ngôn ngữ | C# |
| Project | .NET Console Application |
| Dữ liệu | Mock trực tiếp trong code |
| Database | Không sử dụng |

Tên project đề xuất:

```text
ProductPrototypeApp
```

---

## 15. Nội dung `Cau1_ClassDiagram.md` của đề 06

````markdown
# Câu 1 – Class Diagram

## Mã đề 06 – Tạo sản phẩm từ mẫu có sẵn

Pattern áp dụng: **Prototype Pattern**

```mermaid
classDiagram
    direction LR

    class ProductPrototype {
        <<interface>>
        +Clone() ProductPrototype
    }

    class Product {
        +string ProductId
        +string Name
        +string Category
        +decimal Price
        +string Description
        +List~string~ Tags
        +Clone() ProductPrototype
        +ToString() string
    }

    class TemplateRegistry {
        -Dictionary~string, Product~ templates
        +AddTemplate(string key, Product product) void
        +CreateProduct(string key) Product
        +GetTemplate(string key) Product
    }

    Product ..|> ProductPrototype : implements
    TemplateRegistry o-- Product : stores templates
    TemplateRegistry ..> ProductPrototype : clones
```

## Giải thích quan hệ

- `Product` implements `ProductPrototype`.
- `TemplateRegistry` lưu các object mẫu.
- `TemplateRegistry` gọi `Clone()` khi tạo sản phẩm mới.
- Registry trả về bản clone, không trả trực tiếp template gốc.
````

---

## 16. Source code đề 06

### `ProductPrototype.cs`

```csharp
namespace ProductPrototypeApp;

public interface ProductPrototype
{
    ProductPrototype Clone();
}
```

### `Product.cs`

```csharp
namespace ProductPrototypeApp;

public class Product : ProductPrototype
{
    public string ProductId { get; set; } = string.Empty;
    public string Name { get; set; } = string.Empty;
    public string Category { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Description { get; set; } = string.Empty;
    public List<string> Tags { get; set; } = new();

    public ProductPrototype Clone()
    {
        return new Product
        {
            ProductId = ProductId,
            Name = Name,
            Category = Category,
            Price = Price,
            Description = Description,
            Tags = new List<string>(Tags)
        };
    }

    public override string ToString()
    {
        return $"ProductId: {ProductId}\n" +
               $"Name: {Name}\n" +
               $"Category: {Category}\n" +
               $"Price: {Price:N0} VND\n" +
               $"Description: {Description}\n" +
               $"Tags: {string.Join(", ", Tags)}";
    }
}
```

### `TemplateRegistry.cs`

```csharp
namespace ProductPrototypeApp;

public class TemplateRegistry
{
    private readonly Dictionary<string, Product> _templates =
        new(StringComparer.OrdinalIgnoreCase);

    public void AddTemplate(string key, Product product)
    {
        if (string.IsNullOrWhiteSpace(key))
        {
            throw new ArgumentException(
                "Template key không được để trống.");
        }

        ArgumentNullException.ThrowIfNull(product);
        _templates[key] = product;
    }

    public Product CreateProduct(string key)
    {
        if (!_templates.TryGetValue(key, out var template))
        {
            throw new KeyNotFoundException(
                $"Không tìm thấy template '{key}'.");
        }

        return (Product)template.Clone();
    }

    public Product GetTemplate(string key)
    {
        if (!_templates.TryGetValue(key, out var template))
        {
            throw new KeyNotFoundException(
                $"Không tìm thấy template '{key}'.");
        }

        return template;
    }
}
```

### `Program.cs`

```csharp
using ProductPrototypeApp;

var registry = new TemplateRegistry();

registry.AddTemplate(
    "LAPTOP_BASIC",
    new Product
    {
        ProductId = "TPL-001",
        Name = "Laptop Basic",
        Category = "Laptop",
        Price = 15_000_000m,
        Description = "Cấu hình cơ bản",
        Tags = new List<string>
        {
            "Office",
            "Student"
        }
    });

registry.AddTemplate(
    "PHONE_PREMIUM",
    new Product
    {
        ProductId = "TPL-002",
        Name = "Phone Premium",
        Category = "Phone",
        Price = 25_000_000m,
        Description = "Điện thoại cao cấp",
        Tags = new List<string>
        {
            "Premium",
            "5G"
        }
    });

Console.WriteLine(
    "=== CASE 1: CLONE LAPTOP_BASIC ===");

var laptopTemplate =
    registry.GetTemplate("LAPTOP_BASIC");

var laptopClone =
    registry.CreateProduct("LAPTOP_BASIC");

laptopClone.ProductId = "P-001";
laptopClone.Name = "Laptop cho Thanh";
laptopClone.Tags.Add("Customized");

Console.WriteLine(laptopClone);
Console.WriteLine(
    $"Khác reference: " +
    $"{!ReferenceEquals(laptopTemplate, laptopClone)}");

Console.WriteLine(
    "Template gốc sau khi sửa clone:");

Console.WriteLine(laptopTemplate);

Console.WriteLine();
Console.WriteLine(
    "=== CASE 2: CLONE PHONE_PREMIUM ===");

var phoneClone =
    registry.CreateProduct("PHONE_PREMIUM");

phoneClone.ProductId = "P-002";
phoneClone.Price = 23_500_000m;

Console.WriteLine(phoneClone);

Console.WriteLine();
Console.WriteLine(
    "=== CASE 3: TEMPLATE KHÔNG TỒN TẠI ===");

try
{
    var unknown =
        registry.CreateProduct("TABLET_UNKNOWN");

    Console.WriteLine(unknown);
}
catch (KeyNotFoundException ex)
{
    Console.WriteLine("Kết quả: Thất bại");
    Console.WriteLine($"Lỗi: {ex.Message}");
}
```

---

## 17. Nội dung `README.md` của đề 06

````markdown
# README – Mã đề 06

## 1. Tên bài toán

Tạo sản phẩm từ mẫu có sẵn.

## 2. Ngôn ngữ sử dụng

- C#
- .NET Console Application
- Không sử dụng database
- Dữ liệu được mock trực tiếp trong source code

## 3. Pattern/kỹ thuật áp dụng

Bài làm áp dụng **Prototype Pattern**.

Hệ thống lưu các sản phẩm mẫu trong `TemplateRegistry`. Khi cần tạo sản phẩm mới, registry gọi `Clone()` và trả về object mới thay vì trả trực tiếp template gốc.

Các vai trò:

- `ProductPrototype`: Prototype interface, khai báo `Clone()`.
- `Product`: Concrete Prototype, triển khai clone.
- `TemplateRegistry`: Lưu template và trả về bản clone.
- `Program`: Client tạo template và sử dụng registry.

Danh sách `Tags` được tạo thành một list mới trong `Clone()`, giúp clone không dùng chung collection với template.

Prototype phù hợp vì sản phẩm mới có thể được tạo nhanh từ cấu hình mẫu có sẵn.

Nếu không áp dụng đúng pattern, registry có thể trả trực tiếp template hoặc clone nông khiến việc sửa object mới làm thay đổi dữ liệu mẫu.

## 4. Danh sách lớp/interface chính và vai trò

| Lớp/Interface | Vai trò |
|---|---|
| `ProductPrototype` | Prototype interface |
| `Product` | Concrete Prototype |
| `TemplateRegistry` | Lưu template và trả về clone |
| `Program` | Tạo registry và chạy demo |

## 5. Luồng hoạt động chương trình

1. `Program` tạo các template.
2. Registry lưu template theo key.
3. Client yêu cầu tạo sản phẩm theo key.
4. Registry tìm template.
5. Registry gọi `Clone()`.
6. Client tùy chỉnh bản clone.
7. Template gốc không bị thay đổi.
8. Key không tồn tại phát sinh lỗi.

## 6. Kết quả demo

### Case 1 – Clone laptop

Clone là object mới. Việc sửa tên và `Tags` của clone không làm thay đổi template gốc.

### Case 2 – Clone điện thoại

Tạo sản phẩm từ template khác và thay đổi giá.

### Case 3 – Không hợp lệ

Template `TABLET_UNKNOWN` không tồn tại và chương trình hiển thị lỗi.

## 7. Lợi ích thiết kế

- Tạo object nhanh từ mẫu.
- Giảm lặp lại cấu hình ban đầu.
- Clone độc lập với template.
- Registry quản lý template tập trung.
- Dễ thêm template mới.
- Hạn chế thay đổi dữ liệu mẫu ngoài ý muốn.

## 8. Hướng dẫn chạy chương trình

```bash
dotnet restore
dotnet build
dotnet run
```
````

---

# PHẦN D – YÊU CẦU GIAO DIỆN VÀ KIỂM TRA

## 18. Hiển thị source code

Mỗi file C# phải hiển thị trong một card riêng gồm:

- Tên file.
- Code block.
- Button `Copy code`.

Code block phải:

- Giữ nguyên xuống dòng và thụt lề.
- Có horizontal scroll.
- Không bị wrap gây khó đọc.
- Có font monospace.
- Hiển thị đúng dấu `<`, `>`, `&`, `"`, `'`.

---

## 19. Hiển thị Mermaid

Mỗi diagram phải có hai phần:

1. Preview Mermaid đã render.
2. Source Markdown đầy đủ để copy.

Yêu cầu:

- Mermaid render được cả ba đề.
- Không render source Markdown trực tiếp trong cùng node preview.
- Không escape sai ký tự Mermaid.
- Diagram vẫn hiển thị khi chuyển tab.
- Nếu Mermaid render lúc tab ẩn gây lỗi kích thước, phải render lại khi tab được mở.

---

## 20. Responsive UI

- Chiều rộng nội dung tối đa khoảng 1200px.
- Có khoảng cách rõ giữa các section.
- Tab được phép xuống dòng trên màn hình nhỏ.
- Code block scroll ngang.
- Button copy không che nội dung.
- Header section hiển thị tốt trên mobile.
- Màu sắc dễ đọc.
- Có trạng thái hover và focus.
- Có thể sử dụng lại phong cách màu hiện tại của `index.html`, nhưng phải thay toàn bộ nội dung cũ.

---

## 21. Không được giữ nội dung cũ

File `index.html` hiện tại đang chứa nội dung ôn tập Lập trình mạng TCP.

Khi làm lại:

- Xóa toàn bộ nội dung 12 bài TCP cũ.
- Xóa tiêu đề cũ.
- Xóa mục lục cũ.
- Xóa code Client/Server cũ.
- Không trộn nội dung Lập trình mạng với INT1427.
- Có thể tái sử dụng CSS, layout card và hàm copy nếu còn phù hợp.

---

## 22. Tiêu chí hoàn thành

- [ ] Tiêu đề đúng môn INT1427.
- [ ] Có đủ ba tab đề 04, 05, 06.
- [ ] Mặc định mở đề 04.
- [ ] Mỗi tab có phần thông tin đề.
- [ ] Mỗi tab có đúng ba section nội dung chính.
- [ ] Mermaid của cả ba đề render được.
- [ ] Copy toàn bộ `Cau1_ClassDiagram.md` đúng.
- [ ] Mỗi file C# có button copy riêng.
- [ ] Source code không chứa `...` hoặc pseudo-code.
- [ ] Source code mỗi đề build được.
- [ ] Mỗi đề có hai case hợp lệ và một case lỗi.
- [ ] `README.md` mỗi đề có đủ tám mục.
- [ ] Copy README đúng Markdown.
- [ ] Diagram, source code và README thống nhất.
- [ ] Không còn nội dung TCP cũ.
- [ ] Không có lỗi JavaScript trong Console.
- [ ] Website mở trực tiếp từ `index.html`.
- [ ] Giao diện responsive.
