# [Bài tập 1]: Nguyên tắc cơ bản của REST

## 1. Trong REST, URL phải là danh từ (số nhiều), không được là động từ. Nhận định này đúng hay sai?

**Đúng.** Trong REST, URL chỉ đại diện cho **tài nguyên (resource)** nên phải viết ở dạng **danh từ số nhiều**. Phần "hành động" (lấy, tạo, sửa, xóa) đã được giao cho HTTP Method đảm nhiệm, vì vậy không cần lặp lại trong URL.

### Cách viết chuẩn (ví dụ với API sinh viên)
- `GET /students`
- `POST /students`

### Cách viết không nên dùng
- `GET /getStudents`
- `POST /createStudent`

---

## 2. Các phương thức HTTP thường gặp

| Method | Dùng để làm gì            | Có gửi kèm body? |
|--------|---------------------------|------------------|
| GET    | Truy xuất dữ liệu         | Không            |
| POST   | Thêm mới một bản ghi      | Có               |
| PUT    | Ghi đè toàn bộ bản ghi    | Có               |
| PATCH  | Sửa một vài trường        | Có               |
| DELETE | Loại bỏ bản ghi           | Không            |

---

## 3. So sánh PUT và PATCH

Giả sử trong hệ thống đang có một sản phẩm như sau:

```json
{
    "id": 1,
    "name": "Bút bi",
    "price": 5000
}
```

### Trường hợp gọi PUT `/products/1`

Body gửi lên:

```json
{
    "name": "Bút mực"
}
```

Dữ liệu sau khi cập nhật:

```json
{
    "id": 1,
    "name": "Bút mực",
    "price": null
}
```

Lý do: PUT được hiểu là "thay thế cả bản ghi", nên những trường không xuất hiện trong body sẽ bị xóa hoặc đặt về `null`.

### Trường hợp gọi PATCH `/products/1`

Body gửi lên:

```json
{
    "name": "Bút mực"
}
```

Dữ liệu sau khi cập nhật:

```json
{
    "id": 1,
    "name": "Bút mực",
    "price": 5000
}
```

Lý do: PATCH chỉ chạm vào những trường được gửi lên, các trường còn lại được giữ nguyên trạng thái cũ.

### Tóm lại
- **PUT:** thay thế toàn bộ tài nguyên bằng dữ liệu mới.
- **PATCH:** chỉnh sửa một phần, phần còn lại giữ nguyên.

---

## 4. Một số HTTP Status Code phổ biến

| Mã  | Tên                   | Khi nào trả về                              |
|-----|-----------------------|---------------------------------------------|
| 200 | OK                    | Truy xuất danh sách sinh viên thành công    |
| 201 | Created               | Tạo mới sinh viên thành công                |
| 204 | No Content            | Xóa sinh viên xong, không cần trả dữ liệu   |
| 400 | Bad Request           | Dữ liệu client gửi lên thiếu hoặc sai định dạng |
| 404 | Not Found             | Sinh viên cần thao tác không tồn tại        |
| 500 | Internal Server Error | Có lỗi xảy ra ở phía server                 |
