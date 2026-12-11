# ROPchain : Solve bài mức căn bản của anh Trí pwner

> Ngày bắt đầu viết : 11/12/2026
> Ngày hoàn thành :

**mục lục**

- [1.Tổng quan về ROPchain](#1-tổng-quan-về-ropchain)
  - [1.1 ROPchain là gì?](#11-ropchain-là-gì)
  - [1.2 ROPchain hoạt động ra sao?](#12-ropchain-hoạt-động-ra-sao)
  - 1.3 Stack như thế nào khi ROP được thực thi?
- 2.Debug và dịch ngược binary
  - 2.1 Lỗ hổng hiện có
  - 2.2 Xác định buffer vaddr
  - 2.3 Tính offset
  - 2.4 Tìm Gadget phù hợp
- 3.Phân tích và gia công mã khai thác
  - 3.1 Tính và phân tích stack để soạn gadget
  - 3.2 Gia công mã khai thác
    - 3.2.1 Soạn biến chứa địa chỉ Gadget
    - 3.2.2 Gửi địa chỉ qua memset và padding
    - 3.2.3 Đa tiến trình với `fork()` và `execl()`
    - 3.2.4 C2 điều khiển shell với 2D communicate
- 4.Khai thác và kết quả
  - 4.1 Chạy mã khai thai và cấu hình
  - 4.2 Kết quả
- 5.Tài liệu tham khảo

---

## 1.Tổng quan về ROPchain
### 1.1 ROPchain là gì?

Là một chuỗi dùng các hàm, thanh ghi, lệnh hợp ngữ có sẵn trong chương trình (ROP) để nối thành một luồng thực thi (chương trình nhỏ) theo ý định của attacker nếu đã chiếm được quyền điều khiển (thường thao túng RIP với BOF vulnerability)

### 1.2 ROPchain hoạt động ra sao?

Khi chương trình hoạt động và xem như attacker đã thao túng được RIP. Hắn sẽ thực hiện viết 1 mã khai thác, nối các địa chỉ Gadget đã được tìm thấy trong `ROPgadget`. Thường cấu trúc như sau:

```
___________________________________________________________________
| padding tới RIP | vaddr_gadget1 | vaddr_gadget2 | vaddr_gadget3 |
-------------------------------------------------------------------
```

ví dụ với thanh ghi, nếu họ muốn nối lại theo `rax = 0, rdi = 1, rdx = 2`. Biết nó có địa chỉ như sau:
- RAX: `0xbeefbeef`
- RDI: `0x13371337`
- RDX: `0xtufftuff`

khi đó họ sẽ triển khai:

```
______________________________________________________________________
| padding tới RIP | 0xbeefbeef | 0 | 0x13371337 | 1 | 0xtufftuff | 2 |
----------------------------------------------------------------------
```

với giá trị `0`, trong C ta thường gán nó vào một biến và dùng `memset()` lấy địa chỉ cung cấp theo offset 8byte ở ngành kiến trúc 64bit.

### 1.3 Stack như thế nào khi ROP được thực thi?

Stack luôn đi từ địa chỉ thấp xuống là chiều của nó. RSP luôn trỏ đến đỉnh của stack và RBP thường được lưu làm mốc của nó, cho sơ đồ :

```
	Địa chỉ cao

|	return vaddr	| RBP+8
|-------------------|
| 	saved RBP	    | <-- RBP nằm ở đây luôn được lưu làm mốc
|-------------------|
| 	 canary     	| RBP-8		<-- Cái này ko phải hàm nào cũng có.
|					|	  		Nhưng nó sẽ padding lên nếu không có
|-------------------|
|	Local val		|
|	buffer	        |
|-------------------|
|		RSP			| <-- đây là đỉnh stack, thực tế nó phải qua thêm
						  các biến môi trường và điều khác nữa trong linux
						  nó không cố định suốt ở một chỗ đâu
	Địa chỉ thấp
```

nghĩa là đỉnh của nó luôn là địa chỉ thấp nhất. Vậy khi ROP được thực thi, 