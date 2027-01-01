<div align="center">

<img src="icon.png" width="96" alt="Biểu tượng UniCap">

# UniCap

**Chụp và quay màn hình, đánh dấu, dán vào chat.**<br>
**Viết bằng Rust: siêu nhẹ, siêu nhanh.** Miễn phí, không cần cài đặt.

![Phiên bản](https://img.shields.io/badge/phi%C3%AAn_b%E1%BA%A3n-1.5.1-1E88E5)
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

UniCap viết hoàn toàn bằng **Rust**, chạy thẳng trên máy, không kèm trình duyệt hay bộ thư viện nặng nào.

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
2. Hình đã vẽ và chỗ đã làm mờ trước khi nhấn `R` được giữ lại trong video. Muốn vẽ thêm khi đang quay, bấm một công cụ trên thanh quay. Nút **Làm mờ** che thông tin riêng ngay trong video. Nhấn `Esc` để trở lại dùng chuột bình thường.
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
- **Sửa lại được:** dời, xoay, sửa, xoá, hoàn tác hình đã vẽ
- **Lưu ảnh PNG** khi cần giữ lại, hoặc tự động lưu mỗi lần chép (bật trong Cài đặt)
- **Lưu vùng chọn:** lần chụp sau chọn sẵn đúng vùng của lần trước (bật trong Cài đặt)
- **Đổi phím tắt** theo ý bạn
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
| Giữ `Shift` khi vẽ | Hình vuông, hình tròn, đường thẳng ngay ngắn |
| Lăn chuột | Đổi độ dày nét, cỡ chữ |
| `Esc` | Thoát |

Trên macOS, dùng `Cmd` thay cho `Ctrl` trong bảng này. Phím bắt đầu chụp vẫn là `Ctrl+Shift+Z`.

Hướng dẫn đầy đủ nằm trong file `HUONG-DAN.txt` của mỗi bản tải về.

## Hỏi đáp

<details>
<summary><b>Windows hiện cảnh báo SmartScreen?</b></summary>
<br>

Ứng dụng chưa có chữ ký số nên Windows có thể cảnh báo ở lần mở đầu. Chỉ nên chạy file tải từ trang này.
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

- **Windows:** tắt "Khởi động cùng Windows" nếu đã bật, thoát ứng dụng rồi xoá thư mục.
- **macOS:** tắt "Khởi động cùng máy" nếu đã bật, thoát UniCap từ thanh menu rồi xoá ứng dụng.
- **Linux:** chạy `./UniCap --uninstall` rồi xoá thư mục.
</details>

## Có gì mới

**1.5.1** (01/01/2027)

- Tạm dừng rồi quay tiếp trong cùng một video: bấm nút hai vạch trên thanh quay hoặc `Alt+P` (macOS: `Option+P`). Phần tạm dừng không có trong video, và bạn có thể vẽ sẵn trong lúc dừng

**1.5.0** (31/12/2026)

- Con trỏ to có thêm hình bàn tay chỉ 👆, chọn bằng nút nằm sau các chấm màu. Trên Linux, con trỏ to chỉ hiện trong video
- Con trỏ to nét hơn, viền rõ trên cả nền sáng lẫn nền tối
- Chữ ghi chú dễ đọc hơn trên nền gần giống màu chữ: viền dày và rõ, tự đổi sáng hoặc tối theo nền

**1.4.9** (31/12/2026)

- Khung kèm chữ: vẽ khung xong gõ luôn lời ghi chú, chữ nằm ngay ngoài khung. Nhấn `5` thêm hai lần, hoặc bấm nút khung có chữ A
- Con trỏ to khi quay video: con trỏ gấp đôi, dễ thấy trên mọi nền. Chọn được sáu màu: vàng, đen, hồng, xanh lá, xanh dương, trắng. Quay xong thì trở lại như cũ. Trên Linux, con trỏ to chỉ thấy trong video
- Ổn định hơn: sửa vài trường hợp ứng dụng tự đóng, như bấm `Esc` lúc đang gõ chữ cho mũi tên
- macOS và Linux: kính lúp chỉ hiện khi giữ `Ctrl` cho đỡ rối; khi quay video, hình con chuột nhỏ luôn đi theo con trỏ và sáng đúng nút đang nhấp (trái đỏ, phải xanh, giữa vàng); chọn Làm mờ thì hàng màu sắc tự ẩn

**1.4.8** (30/12/2026)

- Ghim ảnh lên màn hình: chọn vùng rồi nhấn `P` hoặc nút ghim, ảnh nằm nổi trên các cửa sổ khác để đối chiếu thông tin. Kéo để dời, lăn chuột để phóng to thu nhỏ, giữ `Ctrl` và lăn để làm trong
- Mũi tên kèm chữ: vẽ mũi tên xong gõ chữ được ngay
- Hiệu ứng chuột khi quay video: làm nổi con trỏ, làm nổi cú nhấp, hiện nút vừa nhấp là chuột trái hay chuột phải, thêm tiếng nhấp chuột, giữ `Ctrl` để hiện kính lúp ngay tại con trỏ. Các nút hiện sẵn khi bắt đầu quay
- Kính lúp gọn và đỡ rối hơn: trên Windows chỉ hiện khi giữ `Ctrl`
- Bấm phím tắt khi màn hình chụp đang mở mà chưa vẽ gì: chụp lại ngay
- Chữ và số trên nút của thanh công cụ nét hơn
- Gõ được tiếng Việt bằng bộ gõ Telex có sẵn của Windows
- Bản Windows: khi quay video, hình con chuột nhỏ luôn đi theo con trỏ và sáng đúng nút đang nhấp (trái đỏ, phải xanh, giữa vàng), thấy rõ cả nhấp đúp
- Bản Windows: chọn Làm mờ thì hàng màu sắc tự ẩn cho gọn

**1.4.7** (30/12/2026)

- Kính lúp khi chọn vùng: phóng to chỗ con trỏ để canh đúng từng điểm ảnh, tự nằm ngoài vùng đang chọn
- Thanh công cụ gọn hơn khoảng 12%, đỡ chiếm chỗ trên màn hình 2K
- Chọn viền hay đặc màu cho khung, elip: bấm là đổi ngay

**1.4.6** (30/12/2026)

- Quay video có tiếng: thu tiếng máy tính, micro, hoặc cả hai. Bật tắt bằng hai nút trên thanh quay, mặc định tắt
- Lưu vùng chọn: bật trong Cài đặt, lần chụp sau chọn sẵn đúng vùng của lần trước
- Hỏi chỗ lưu khi bấm Lưu: bật trong Cài đặt nếu bạn muốn tự đặt tên và chọn nơi lưu từng ảnh
- Khung và elip đặc màu: nhấn `5` hoặc `6` thêm lần nữa
- Linux Mint Xfce: màn hình chụp nay phủ kín cả thanh tác vụ

**1.4.5** (29/12/2026)

- Chụp cuộn: ghép cả trang web, tài liệu hay đoạn chat dài thành một ảnh. Chọn vùng, nhấn `D` rồi tự cuộn trang
- Xoay chữ, khung, mũi tên và các hình đã vẽ
- Mũi tên ghi kích thước `<-- 1200 mm -->` để ghi chú bản vẽ
- Đổi công cụ bằng phím `Ctrl` kèm số khi đang quay video, trỏ chuột vào nút thì hiện chú thích
- Windows: quay video nhẹ máy hơn, hình đều hơn; máy chuyển sang chế độ ngủ thì video đang quay được lưu lại

**1.4.4** (29/12/2026)

- Tự động lưu ảnh: bật trong Cài đặt, mỗi lần chép thì ảnh được lưu thêm một file PNG vào thư mục ảnh (mặc định tắt)
- Vẽ hoặc làm mờ trước rồi mới nhấn `R`: các chi tiết đó được giữ lại trong video ngay từ hình đầu tiên, và vẫn hoàn tác được

**1.4.3** (29/12/2026)

- Làm mờ ngay khi đang quay video: bấm nút Làm mờ rồi kéo một khung lên chỗ cần che, phần bên trong không vào video
- Thanh công cụ gọn hơn, còn một hàng: bảng màu và độ dày chỉ hiện khi bạn bấm một công cụ
- Mũi tên có dáng mới, thon và rõ hướng hơn
- Trên Linux Mint Xfce đã tắt hiệu ứng cửa sổ, vẽ khi đang quay nay dùng được

**1.4.2** (28/12/2026)

- Thanh công cụ có giao diện mới: hai hàng nút đều nhau, biểu tượng cùng một kiểu nét, ba nút Quay, Lưu, Sao chép nằm chung một chỗ
- Bật máy không còn tự hiện cửa sổ Cài đặt: nếu phím tắt bị ứng dụng khác dùng, UniCap chỉ báo bằng một ô nhỏ ở góc màn hình
- Bấm **Thoát** thì lần sau UniCap không tự chạy cùng máy, tới khi bạn tự mở lại
- Trên Windows và macOS, mở bản mới thì bản cũ đang chạy tự đóng, và chỉ bản mới khởi động cùng máy
- Trên macOS, UniCap báo ngay khi phím bạn chọn đang được hệ thống dùng (vd. Cmd+Shift+4)

**1.4.1** (28/12/2026)

- Cửa sổ Cài đặt có giao diện mới, có biểu tượng và dễ nhìn hơn
- Nhẹ hơn: bản Windows còn khoảng 0,3 MB (trước 0,5 MB), bản Linux và macOS cũng gọn hơn khoảng một phần năm
- Mở lần đầu bằng tiếng Anh, bấm nút **Tiếng Việt** để đổi; ai đang dùng tiếng Việt thì vẫn giữ nguyên

**1.4.0** (27/12/2026)

- Quay video vùng chọn: nhấn `R` để quay, nhấn phím tắt lần nữa để dừng, có trên Windows, macOS, Ubuntu và Linux Mint
- Vẽ mũi tên, khung, chữ, số ngay trên vùng đang quay
- Trên Windows và macOS, lưu xong có ô báo vị trí file, nhấp vào để mở thư mục

**1.3.1** (26/12/2026)

- Sửa chữ ở giữa câu: nhấp vào chỗ cần sửa, kéo để bôi đen, nhấp đúp để bôi cả từ, dùng được phím mũi tên, Home, End và Delete
- Chữ trên nền tối sạch và nét hơn: viền quanh chữ chỉ hiện khi màu chữ gần giống màu nền
- File Windows nhẹ hơn, còn khoảng 0,4 MB

**1.3.0** (26/12/2026)

- Chụp cả một cửa sổ: rê chuột cho cửa sổ sáng lên rồi nhấp một cái (trên Linux cần phiên Xorg)
- Chữ ghi chú sắc nét hơn, viền quanh chữ mỏng hơn
- Khung, đường thẳng và mũi tên ngang dọc có mép rõ, không còn viền mờ
- Vẽ mượt hơn trên màn hình lớn, tốn ít bộ nhớ hơn khi chụp
- Bản Windows hiện màn hình chụp nhanh hơn ở lần chụp đầu tiên

**1.1.0** (25/12/2026)

- Thêm bản cho macOS, Ubuntu và Linux Mint (beta)
- Hiện số phiên bản trên cửa sổ Cài đặt và trong thuộc tính file

**1.0**

- Bản đầu tiên cho Windows

## Giấy phép

UniCap là phần mềm miễn phí (freeware), dùng được cho cá nhân và công ty. Bạn được chia sẻ nguyên bản, không được bán, sửa đổi hay đổi tên. Xem [LICENSE](LICENSE) và [thư viện của bên thứ ba](THIRD-PARTY.txt).

## English

UniCap is a free, ultra-light and ultra-fast screenshot and screen recording tool written in **Rust** (the Windows app is a single file of about 0.4 MB) for Windows 10/11, with beta versions for macOS, Ubuntu and Linux Mint. Press `Ctrl+Shift+Z`, select an area or click a window, add arrows, boxes, text or numbers, press `Enter` to copy, then paste it into your chat. Press `P` to pin the area on top of other windows for quick reference, `D` to capture a long page while you scroll, or `R` to record the area as an MP4 video, keeping what you have already drawn (computer sound and microphone are optional, and you can pause and resume with the pause button or `Alt+P`, `Option+P` on macOS), and `Ctrl+Shift+Z` again to stop. On macOS, open **System Settings > Privacy & Security** and click **Open Anyway** the first time, then allow Screen Recording. No installation needed. The interface is in English by default; click **Tiếng Việt** in Settings for Vietnamese. Free for personal and commercial use, see [LICENSE](LICENSE).

---

<div align="center">

Tài trợ bởi [quanlytro.net](https://quanlytro.net) - Quản Lý Phòng Trọ Miễn Phí

</div>
