# Nhật ký thực hiện bài tập 2 — Ứng dụng VocabGo

- **Sinh viên thực hiện:** Dương Thị Anh Phương
- **Mã sinh viên:** `K235480106056`
- **Lớp:** `K59KTP` (Nhóm học phần `59KMT`)
- **Trường:** Trường Đại học Kỹ thuật Công nghiệp – Đại học Thái Nguyên
- **Tên ứng dụng:** VocabGo – Chinese Vocabulary Learning
- **Thời gian thực hiện:** 29/12/2026 – 30/12/2026
- **Link GitHub:** https://github.com/dg-phg/BaiTap2_VibeCoding_VocabGo

---

## 1. Ý tưởng ban đầu và mục tiêu

Do đang tự học tiếng Trung Giản thể theo lộ trình HSK 1–6, em muốn làm một ứng dụng Android đơn giản, dễ dùng để tự ôn từ vựng hằng ngày trên điện thoại.

Mục tiêu đặt ra cho app **VocabGo**:
- Dùng được offline cho các chức năng học chính, không cần tạo tài khoản.
- Có sẵn kho từ vựng tiếng Trung Giản thể (HSK 1–6) kèm chữ Hán, Pinyin, nghĩa tiếng Việt và câu ví dụ.
- Học từ bằng Flashcard, làm trắc nghiệm ôn tập, dịch câu hai chiều Trung – Việt và có thể ghim từ mới ra màn hình chính điện thoại để nhìn là nhớ.

## 2. Các chức năng chính của ứng dụng

1. **Trang chủ (Dashboard):** Hiển thị số từ đã học, tiến độ theo từng cấp độ HSK 1–6 và biểu đồ học tập 7 ngày gần nhất lấy dữ liệu từ Room Database.
2. **Kho từ vựng:** Hơn 5.600 từ tiếng Trung Giản thể HSK 1–6, hỗ trợ thêm/sửa/xóa, tìm kiếm, lọc theo HSK/chủ đề/yêu thích, nghe phát âm và ghim từ ra màn hình chính.
3. **Flashcard:** Lật thẻ 2 mặt, lọc theo HSK hoặc chủ đề, ưu tiên các từ chưa nhớ và lưu lại trạng thái học.
4. **Kiểm tra từ vựng (Quiz):** Chọn ôn theo từng cấp HSK 1–6 hoặc trộn lẫn, gồm 4 dạng câu hỏi trắc nghiệm và lưu lại điểm số sau mỗi lần làm bài.
5. **Dịch câu & Phân tích ngữ pháp:** Dịch hai chiều Trung ↔ Việt (hỗ trợ dịch online và tra cứu offline), có nút Micro nhập bằng giọng nói, tách từ vựng trong câu và lưu lại câu đã dịch.
6. **Widget ghi chú ngoài màn hình chính:** Hiển thị từ mới ngay trên màn hình chính điện thoại, bấm chuyển *Từ khác* hoặc *Đã nhớ* mà không cần mở app.
7. **Cá nhân & Cài đặt:** Chỉnh tên hiển thị, mục tiêu số từ mỗi ngày, cấp độ HSK, hẹn giờ nhắc học hằng ngày, bật/tắt đọc phát âm (TTS) và chế độ tối (Dark Mode).

## 3. Bước 1 — Xây dựng và tinh chỉnh prompt

Em dùng ChatGPT để trao đổi ý tưởng, lên danh sách màn hình, thiết kế giao diện màu pastel nhẹ nhàng, chốt cấu trúc dữ liệu Room và viết lại thành một bản prompt đầy đủ trước khi đưa sang Google AI Studio.

![Xây dựng và tinh chỉnh prompt trên ChatGPT](images/01-y-tuong-prompt.png)

## 4. Bước 2 — Sinh mã nguồn bằng Google AI Studio

Sau khi có prompt hoàn chỉnh, em đăng nhập Google AI Studio bằng tài khoản trường (`k235480106056@tnut.edu.vn`), dán prompt vào để AI sinh cấu trúc dự án, các file cấu hình Gradle và mã nguồn Kotlin (Jetpack Compose, Room Database, ViewModel, Navigation, TTS và thông báo nhắc học).

![Đưa prompt hoàn chỉnh vào Google AI Studio](images/02-aistudio-prompt.png)

![Google AI Studio sinh cấu trúc thư mục và cấu hình Gradle](images/03-aistudio-sinh-code.png)

![Google AI Studio sinh các file mã nguồn Kotlin](images/04-aistudio-files.png)

## 5. Chỉnh sửa và bổ sung trong quá trình kiểm thử

