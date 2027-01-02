<div align="center">

<img src="icon.png" width="96" alt="Biểu tượng UniCap">

# UniCap

**Chụp và quay màn hình, đánh dấu, dán vào chat.**<br>
**Viết bằng Rust: siêu nhẹ, siêu nhanh.** Miễn phí, không cần cài đặt.

![Phiên bản](https://img.shields.io/badge/phi%C3%AAn_b%E1%BA%A3n-1.5.2-1E88E5)
![Language: Rust](https://img.shields.io/badge/Language-Rust-CE412B?logo=rust)
[![License: Freeware](https://img.shields.io/badge/License-Freeware-2E7D32)](LICENSE)
![Windows](https://img.shields.io/badge/Windows-10_%7C_11-0078D4)
![macOS](https://img.shields.io/badge/macOS-beta-555555)
![Ubuntu](https://img.shields.io/badge/Ubuntu-beta-E95420)
![Linux Mint](https://img.shields.io/badge/Linux_Mint-beta-69A84F)

[Tải về](#tải-về) · [Cách dùng](#cách-dùng) · [Phím tắt](#phím-tắt-khi-đang-chụp) · [Hỏi đáp](#hỏi-đáp) · [English](#english)

<img src="gioi-thieu.png" alt="UniCap">

</div>

## Siêu nhẹ, siêu nhanh nhờ Rust

UniCap viết bằng **Rust**, mở là chạy, không cần cài đặt.

| | |
|---|---|
| **Siêu nhẹ** | Bản Windows là một file khoảng **0,4 MB**, tải về chỉ 0,2 MB |
| **Siêu nhanh** | Nhấn phím tắt, màn hình chụp hiện ra sau khoảng **0,06 giây** |
| **Ít tốn RAM** | Quay video liền 4 phút trên Linux Mint chỉ dùng khoảng **5,6 MB** RAM |

## Tải về

| Hệ điều hành | File tải | Dung lượng |
|---|---|---|
| **Windows** 10, 11 (64-bit) | [**UniCap.zip**](https://github.com/ntycle/UniCap/releases/latest/download/UniCap.zip) | 0,2 MB |
| **macOS** 11 trở lên, Apple Silicon và Intel *(beta)* | [**UniCap-macOS.dmg**](https://github.com/ntycle/UniCap/releases/latest/download/UniCap-macOS.dmg) | 1,5 MB |
| **Ubuntu** 22.04, 24.04, 26.04 *(beta)* | [**UniCap-Ubuntu.tar.gz**](https://github.com/ntycle/UniCap/releases/latest/download/UniCap-Ubuntu.tar.gz) | 1,0 MB |
| **Linux Mint** 21.3, 22, 27 *(beta)* | [**UniCap-LinuxMint.tar.gz**](https://github.com/ntycle/UniCap/releases/latest/download/UniCap-LinuxMint.tar.gz) | 1,0 MB |

Bản macOS và Linux đang thử nghiệm. Bản macOS đã chạy thử trên macOS 15 và 26. Bản Linux dành cho máy Intel/AMD 64-bit. Gặp lỗi, bạn báo giúp tại [Issues](https://github.com/ntycle/UniCap/issues).

## Cách dùng

1. **Mở ứng dụng.** Trên Windows và Linux, giải nén file tải về rồi mở `UniCap.exe` (Windows) hoặc nhấp đúp `UniCap` (Linux). Trên macOS, mở file `.dmg`, kéo `UniCap` sang **Applications**, rồi xem [cách mở lần đầu](#mở-lần-đầu-trên-macos). Ứng dụng mở ra bằng tiếng Anh, bấm nút **Tiếng Việt** trong cửa sổ Settings để đổi.
2. **Chụp.** Nhấn `Ctrl+Shift+Z`, kéo chuột chọn vùng, hoặc nhấp vào một cửa sổ để chụp cả cửa sổ đó.
3. **Đánh dấu.** Thêm mũi tên, khung, chữ, số thứ tự...
4. **Gửi.** Nhấn `Enter` để chép, rồi `Ctrl+V` vào ô chat (macOS: `Cmd+V`).

### Quay video

1. Nhấn `Ctrl+Shift+Z`, chọn vùng rồi nhấn `R` (hoặc nút tròn đỏ).
2. Hình đã vẽ và chỗ đã làm mờ trước khi nhấn `R` được giữ lại trong video. Muốn vẽ thêm khi đang quay, bấm một công cụ trên thanh quay. Nút mũi tên bốn chiều dùng để dời hoặc sửa hình đã vẽ. Nút **Làm mờ** che thông tin riêng ngay trong video. Nhấn `Esc` để trở lại dùng chuột bình thường.
3. Nhấn `Ctrl+Shift+Z` lần nữa hoặc nút **Dừng**. Video MP4 nằm trong thư mục lưu, cùng chỗ với ảnh.

**Tạm dừng:** bấm nút hai vạch hoặc `Alt+P` (macOS: `Option+P`), bấm lần nữa để quay tiếp. Khung đổi sang màu vàng khi đang dừng. Phần tạm dừng không có trong video. Trên Linux phiên Wayland, hãy dùng nút.

Muốn video có tiếng, bấm nút **loa** (tiếng máy tính) hoặc **micro** trên thanh quay, bật tắt được ngay khi đang quay. Cả hai mặc định tắt.

Trên macOS, quay video cần bản 12.3 trở lên, thu tiếng máy tính cần bản 13 trở lên. Trên Linux Mint, dùng phiên Cinnamon thường, phiên Wayland chưa quay được.

Khi đang quay, nhấn `Ctrl` kèm số để đổi công cụ (số ghi ở góc mỗi nút), `Ctrl+1` để trở lại dùng chuột.

**Hiệu ứng chuột:** khi bắt đầu quay, sáu hiệu ứng nằm sẵn dưới nút con trỏ: làm nổi con trỏ, con trỏ to dễ thấy (mũi tên hoặc bàn tay chỉ, sáu màu), làm nổi cú nhấp, hình con chuột cho biết đang nhấp nút nào, tiếng nhấp chuột, kính lúp. Bấm nút con trỏ hoặc `Ctrl+1` để cất hay mở lại. Khi bật kính lúp, giữ `Ctrl` để phóng to chỗ con trỏ, ngắm xong thì nhả `Ctrl` rồi nhấp. Tất cả mặc định tắt. Trên Windows và macOS, con trỏ to thay con trỏ của máy tới khi quay xong. Trên Linux, vòng sáng, con trỏ to, vòng nhấp và hình con chuột chỉ thấy trong video, và các hiệu ứng này cần phiên Xorg.

### Ghim ảnh để đối chiếu

Chọn vùng rồi nhấn `P` (hoặc nút ghim ở giữa, phía trên vùng chọn). Ảnh nằm nổi trên các cửa sổ khác:

- Kéo để dời, lăn chuột để phóng to, thu nhỏ.
- Giữ `Ctrl` và lăn chuột để làm trong, nhìn xuyên xuống bên dưới.
- Nhấp đúp hoặc bấm nút X để đóng.

### Chụp cả trang dài

1. Nhấn `Ctrl+Shift+Z`, chọn vùng có nội dung cần cuộn rồi nhấn `D` (hoặc nút cuộn, bên trái nút tròn đỏ).
2. Tự cuộn trang xuống từ từ. Nếu thanh báo **Lost track**, cuộn ngược lên một chút rồi đi chậm hơn.
3. Nhấn `Ctrl+Shift+Z` lần nữa. Ảnh dài nằm sẵn để dán và cũng được lưu vào thư mục ảnh.

Các điều kiện trên macOS và Linux Mint giống như khi quay video.

### Mở lần đầu trên macOS

macOS chặn ứng dụng chưa đăng ký với Apple và yêu cầu cấp quyền chụp màn hình. Bạn chỉ cần làm một lần:

1. Mở `UniCap` trong thư mục **Applications**. Khi macOS báo chặn, bấm **Done**.
2. Mở **System Settings > Privacy & Security**, kéo xuống dưới, bấm **Open Anyway**.
3. Trong cửa sổ UniCap, bấm **Open permission page**, bật UniCap trong danh sách, rồi quay lại bấm **Restart UniCap**.

## Tính năng

- **Chụp một vùng, một cửa sổ** hoặc cả màn hình, có kính lúp để canh chính xác từng điểm ảnh
- **Chụp cuộn** cả trang web, tài liệu, đoạn chat dài thành một ảnh
- **Ghim ảnh lên màn hình** để đối chiếu thông tin trong lúc làm việc khác
- **Quay video** vùng chọn ra file MP4, tối đa 60 hình/giây, vẽ được ngay khi đang quay
- **Tạm dừng, quay tiếp** trong cùng một video
- **Thu tiếng** máy tính và micro khi quay video, bật tắt lúc nào cũng được
- **Hiệu ứng chuột** trong video: vòng sáng quanh con trỏ, vòng lan ra khi nhấp, con trỏ to dễ thấy, hình chuột trái hay phải, tiếng nhấp, kính lúp
- **Đánh dấu:** mũi tên, đường thẳng, khung và elip (viền hoặc đặc màu), bút vẽ, bút dạ quang, chữ
- **Mũi tên, khung kèm chữ:** vẽ xong gõ luôn lời ghi chú
- **Mũi tên ghi kích thước** `<-- 1200 mm -->` cho bản vẽ, sơ đồ
- **Đánh số tự động** 1, 2, 3 để hướng dẫn từng bước
- **Làm mờ** số điện thoại, email, địa chỉ, cả trong ảnh lẫn khi đang quay video
- **Sửa lại được:** dời, nhân bản, xoay, sửa, xoá, hoàn tác hình đã vẽ
- **Lưu ảnh PNG** khi cần giữ lại, hoặc tự động lưu mỗi lần chép (bật trong Cài đặt)
- **Lưu vùng chọn:** lần chụp sau chọn sẵn đúng vùng của lần trước (bật trong Cài đặt)
- **Đổi phím tắt** theo ý bạn; trên Windows dùng được cả `Win+Shift+S` thay Snipping Tool (bật trong Cài đặt)
- **Tiếng Anh và tiếng Việt**, đổi bằng một nút
- **Mang theo được:** chép cả thư mục sang máy khác, cài đặt vẫn giữ nguyên

## Phím tắt khi đang chụp

| Phím | Chức năng |
|---|---|
| `Enter` hoặc `Ctrl+C` | Chép ảnh và đóng |
| `Ctrl+S` | Lưu file PNG |
| `R` | Quay video vùng đang chọn |
| `D` | Chụp cuộn vùng đang chọn |
| `P` | Ghim vùng đang chọn lên màn hình |
| `Ctrl+Z` / `Ctrl+Y` | Hoàn tác / làm lại |
| `Ctrl+A` | Chọn cả màn hình |
| `1` đến `9`, `0` | Đổi công cụ |
| Mũi tên, `Home`, `End` khi gõ chữ | Dời con trỏ; giữ `Shift` để bôi đen |
| Giữ `Ctrl` khi chọn vùng | Hiện kính lúp, chuột đi chậm lại (trừ Linux phiên Wayland); thêm phím mũi tên để nhích từng điểm. Trên Windows có thêm đường kẻ hết màn hình và tự hút vào mép |
| Giữ `Ctrl` rồi kéo một hình | Nhân bản hình đó |
| Giữ `Shift` khi vẽ | Hình vuông, hình tròn, đường thẳng ngay ngắn |
| Lăn chuột | Đổi độ dày nét, cỡ chữ |
| `Esc` | Thoát |

Trên macOS, dùng `Cmd` thay cho `Ctrl` trong bảng này, trừ kính lúp: vẫn giữ `Ctrl`, còn phím mũi tên thì bấm không cần `Ctrl`. Phím bắt đầu chụp vẫn là `Ctrl+Shift+Z`.

Hướng dẫn đầy đủ nằm trong file `HUONG-DAN.txt` của mỗi bản tải về.

## Hỏi đáp

<details>
<summary><b>Windows hiện cảnh báo SmartScreen?</b></summary>
<br>

Ứng dụng chưa có chữ ký số nên Windows có thể cảnh báo ở lần mở đầu. Chỉ nên chạy file tải từ trang này.
</details>

<details>
<summary><b>Dùng Win+Shift+S để mở UniCap trên Windows?</b></summary>
<br>

Trong Cài đặt, đánh dấu ô **Win+Shift+S mở UniCap**, rồi đăng xuất và đăng nhập lại Windows một lần. Khi bật, `Win+S` (tìm kiếm) tạm nghỉ; bấm phím `Win` rồi gõ chữ vẫn tìm được. Bỏ đánh dấu rồi đăng nhập lại là trở về như cũ.
</details>

<details>
<summary><b>Ubuntu hoặc Linux Mint hỏi quyền chụp màn hình?</b></summary>
<br>

Bấm **Allow** ở lần chụp đầu tiên. Riêng Ubuntu 22.04 hỏi **Share** ở mỗi lần chụp. Muốn bỏ, hãy đăng xuất, chọn phiên **Ubuntu on Xorg** rồi đăng nhập lại.

Lần quay video đầu tiên trên phiên Wayland, hệ thống hỏi thêm một lần: chọn màn hình có vùng cần quay rồi bấm **Share**.
</details>

<details>
<summary><b>Trên Linux, nhấp vào cửa sổ mà không chọn được?</b></summary>
<br>

Phiên Wayland không cho ứng dụng biết vị trí các cửa sổ, nên bạn kéo chuột để chọn vùng. Tính năng này dùng được ở phiên Xorg: khi đăng nhập, trên Linux Mint chọn phiên không có chữ "Wayland", trên Ubuntu 22.04 và 24.04 chọn **Ubuntu on Xorg**. Ubuntu 26.04 chỉ có Wayland.
</details>

<details>
<summary><b>Ảnh và video lưu ở đâu?</b></summary>
<br>

Trong thư mục `Screenshots` cạnh ứng dụng; trên macOS là `Pictures/UniCap`. Bạn đổi được trong Cài đặt.
</details>

<details>
<summary><b>Xem số phiên bản ở đâu?</b></summary>
<br>

Trên thanh tiêu đề của cửa sổ Cài đặt.
</details>

<details>
<summary><b>Gỡ ứng dụng thế nào?</b></summary>
<br>

- **Windows:** tắt "Khởi động cùng Windows" và ô `Win+Shift+S` nếu đã bật, thoát ứng dụng rồi xoá thư mục.
- **macOS:** tắt "Khởi động cùng máy" nếu đã bật, thoát UniCap từ thanh menu rồi xoá ứng dụng.
- **Linux:** chạy `./UniCap --uninstall` rồi xoá thư mục.
</details>

## Có gì mới

**1.5.2** (01/01/2027)

- **Dùng `Win+Shift+S` để mở UniCap** thay Snipping Tool (Windows, cập nhật 02/01/2027, bật trong Cài đặt)
- **Nhân bản hình:** giữ `Ctrl` rồi kéo một hình đã vẽ
- **Dời và sửa hình ngay khi đang quay video**
- **Canh vùng chọn chính xác hơn:** giữ `Ctrl` thì chuột đi chậm lại, phím mũi tên nhích từng điểm. Trên Windows (cập nhật 02/01/2027) còn có hai đường kẻ hết màn hình để so thẳng hàng, và tự hút vào mép khung, ô bảng, nút, ảnh
- Dễ nhận ra lúc bắt đầu chụp hơn khi có ứng dụng đang mở toàn màn hình
- Nhẹ hơn, quay video đỡ tốn bộ nhớ hơn trên một số máy

**1.5.1** (01/01/2027)

- Tạm dừng rồi quay tiếp trong cùng một video

**1.5.0** (31/12/2026)

- Con trỏ to hình bàn tay chỉ 👆 khi quay video
- Chữ ghi chú dễ đọc hơn

**1.4.9** (31/12/2026)

- Khung kèm chữ
- Con trỏ to sáu màu khi quay video

**1.4.8** (30/12/2026)

- Ghim ảnh lên màn hình để đối chiếu thông tin
- Mũi tên kèm chữ
- Hiệu ứng chuột khi quay video

**1.4.5 đến 1.4.7** (29 và 30/12/2026)

- Chụp cuộn cả trang dài
- Quay video có tiếng
- Xoay hình, mũi tên ghi kích thước, hình đặc màu, kính lúp

**1.4.0 đến 1.4.4** (27 đến 29/12/2026)

- Quay video, vẽ và làm mờ ngay khi đang quay
- Tự động lưu ảnh
- Giao diện mới, có tiếng Anh và tiếng Việt

**1.0 đến 1.3** (24 đến 26/12/2026)

- Bản đầu tiên cho Windows, rồi macOS, Ubuntu và Linux Mint (beta)
- Chụp cả một cửa sổ bằng một cú nhấp

## Giấy phép

UniCap là phần mềm miễn phí (freeware), dùng được cho cá nhân và công ty. Bạn được chia sẻ nguyên bản, không được bán, sửa đổi hay đổi tên. Xem [LICENSE](LICENSE) và [thư viện của bên thứ ba](THIRD-PARTY.txt).

## English

UniCap is a free, ultra-light and ultra-fast screenshot and screen recording tool written in **Rust** (the Windows app is a single file of about 0.4 MB) for Windows 10/11, with beta versions for macOS, Ubuntu and Linux Mint. Press `Ctrl+Shift+Z`, select an area or click a window, add arrows, boxes, text or numbers, press `Enter` to copy, then paste it into your chat. Press `P` to pin the area on top of other windows for quick reference, `D` to capture a long page while you scroll, or `R` to record the area as an MP4 video, keeping what you have already drawn (computer sound and microphone are optional, and you can pause and resume with the pause button or `Alt+P`, `Option+P` on macOS), and `Ctrl+Shift+Z` again to stop. On macOS, open **System Settings > Privacy & Security** and click **Open Anyway** the first time, then allow Screen Recording. No installation needed. The interface is in English by default; click **Tiếng Việt** in Settings for Vietnamese. Free for personal and commercial use, see [LICENSE](LICENSE).

---

<div align="center">

Tài trợ bởi [quanlytro.net](https://quanlytro.net) - Quản Lý Phòng Trọ Miễn Phí

</div>
