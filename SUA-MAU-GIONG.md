# Sửa mẫu giọng

Mẫu giọng nằm trong file **[templates.json](templates.json)**. Sửa file này, mọi máy cài app sẽ tự nhận prompt mới.

## Cách sửa

1. Mở **[templates.json](templates.json)** trên GitHub.
2. Bấm biểu tượng **✏️ bút chì** (Edit) ở góc phải.
3. Sửa chữ trong phần `"prompt"`. Mỗi dòng là một chuỗi nằm trong dấu `" "`.
4. Bấm **Commit changes** → **Commit changes**.

Xong. Chờ khoảng **5 phút**, các máy sẽ nhận bản mới.

## Máy khác nhận khi nào?

- Khi **mở app**.
- Hoặc bấm nút **↻** cạnh chữ **Mẫu giọng**.

## Một mẫu gồm gì?

```json
{
  "name": "Thời sự",
  "voice": "Sadaltager",
  "accent": "Hà Nội (miền Bắc)",
  "mood": "Nghiêm túc",
  "prompt": [
    "Vai trò: ...",
    "Ngữ điệu: ..."
  ]
}
```

| Mục | Ý nghĩa |
|---|---|
| `name` | Tên hiện trên nút (tối đa 36 chữ) |
| `voice` | Tên giọng của Google, ví dụ `Kore`, `Puck` |
| `accent` | `Không chỉ định`, `Hà Nội (miền Bắc)`, `Miền Bắc`, `Miền Trung`, `Miền Nam` |
| `mood` | `Theo hướng dẫn`, `Nghiêm túc`, `Tự tin`, `Điềm tĩnh`, `Vui tươi`, `Truyền cảm`, `Trang trọng`, `Hào hứng` |
| `prompt` | Lời dặn cách đọc, mỗi dòng một ý |

## Thêm hoặc xóa mẫu

- **Thêm:** copy một khối `{ ... }`, dán sau dấu `,`, đổi `name` và nội dung.
- **Xóa:** xóa cả khối `{ ... }` và dấu `,` thừa.
- Tối đa **12 mẫu**, tên **không trùng nhau**.

## Cần nhớ

- **Dấu phẩy và ngoặc phải đúng.** Sai một dấu, app sẽ bỏ qua file và giữ mẫu cũ. Không hỏng gì cả.
- Ai **đã tự sửa prompt trên máy mình** thì giữ bản của họ. Họ bấm **Đặt lại** để lấy prompt mới.
- Mẫu do từng người tự **Lưu mẫu** là riêng, không đồng bộ.
- File này **công khai**. Đừng ghi thông tin mật.