Trong lúc mở code lên chạy thử, em có chỉnh sửa và bổ sung thêm một số chỗ cho sát nhu cầu học hơn:
- Đưa bộ dữ liệu hơn 5.600 từ vựng tiếng Trung Giản thể (HSK 1–6) vào file `app/src/main/assets/vocab_seed.json` để nạp sẵn một lần khi mở app lần đầu.
- Thêm lối tắt các cấp độ HSK 1–6 ngay ngoài Trang chủ để bấm vào học Flashcard nhanh hơn.
- Bổ sung nút Micro nhập giọng nói ở màn hình Dịch câu và bộ lọc HSK 1–6 ở phần Trắc nghiệm.
- Làm thêm Widget ghi chú từ mới ngoài màn hình chính (`VocabNoteWidgetProvider`).

## 6. Bước 3 — Đưa lên GitHub và biên dịch APK trên Android Studio

Em tạo file `.gitignore` để bỏ qua các file cấu hình cục bộ (`local.properties`, `build/`, `.gradle/`, `.idea/`), đẩy mã nguồn lên GitHub ở chế độ Public tại: https://github.com/dg-phg/BaiTap2_VibeCoding_VocabGo.

Sau đó mở dự án trên **Android Studio**, chạy Gradle Sync và build ra file `app-debug.apk` (khoảng 16.6 MB).

![Mở dự án VocabGo và kiểm tra file app-debug.apk trên Android Studio](images/05-android-studio-apk.png)

## 7. Bước 4 — Cài đặt và chạy thử trên điện thoại thật

Em chép file `app-debug.apk` sang điện thoại Android, cài đặt và thử lần lượt các màn hình chính của ứng dụng:

### Widget ghi chú từ mới ngoài màn hình chính
Widget hiện từ vựng Giản thể (*过去 – guòqù – Quá khứ, đã qua*) kèm câu ví dụ, có sẵn 2 nút *Từ khác* và *Đã nhớ* để bấm trực tiếp.

![Tiện ích ghi chú từ mới VocabGo ngoài màn hình chính](images/06-widget-man-hinh-chinh.jpg)

### Trang chủ, lộ trình HSK 1–6 và biểu đồ học tập

![Giao diện Trang chủ Dashboard và lộ trình HSK 1-6](images/07-giao-dien-trang-chu.jpg)

![Biểu đồ học tập 7 ngày và danh sách chủ đề đang học](images/08-bieu-do-va-chu-de.jpg)

### Kho từ vựng và Flashcard

![Kho từ vựng Tiếng Trung Giản thể tìm kiếm và lọc HSK](images/09-kho-tu-vung.jpg)

![Học từ vựng bằng Flashcard lật 3D](images/10-giao-dien-flashcard.jpg)

### Dịch câu, phân tích từ và nhập giọng nói bằng Micro

![Giao diện Dịch thuật và Phân tích câu hai chiều](images/11-giao-dien-dich-cau.jpg)

![Nhập câu tiếng Trung bằng giọng nói qua Micro](images/12-nhap-giong-noi-mic.jpg)

### Màn hình Cá nhân và Cài đặt

![Màn hình Cá nhân và lối tắt ghim ghi chú ra màn hình chính](images/13-ca-nhan-tien-ich.jpg)

![Cài đặt cấp độ HSK, nhắc nhở hằng ngày, phát âm TTS và Dark Mode](images/14-cai-dat-nhac-nho.jpg)

## 8. Khó khăn gặp phải và dự định cải tiến

### Khó khăn khi làm
- **Lỗi không mở được Micro trên điện thoại:** Lúc đầu thử bấm nút nhập giọng nói thì máy không phản hồi do chưa cài gói *Speech Recognition & Synthesis from Google* và Android 11+ cần khai báo `<queries>` trong `AndroidManifest.xml`. Sau khi thêm `<queries>`, viết thêm phần gọi `SpeechRecognizer` dự phòng và cài gói dịch vụ giọng nói của Google trên máy thì tính năng chạy ổn.
- **Nạp hơn 5.600 từ vựng bị chậm ở lần đầu:** Em chuyển dữ liệu sang file `assets/vocab_seed.json` và cho nạp gọn trong một transaction của Room nên mở app nhanh hơn nhiều.

### Hướng phát triển thêm
- Thêm thuật toán ôn tập lặp lại ngắt quãng (Spaced Repetition) cho Flashcard.
- Thêm phần tập viết thứ tự nét chữ Hán trực tiếp trên màn hình.
- Hỗ trợ sao lưu và đồng bộ tiến độ học sang thiết bị khác.
