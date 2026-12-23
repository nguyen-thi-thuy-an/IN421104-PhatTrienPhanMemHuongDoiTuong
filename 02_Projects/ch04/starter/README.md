# Ch04 — EF Core, PostgreSQL và Full API: EduHub Database 

Bài tập Ch04, đánh giá theo HĐ1.3 (Bài tập chương). Đọc đề bài đầy đủ ở `../de-bai.html` và rubric ở `../rubric.html`.
CLO liên quan: CLO1, CLO2, CLO4 (và CLO5, CLO7 qua quy trình Pull Request và tự nghiên cứu).

## Chạy

```bash
docker compose up -d                       # PostgreSQL 16 (DB_PORT=5433 nếu cổng 5432 đã bị chiếm)
dotnet build
dotnet test                                # test dùng SQLite in-memory và Moq, không cần PostgreSQL
dotnet run --project EduHub.API --urls http://localhost:5000     # Swagger: http://localhost:5000/swagger
```

Migration `Init` đã có sẵn; API tự migrate và seed khi chạy ở Development.

## Ghi chú thiết kế

1. Repository được tạo theo nhu cầu truy vấn thật: Event, Club, Registration có truy vấn riêng và cần mock khi test. Member chỉ được đọc để kiểm tra tồn tại nên không cần `IMemberRepository`. `IRepository<T>` tổng quát chỉ bọc lại `DbSet<T>`, không thêm giá trị.
2. `IUnitOfWork`: lý do giữ là Application không phụ thuộc EF Core và dễ kiểm tra bằng Moq rằng chỉ lưu một lần. Lý do bỏ là `DbContext` vốn đã là Unit of Work, thêm một lớp bọc là thừa với dự án nhỏ.
