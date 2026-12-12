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
- POP RAX: `0xbeefbeef`
- POP RDI: `0x13371337`
- POP RDX: `0xtufftuff`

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

|   return vaddr    | RBP+8
|-------------------|
|   saved RBP       | <-- RBP nằm ở đây luôn được lưu làm mốc
|-------------------|
|    canary         | RBP-8	  <-- Cái này ko phải hàm nào cũng có.
|                   |             Nhưng nó sẽ padding lên nếu không có
|-------------------|
|   Local val       |
|   buffer          |
|-------------------|
|      RSP          | <-- đây là đỉnh stack, thực tế nó phải qua thêm
                          các biến môi trường và điều khác nữa trong linux
                          nó không cố định suốt ở một chỗ đâu
	Địa chỉ thấp
```

nghĩa là đỉnh của nó luôn là địa chỉ thấp nhất. Trước tiên, ta cần phải hiểu rõ dạng lỗi buffer overflow ở bài này sẽ ghi đè vào return vaddr là `RBP + 8`, khi đó nó sẽ làm tràn và ghi đè thêm `saved RBP`, `canary` (nếu có), `Local val` v.v.. Như thế khi một ROP như thế này :

```
________________________________________________________________________________________
| padding 'A' tới RIP và ghi đè ret | 0xbeefbeef | 0 | 0x13371337 | 1 | 0xtufftuff | 2 |
----------------------------------------------------------------------------------------
```

được thực thi, thì stack sẽ trông như sau:

```
	Địa chỉ cao

|   AAAAAAAAAAAA    | RBP+8 ( ret đã bị ghi đè)
|-------------------|
|   AAAAAAAAAAAA    | <-- RBP đã bị ghi đè
|-------------------|
|   AAAAAAAAAAAA    | RBP-8		<-- Cái này cũng ko ngoại lệ
|                   |	
|-------------------|                ________
|         0         | <-- ghi đè gadget 1    |
|-------------------|                        |
|    0xbeefbeef     | <-- tham số            |
|-------------------|                        |
|        1          | <-- ghi đè gadget 2    \
|-------------------|                         } Lưu ý : đây là vùng local val
|                   |                         } nên địa chỉ sẽ đi từ thấp -> cao
|    0x13371337     |                        /
|-------------------|                        |
|        2          | <-- ghi đè gadget 3    |
|-------------------|                ________|
|                   |
|    0xtufftuff     | RSP     <-- Khi ret, RIP = [RSP] và RSP + 8.
|-------------------|             Nó thực thi địa chỉ 0xtufftuff.
                                  tương đương với lệnh pop rdx, lệnh
                                  sẽ lấy giá trị 2 vào thanh ghi rdx
                                  vì sau khi thực thi pop rdx thì RSP + 8
                                  xuống tầng ngăn xếp có địa chỉ trỏ
                                  tới giá trị 2. Tương tự với tầng trên

	Địa chỉ thấp
```

Stack sẽ chuyển biến và các `return vaddr`, `saved RBP`, `canary` (nếu có) sẽ bị ghi đè bởi ký tự padding `'A'`. Khi đến các tầng bên dưới thì payload đầu vào sẽ khai triển/cung cấp các địa chỉ và tham số vào trong các tầng ngăn xếp.

- **Cách CPU patch và thực thi các payload được ghi vào ngăn xếp?:** ta để ý