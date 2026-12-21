# Report : nghiên cứu bài ret2shellcode cần leak địa chỉ của ngăn xếp

**mục lục**

- 1.Danh mục hình ảnh
- 2.Lời nói đầu
- 3.Tổng quan
  - 3.1 Ret2shellcode cần leak là gì?
  - 3.2 Vì sao bài này lại cần đến việc leak địa chỉ của ngăn xếp?
  - 3.3 Cấu trúc của Ret2shellcode trong trường hợp này
  - 3.4 Stack như thế nào khi cấu trúc ấy được thực thi?
- 4.Phân tích và lỗ hổng trong chương trình mục tiêu
- 5.Gia công mã khai thác
- 6.Khai thác, kiểm chứng và kết quả
- 7.Tổng kết
- 8.Tài liệu tham khảo

---

## 1.Danh mục hình ảnh

---

## 2.Lời nói đầu

Bản báo cáo này giải thích các cơ chế và cách thức khai thác bài nhị phân, chúng tôi đã thực hiện điều này trong môi trường:

| Môi trường | Phiên bản |
|:-|:-|
| Architecture | `x86-64` |
| Operating System | Arch Linux |
| Kernel | `Linux version 7.3.6-arch1-1 (linux@archlinux) (gcc (GCC) 16.2.1 20260810, GNU ld (GNU Binutils) 2.47) #1 SMP PREEMPT_DYNAMIC Tue, 24 Nov 2026 04:08:01 +0000` |
| Debugger | `GNU gdb (GDB) 18.1` và `Pwndbg: 2026.02.18 build: 80b8096ee (Linux), Python: 3.14.10 (main, Nov 4 2026, 18:21:50) [GCC 16.2.1 20260810]` |
| Disassembler | `Ghidra version 12.2, java version 27.0.1.1` |
| Binary Format | ELF64 |
| Compiler | Không xác định |
| Security Analysis | `checksec version 3.2.0 (Built on 2026-06-21T19:27:36Z from Git SHA c8afc72)` |
| Target Binary | `bof6` |
| Sha256sum | `18b9df99c62d06b4ada38ca9b0ca67cff1b7b6a42a19e7539868fdc95d050720` |

> Các công cụ và kernel được sử dụng là phiên bản tại thời điểm thực hiện (tháng 12/2026).

các thông tin không xác định, chúng tôi đã tải bài nhị phân trên mạng và không rõ mã nguồn và trình biên dịch tại đó như thế nào. Các thông tin đã được liệt kê chính là môi trường đã giải bài nhị phân ấy.

---

## 3.Tổng quan
### 3.1 Ret2shellcode cần leak là gì?

Ret2shellcode cần leak trong trường hợp này là việc dựa vào lỗ hổng làm rò rỉ địa chỉ của ngăn xếp (stack) bên trong chương trình nhị phân kết hợp với lỗi tràn bộ đệm để cung cấp shellcode thực thi trong ngăn xếp ấy.

### 3.2 Vì sao bài này lại cần đến việc leak địa chỉ của ngăn xếp?

Vì cơ chế làm rối địa chỉ. Cụ thể, do các con trỏ/thanh ghi CPU trỏ tới vùng nhớ (stack, heap, thư viện, binary) nên chúng sẽ bị làm rối địa chỉ bởi cơ chế ASLR trên linux.

### 3.3 Cấu trúc của Ret2shellcode trong trường hợp này

---

## 4.Phân tích và lỗ hổng trong chương trình mục tiêu