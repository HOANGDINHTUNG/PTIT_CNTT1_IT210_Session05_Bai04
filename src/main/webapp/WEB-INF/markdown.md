# Bài 4 - Tối ưu hóa cấu trúc giao diện (DRY)

## 1. Bảng so sánh hai cách tiếp cận

| Tiêu chí | (A) Copy-paste Header/Footer vào từng file | (B) Dùng Layout Dialect với `layout:decorate` |
|---|---|---|
| Cách làm | Sao chép cùng một đoạn Header/Footer vào nhiều file HTML | Tạo 1 file layout chung, các trang con kế thừa lại |
| Tốc độ làm ban đầu | Nhanh, dễ làm với dự án rất nhỏ | Ban đầu cấu hình nhiều hơn một chút |
| Mức độ lặp code | Rất cao | Rất thấp |
| Khả năng bảo trì | Kém, sửa 1 chỗ phải đi sửa nhiều file | Tốt, chỉ cần sửa layout chính |
| Rủi ro sai lệch giao diện | Cao, dễ bị file này sửa khác file kia | Thấp, giao diện thống nhất |
| Khả năng mở rộng | Kém khi số lượng trang tăng lên | Tốt, phù hợp dự án lớn hơn |
| Tính DRY | Không đảm bảo | Đảm bảo tốt |
| Tái sử dụng | Thấp | Cao |
| Phù hợp trường hợp nào | Demo nhỏ, ít trang, làm nhanh | Dự án thực tế, nhiều trang, cần chuẩn hóa UI |

## 2. Vì sao vẫn phải đăng ký Bean `LayoutDialect` trong `SpringTemplateEngine`?

Mặc dù trong file HTML chúng ta đã khai báo:

```html
xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout"
```

## 3. Nếu cần ghi ngắn gọn phần Java liên quan

```java
@Bean
public SpringTemplateEngine templateEngine() {
    SpringTemplateEngine engine = new SpringTemplateEngine();
    engine.setTemplateResolver(templateResolver());
    engine.addDialect(new LayoutDialect());
    return engine;
}
```

## 4. Kết luận

- Cách copy-paste Header/Footer dễ làm lúc đầu nhưng gây lặp code và khó bảo trì.
- Cách dùng `layout:decorate` giúp tái sử dụng giao diện, đảm bảo DRY và dễ mở rộng hơn.
- `main-layout.html` đóng vai trò khung xương chung cho toàn bộ trang.
- Muốn dùng được `layout:*` thì phải đăng ký `LayoutDialect` vào `SpringTemplateEngine`, nếu không Thymeleaf sẽ không hiểu các thuộc tính mở rộng này.