# VnE GO TTS · Hướng dẫn cài đặt và sử dụng

**VnE GO TTS** là ứng dụng biến một đoạn văn thành file âm thanh giọng đọc tiếng Việt (định dạng WAV). Bạn dán chữ vào, chọn một giọng, bấm một nút, rồi lưu file về máy.

Ứng dụng dùng dịch vụ đọc của Google (Gemini) nên cần **mạng Internet** và một **API key**: một dãy ký tự giống như chìa khóa riêng của bạn. Phần 2 hướng dẫn lấy chìa khóa này, hoàn toàn miễn phí.

**Nội dung**

1. [Cài đặt ứng dụng (Mac hoặc Windows)](#1-cài-đặt-ứng-dụng)
2. [Lấy API key từ Google (làm một lần)](#2-lấy-api-key-từ-google)
3. [Nhập API key vào ứng dụng (làm một lần)](#3-nhập-api-key-vào-ứng-dụng)
4. [Tạo giọng đọc đầu tiên](#4-tạo-giọng-đọc-đầu-tiên)
5. [Một vài mẹo hữu ích](#5-một-vài-mẹo-hữu-ích)
6. [Gặp sự cố thì làm gì?](#6-gặp-sự-cố-thì-làm-gì)
7. [Lưu ý về quyền riêng tư](#7-lưu-ý-về-quyền-riêng-tư)

> **Bạn cần chuẩn bị**
> Máy tính **Mac dùng chip Apple** (M1, M2, M3… từ năm 2020 trở lại đây) hoặc máy **Windows 10/11 64-bit** · có kết nối Internet · một tài khoản Google (Gmail). Mac đời cũ dùng chip Intel hiện **chưa được hỗ trợ**.

---

## 1. Cài đặt ứng dụng

Tải file cài đặt ở trang phát hành mới nhất: **[github.com/zelgnuj/vne-go-tts/releases/latest](https://github.com/zelgnuj/vne-go-tts/releases/latest)**. Kéo xuống phần **Assets** và chọn đúng file theo máy của bạn.

### Trên máy Mac

1. Tải file `VnE-GO-TTS-mac-arm64.zip`. Nhấp đúp vào file để giải nén, bạn sẽ thấy biểu tượng **VnE GO TTS**.
2. Dùng chuột kéo biểu tượng đó vào thư mục **Applications** (Ứng dụng) ở thanh bên trái cửa sổ Finder.
3. Mở **Launchpad** hoặc thư mục Applications, **nhấp chuột phải** (hoặc giữ phím Control và nhấp) vào **VnE GO TTS**, chọn **Mở**, rồi bấm **Mở** một lần nữa ở hộp thoại hiện ra.

> ⚠️ **Nếu máy báo “không thể mở vì không xác minh được nhà phát triển”**
> Đây là bình thường với ứng dụng nội bộ. Mở **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**, kéo xuống phần **Bảo mật**, bấm **Vẫn mở** cạnh dòng nhắc tên ứng dụng, rồi nhập mật khẩu máy nếu được hỏi. Từ những lần sau chỉ cần mở như bình thường.

### Trên máy Windows

1. Tải file `VnE-GO-TTS-Windows-x64-setup.exe` và nhấp đúp để chạy.
2. Nếu hiện bảng xanh **“Windows đã bảo vệ PC của bạn”**: bấm **Thông tin thêm**, rồi bấm **Vẫn chạy**.
3. Chờ vài giây. Cài xong, ứng dụng tự mở và có biểu tượng **VnE GO TTS** ngoài màn hình Desktop và trong menu Start.

> ℹ️ **Cần Internet khi cài**
> Ứng dụng cần thành phần **Microsoft Edge WebView2**. Hầu hết máy Windows đã có sẵn. Nếu máy chưa có, bộ cài sẽ **tự tải và cài** giúp bạn, nên lúc cài hãy giữ kết nối mạng và chờ thêm khoảng một phút. Nếu sau khi cài cửa sổ ứng dụng vẫn trắng, tìm trên Google “WebView2 Runtime”, tải bản *Evergreen Standalone* của Microsoft, cài xong rồi mở lại ứng dụng.

---

## 2. Lấy API key từ Google

Việc này chỉ làm **một lần**. Chuẩn bị khoảng 5 phút.

1. Mở trình duyệt (Chrome, Safari, Edge…) và vào địa chỉ **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)**. Hoặc trong ứng dụng, bấm **Kết nối API** rồi bấm dòng chữ **Lấy API key ↗**.
2. **Đăng nhập bằng tài khoản Google** (Gmail). Nếu là lần đầu, Google có thể hiện bảng điều khoản sử dụng: đọc và bấm đồng ý.
3. Bấm nút **Create API key** (Tạo khóa API).
4. Google sẽ hỏi gắn khóa vào **dự án (project)** nào. Hãy chọn **tạo dự án mới** (“Create API key in new project”). Dự án mới tạo luôn ở gói **miễn phí (Free Tier)**.
5. Khóa hiện ra, là một dãy chữ và số dài, thường bắt đầu bằng `AIza…`. Bấm biểu tượng **sao chép** (hai tờ giấy chồng nhau) bên cạnh để chép khóa vào bộ nhớ tạm.

> ⚠️ **Rất quan trọng: chỉ dùng dự án miễn phí**
> Không dùng khóa thuộc dự án đã bật **thanh toán (billing)** hoặc đã gắn thẻ ngân hàng, vì có thể bị tính tiền. Nếu không chắc, vào [aistudio.google.com/projects](https://aistudio.google.com/projects) để xem dự án của bạn đang ở gói nào. Dự án miễn phí sẽ ghi là **Free**. Nếu thấy gói trả phí, hãy tạo một dự án mới để lấy khóa khác.

> ⚠️ **Giữ kín API key như mật khẩu**
> Đừng gửi khóa cho người khác, đừng đăng lên nhóm chat hay chụp màn hình có hiện khóa. Mỗi đồng nghiệp nên tự lấy khóa của riêng mình. Nếu lỡ lộ khóa, vào lại trang [aistudio.google.com/apikey](https://aistudio.google.com/apikey), xóa khóa đó và tạo khóa mới.

> ℹ️ **Tài khoản Google của cơ quan**
> Một số tài khoản công ty (Google Workspace) bị quản trị viên chặn không cho lấy API key. Nếu gặp tình huống đó, hãy dùng Gmail cá nhân hoặc nhờ bộ phận IT mở quyền. Giao diện trang của Google đôi khi đổi tên nút hoặc vị trí, nhưng các bước chính vẫn như trên.

---

## 3. Nhập API key vào ứng dụng

1. Mở ứng dụng **VnE GO TTS**. Ở góc trên bên phải có nút **● Kết nối API** với chấm vàng. Bấm vào đó.
2. Bấm vào ô **Gemini API key**, rồi dán khóa đã sao chép: nhấn **Ctrl + V** (Windows) hoặc **Cmd ⌘ + V** (Mac). Khóa hiện thành các dấu chấm để che đi, đây là bình thường.
3. Đánh dấu vào ô **“Tôi đã kiểm tra dự án đang ở Free Tier”**.
4. Trong bản cài trên máy, có thêm ô **“Lưu vào kho khóa và tự dùng khi mở ứng dụng”**. Nên đánh dấu để lần sau không phải dán lại.
5. Bấm **Xác nhận**. Chấm ở góc phải chuyển sang **xanh**, chữ đổi thành **“Đã nhập API key”**: bạn đã sẵn sàng.

![Hộp thoại kết nối API](img/nhap-api-key.jpg)

*Hộp thoại “Kết nối Google AI Studio”: dán khóa, đánh dấu ô Free Tier, bấm Xác nhận.*

> ℹ️ **Máy Mac hỏi mật khẩu khi lưu khóa?**
> Đó là kho khóa của macOS (Keychain). Hãy nhập mật khẩu đăng nhập máy và chọn **Luôn cho phép**. Nếu sau một lần cập nhật ứng dụng báo **“Cần cấp quyền”**, bấm nút **Cấp quyền truy cập kho khóa** trong hộp thoại và làm tương tự.

---

## 4. Tạo giọng đọc đầu tiên

![Màn hình chính của ứng dụng](img/man-hinh-chinh.jpg)

*Màn hình chính. Bên trái là nơi dán kịch bản, bên phải là chọn giọng và chỉnh cách đọc.*

1. **Dán văn bản** cần đọc vào khung **Kịch bản** bên trái. Có thể gõ trực tiếp, hoặc bấm **Nhập TXT** để mở một file chữ `.txt`. Nút thùng rác dùng để xóa sạch khung.
2. **Chọn mẫu giọng** ở khung **Mẫu giọng** bên phải: **Thời sự** (nghiêm túc, rõ ràng), **Giải trí · Nữ**, **Giải trí · Nam**, **Thể thao** (sôi nổi). Mẫu đang chọn được viền sáng.
3. *(Không bắt buộc)* Chỉnh **Tốc độ chung** bằng nút **−** và **+**. 1,0× là tốc độ bình thường, 1,1× nhanh hơn một chút. Có thể đổi thêm giọng đọc, vùng miền, cảm xúc ở các ô bên dưới.
4. Bấm **▷ Nghe thử** để nghe nhanh **câu đầu tiên** trước khi đọc cả bài. Ứng dụng sẽ hỏi xác nhận vì mỗi lần nghe thử cũng tính là một lượt dùng.
5. Hài lòng rồi thì bấm nút tím **Tạo giọng nói**. Bên dưới sẽ hiện vòng xoay kèm số giây đã chờ, và một thanh tiến trình chạy ở mép dưới. Đoạn văn càng dài thì càng lâu, thường từ vài giây đến vài chục giây.
6. Khi xong, một thanh phát nhạc hiện ra ở cuối cửa sổ và **tự phát**. Bấm nút tròn để tạm dừng, kéo thanh để tua.
7. **Bấm Lưu WAV…** để lưu file âm thanh vào máy, chọn thư mục rồi bấm Lưu.

![Kết quả sau khi tạo giọng](img/ket-qua.jpg)

*Sau khi tạo xong, thanh phát nằm ở cuối cửa sổ. Nhớ bấm “Lưu WAV…” trước khi tắt ứng dụng.*

> ⚠️ **Nhớ lưu file trước khi tắt ứng dụng**
> Các bản đọc chỉ được giữ tạm trong lúc ứng dụng đang mở (tối đa 3 bản gần nhất). Tắt ứng dụng mà chưa bấm **Lưu WAV…** thì bản đó sẽ mất.

### Muốn đọc lại cho hay hơn?

Bấm **Tạo lại**: Google sẽ đọc một bản mới, có thể hơi khác bản trước. Các bản cũ nằm trong **ô danh sách ở góc trái thanh phát** (ví dụ “Bản 1 · Sadaltager”). Bấm vào đó để chuyển qua nghe lại bản cũ và so sánh, rồi chọn bản ưng nhất để lưu.

---

## 5. Một vài mẹo hữu ích

- **Dòng “… lượt API dự kiến”** ở thanh dưới cho biết lần tạo này sẽ tốn bao nhiêu lượt dùng. Gói miễn phí của Google có **hạn mức mỗi phút và mỗi ngày**, nên đừng bấm tạo liên tục quá nhiều lần. Bấm **Hạn mức ↗** để xem bạn còn bao nhiêu.
- **Công tắc “Gộp đoạn”** (góc dưới khung kịch bản) gộp các đoạn ngắn lại với nhau để tiết kiệm lượt dùng. Nên để bật.
- **Khung Prompt** là lời dặn cách đọc gửi cho giọng (ví dụ nhấn nhá, ngắt nghỉ thế nào). Mỗi mẫu có sẵn lời dặn phù hợp. Nếu lỡ sửa hỏng, bấm **Đặt lại** để trở về như ban đầu.
- **Lưu mẫu riêng:** chỉnh xong giọng, tốc độ, prompt ưng ý thì bấm **+ Lưu mẫu**, đặt tên để dùng lại lần sau.
- **Lịch sử:** nút **Lịch sử** ở góc trên bên trái lưu lại các kịch bản đã đọc gần đây, bấm vào để mở lại mà không tốn lượt dùng.
- **Đọc đúng số và tên riêng:** nên viết số, ngày tháng, từ viết tắt theo cách bạn muốn nghe. Ví dụ viết “hai mươi hai độ C” nếu thấy máy đọc chưa đúng.
- **Cập nhật ứng dụng:** khi có bản mới, nút hình hai mũi tên xoay ở góc trên bên phải cho bạn kiểm tra và cài đặt ngay trong ứng dụng.

---

## 6. Gặp sự cố thì làm gì?

| Hiện tượng | Cách xử lý |
|---|---|
| Bấm tạo mà ứng dụng mở hộp “Kết nối API” | Chưa nhập khóa. Làm theo Phần 3. |
| Báo khóa không hợp lệ | Khóa dán thiếu hoặc thừa ký tự (hay bị thừa dấu cách). Quay lại trang Google, sao chép lại toàn bộ khóa và dán lại. Nếu vẫn lỗi, tạo khóa mới. |
| Báo hết hạn mức, “429”, hoặc “quota” | Bạn đã dùng nhiều trong thời gian ngắn. Chờ khoảng 1 phút rồi bấm **Tiếp tục**. Nếu vẫn báo lỗi, đợi sang ngày hôm sau vì hạn mức ngày đã hết. |
| Đang chạy thì mất mạng hoặc lỗi giữa chừng | Không sao, các đoạn đã đọc xong được giữ lại. Kiểm tra mạng rồi bấm **Tiếp tục** để làm nốt các đoạn còn thiếu. |
| Chờ rất lâu không thấy xong | Có thể mạng chậm hoặc đoạn văn rất dài. Bấm **Dừng**, chia nhỏ văn bản thành vài lần rồi thử lại. |
| Đọc sai tên riêng, số, từ viết tắt | Viết lại thành chữ như bạn muốn nghe, hoặc thêm lời dặn vào khung Prompt, rồi bấm Tạo lại. |
| Nghe không có tiếng | Kiểm tra loa và âm lượng máy. Thử mở một file nhạc khác để loại trừ lỗi loa. |
| Mac không cho mở ứng dụng | Xem lại khung cảnh báo ở Phần 1 (Quyền riêng tư & Bảo mật → Vẫn mở). |
| Windows chặn file cài đặt | Bấm “Thông tin thêm” rồi “Vẫn chạy” (Phần 1). |
| Muốn đổi sang API key khác | Bấm nút góc phải trên cùng, dán khóa mới, đánh dấu ô Free Tier rồi Xác nhận. Muốn xóa khóa khỏi máy thì bấm **Quên khóa**. |

Nếu vẫn gặp khó khăn, chụp lại màn hình (**không để lộ API key**) và gửi cho người quản lý ứng dụng.

---

## 7. Lưu ý về quyền riêng tư

- Khi bạn bấm tạo giọng, **nội dung văn bản và lời dặn cách đọc được gửi đến Google** để xử lý.
- Với gói miễn phí, Google có thể dùng dữ liệu này để cải thiện sản phẩm của họ. Vì vậy **không nhập nội dung mật, chưa được phép công bố hoặc thông tin cá nhân nhạy cảm**.
- API key chỉ nằm trên máy của bạn (trong kho khóa của hệ điều hành nếu bạn chọn lưu). Ứng dụng không gửi khóa cho ai ngoài Google.

---

*Giao diện của Google AI Studio có thể thay đổi theo thời gian; nếu thấy khác, hãy tìm nút có ý nghĩa tương tự.*
