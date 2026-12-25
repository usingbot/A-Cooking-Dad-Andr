<div align="center">
<img src="media/kettle.svg" alt="" width="68">

# A Cooking Dad 3D · Android

**Nấu một bữa cơm, nhận một chiếc bè, tự chọn hòn đảo tiếp theo.**

[**⬇ Tải APK 1.4.0 · 123,7 MiB**](https://github.com/usingbot/A-Cooking-Dad-Andr/releases/download/v1.4.0/A-Cooking-Dad-3D-v1.4.0-arm64-v8a-x86_64.apk)

Android 7 trở lên · ARM64 và x86_64 · Chơi ngang · Ngoại tuyến · Tiếng Việt
</div>

![Màn hình đầu của game trên Android, nằm giữa rạn san hô](media/an-menu.webp)

[**Xem trang tải và ảnh gameplay**](https://usingbot.github.io/A-Cooking-Dad/) · [Ghi chú bản 1.4.0](https://github.com/usingbot/A-Cooking-Dad-Andr/releases/tag/v1.4.0) · [Các bản trước](https://github.com/usingbot/A-Cooking-Dad-Andr/releases)

## 1.4.0 · Làng tuyết và lò rèn

Bản Android nay cùng nội dung và cùng số phiên bản với Windows.

| Frostbell Bay | Lò rèn Mount Ember |
|---|---|
| ![Bố đi qua quảng trường phủ tuyết](https://usingbot.github.io/A-Cooking-Dad/media/dev19/quang-truong.webp) | ![Bố gõ búa lên cần câu](https://usingbot.github.io/A-Cooking-Dad/media/dev19/lo-ren.webp) |
| Nướng 14 loại bánh, cho tuần lộc ăn bánh gừng, trượt tuyết và câu cá trên hồ băng. | Câu 20 loài mới quanh chân núi, mang tinh thể tới lò để nâng sao và khắc phép cho cần. |

- **Thế giới của bạn** · Đặt tên cho từng thế giới, chọn Sinh tồn hoặc Sáng tạo. Ván cũ tự hiện trong danh sách.
- **Lái bè** · Dùng cụm mũi tên bên trái. Muốn cần tròn, đổi **Kiểu lái tàu** trong **Cài đặt**.
- **Máy ảnh** · Mở từ menu ba chấm trên mọi đảo: tạo dáng, tự chụp, mờ nền và hẹn giờ.
- **Khay đồ câu** · Đổi cần, phao, mồi và kiểu thu dây ngay dưới màn chơi.

[Đọc nhật ký 19 và hướng dẫn cảm ứng](https://github.com/usingbot/A-Cooking-Dad/blob/main/devlogs/DevLog-19.md)

## Trên màn hình cảm ứng

| Đi và tương tác | Chọn bến trên hải đồ | Mở lại thế giới cũ |
|---|---|---|
| ![Nút cảm ứng trên Đảo Dừa](media/an-dao.webp) | ![Hải đồ](media/an-hai-do.webp) | ![Thế giới của bạn](media/an-the-gioi.webp) |
| Cần trái để đi, nút vàng để làm việc trước mặt. | Chọn đảo, đánh dấu hướng rồi tự lái. | Chạm **Chơi tiếp** để về đúng mốc vừa lưu. |

- **Đi bè** · Giữ **Căng buồm** bằng một ngón, đổi làn và nhặt trứng gió bằng ngón còn lại.
- **Bóng chuyền** · Chạy bằng tay trái. Tay phải chạm **Giao bóng**, **Lao cứu** hoặc kéo từ nút **Đập** để ngắm.
- **Câu cá** · Kéo cần ngắm về phía nước, thả để ném. Đưa ngón tay về tâm trước khi nhả nếu muốn hủy.
- **Bố trí nút** · Trong **Tạm dừng**, kéo nút tới chỗ vừa tay, đổi cỡ và độ rõ.

## Cài và chơi

1. Mở APK trên máy Android hỗ trợ OpenGL ES 3. Nếu được hỏi, chỉ cấp quyền cài tệp cho ứng dụng bạn vừa dùng.
2. Chọn **Chơi đơn → Tạo thế giới**. Lần đầu dựng đảo có thể mất vài phút.
3. Nhặt trái dừa trên cát, tới bếp làm ly đầu tiên rồi ra bến gặp Serika để nhận bè.
4. Mở **Tạm dừng → Lưu mốc** trước khi nghỉ. Game cũng tự lưu khi bạn chuyển sang ứng dụng khác.

### Cập nhật từ bản dev

Lưu mốc, thoát game, giữ ứng dụng cũ rồi mở APK mới và chọn **Cập nhật**. APK 1.4.0 ký cùng khóa với dev.28 nên cài đè được. Nếu Android báo khác chữ ký, hãy dừng cài đặt. Gỡ ứng dụng có thể xóa ván chơi. Mốc đã lưu bằng 1.4.0 không mở lại được bằng bản cũ.

## Đồ họa

Khi cài mới, game chọn **Cân bằng** trên điện thoại và **Hiệu năng** trên máy ảo. Bạn có thể đổi trong **Tạm dừng → Đồ họa**. Nếu thấy chậm, thử **Hiệu năng**. Chọn **Cao** hoặc **Ultra** nếu muốn hình ảnh sắc nét hơn.

<details>
<summary>Thông tin bản Android và mã kiểm tra</summary>

1.4.0 · versionCode 36 · `com.usingbot.acookingdad.dev` · 129.705.930 byte · 25/12/2026. Ảnh cảm ứng chụp từ chính APK này trên máy ảo Android 15. Chưa đo tốc độ trên điện thoại ARM64 thật.

[Tải mã SHA-256 của APK 1.4.0](https://github.com/usingbot/A-Cooking-Dad-Andr/releases/download/v1.4.0/SHA256.txt)

`e74f6aa315d492659f9be704417dc2bfb10203a2593585d653d67e466028357a`
</details>
