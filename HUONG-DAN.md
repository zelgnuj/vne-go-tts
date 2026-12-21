# VnE GO TTS

### Biến chữ thành giọng đọc tiếng Việt, lưu thành file âm thanh.

**Bạn cần:** máy Mac chip Apple (M1 trở lên) hoặc Windows 10/11 · có mạng · có Gmail.

**4 bước:** Cài đặt → Lấy API key → Nhập key → Tạo giọng.

---

# 1. Cài đặt

Tải ở đây: **[Trang tải về](https://github.com/zelgnuj/vne-go-tts/releases/latest)**

### 🍎 Mac

1. Tải file **`.zip`**, bấm đúp để giải nén.
2. Kéo **VnE GO TTS** vào thư mục **Applications**.
3. Bấm **chuột phải** vào app → **Mở** → **Mở**.

> Máy báo *"không xác minh được nhà phát triển"*?
> Vào **Cài đặt hệ thống → Quyền riêng tư & Bảo mật** → bấm **Vẫn mở**.

### 🪟 Windows

1. Tải file **`.exe`**, bấm đúp để chạy.
2. Nếu hiện bảng xanh: bấm **Thông tin thêm** → **Vẫn chạy**.
3. Chờ cài xong, app tự mở. Giữ mạng khi cài.

---

# 2. Lấy API key

*API key là "chìa khóa" để dùng giọng đọc của Google. Miễn phí, làm một lần.*

1. Vào **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)** và đăng nhập Gmail.
2. Bấm **Create API key**.
3. Chọn **tạo dự án mới** (project mới).
4. Bấm biểu tượng **sao chép** để copy key.

> ⚠️ **Chỉ dùng dự án miễn phí (Free).** Không dùng dự án đã gắn thẻ ngân hàng, có thể bị tính tiền.

> 🔒 **Giữ key như mật khẩu.** Không gửi cho ai, không chụp màn hình. Mỗi người tự lấy key riêng.

> Tài khoản công ty bị chặn? Dùng Gmail cá nhân.

---

# 3. Nhập key vào app

1. Bấm **Kết nối API** (góc trên bên phải).
2. **Dán key** vào ô (Ctrl+V hoặc Cmd+V).
3. Tick ô **"Khóa thuộc dự án Free Tier"**.
4. Giữ tick **"Nhớ khóa trên máy này"** để lần sau khỏi nhập lại.
5. Bấm **Xác nhận**.

Chấm chuyển sang **xanh** là xong.

![Nhập API key](img/nhap-api-key.jpg)

> Key được lưu mã hóa trên máy bạn. Mac **không hỏi mật khẩu**.

---

# 4. Tạo giọng

![Màn hình chính](img/man-hinh-chinh.jpg)

1. **Dán chữ** vào khung bên trái (bấm nút **Dán** cho nhanh).
2. **Chọn giọng** bên phải (Thời sự, Giải trí, Thể thao).
3. Bấm **Tạo giọng nói**. Chờ vài giây.
4. App tự phát. Ưng thì bấm **Lưu WAV…**

![Kết quả](img/ket-qua.jpg)

> ⚠️ **Nhớ bấm Lưu WAV trước khi tắt app.** Chưa lưu là mất.

**Chưa ưng?** Bấm **Tạo lại**. Bản cũ nằm trong ô danh sách bên trái thanh phát (giữ tối đa 3 bản), bấm để nghe lại.

---

# Mẹo

- **Token:** dưới thanh phát có số token mỗi bản đã dùng. Prompt càng ngắn càng tiết kiệm.
- **Cập nhật:** app tự cập nhật khi mở. Số phiên bản ở góc trên phải; có bản mới thì hiện chấm xanh.
- **Tốc độ:** nút **−** và **+**. 1,0× là bình thường.
- **Prompt:** lời dặn cách đọc. Lỡ sửa hỏng thì bấm **Đặt lại**.
- **Hạn mức:** gói miễn phí có giới hạn mỗi phút và mỗi ngày. Đừng bấm tạo liên tục.

---

# Gặp lỗi?

| Lỗi | Cách xử lý |
|---|---|
| Key không hợp lệ | Copy lại toàn bộ key, dán lại. Vẫn lỗi thì tạo key mới. |
| Báo hết hạn mức (429) | Chờ 1 phút, bấm **Tiếp tục**. Vẫn lỗi thì chờ sang ngày mai. |
| Mất mạng giữa chừng | Có mạng lại, bấm **Tiếp tục**. |
| Không có tiếng | Kiểm tra loa và âm lượng máy. |
| Cửa sổ app trắng (Windows) | Cài **WebView2 Runtime** của Microsoft rồi mở lại. |
| Đổi key khác | **Kết nối API** → chọn **Key 1 / 2 / 3** (lưu được 3 key). Ô trống thì dán key mới → **Xác nhận**. |

Vẫn lỗi? Chụp màn hình (**che key đi**) gửi người quản lý.

---

# Lưu ý

Chữ bạn nhập sẽ được **gửi cho Google** để đọc. Gói miễn phí, Google có thể dùng dữ liệu này.
**Không nhập nội dung mật.**
