# ROPchain : Solve bài mức căn bản của anh Trí pwner

> Ngày bắt đầu viết : 11/12/2026 - Ngày hoàn thành :

**mục lục**

- [1.Tổng quan về ROPchain](#1-tổng-quan-về-ropchain)
  - [1.1 ROPchain là gì?](#11-ropchain-là-gì)
  - [1.2 ROPchain hoạt động ra sao?](#12-ropchain-hoạt-động-ra-sao)
  - [1.3 Stack như thế nào khi ROP được thực thi?](#13-stack-như-thế-nào-khi-rop-được-thực-thi)
- [2.Debug và dịch ngược binary](#2debug-và-dịch-ngược-binary)
  - [2.1 Lỗ hổng hiện có](#21-lỗ-hổng-hiện-có)
  - [2.2 Xác định buffer vaddr](#22-xác-định-buffer-vaddr)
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
- 5.Tổng kết
- 6.Tài liệu tham khảo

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
Địa chỉ cao (tiến về 0x7ffff...)

Địa chỉ cao (Stack frame của hàm cha / vùng ghi tràn lên)

|    (hàm đích)     | RBP+56  <-- 
|-------------------|
|         0         | RBP+48  <-- Tham số cho gadget 3 (pop rdi lấy số 0)
|-------------------|
|    0xbeefbeef     | RBP+40  <-- Gadget 3 (vd: pop rdi; ret)
|-------------------|
|         1         | RBP+32  <-- Tham số cho gadget 2 (pop rsi lấy số 1)
|-------------------|
|    0x13371337     | RBP+24  <-- Gadget 2 (vd: pop rsi; ret)
|-------------------|
|         2         | RBP+16  <-- Tham số cho gadget 1 (pop rdx lấy số 2)
|-------------------|
|    0xtufftuff     | RBP+8   <-- [return vaddr cũ] Gadget 1 (vd: pop rdx; ret)
|===================|             (Ngay sau lệnh leave, RSP trỏ ĐÚNG VÀO ĐÂY!)
|                   |
|   AAAAAAAAAAAA    | RBP     <-- [saved RBP cũ] Bị ghi đè
|-------------------|
| canary / AAAAAAAA | RBP-8   <-- Ghi đè vào, không phải chương trình nào cũng
|                   |             có canary. Với canary thật thì có thể sẽ lỗi
|-------------------|             từ ngay khi nó bị ghi đè
|                   |
|   AAAAAAAAAAAA    |         \
|   AAAAAAAAAAAA    |          } Vùng Local val 
|   AAAAAAAAAAAA    |         /
|-------------------|
|     RSP (cũ)      | <-- Đỉnh stack của hàm đang chạy (trước lệnh leave; ret)

    Địa chỉ thấp (tiến về 0x0000...)
```

các giá trị trong khung ngăn xếp `return vaddr`, `saved RBP`, `canary` (nếu có) sẽ bị ghi đè bởi ký tự padding `'A'`. Khi đến các tầng bên dưới thì payload sẽ khai triển/cung cấp các địa chỉ và tham số vào trong các tầng ngăn xếp. Về việc tràn sang địa chỉ cao hơn cũng khá dễ hiểu, ta cho một bộ đệm (buffer) chẳng hạn như `buf[16]`, địa chỉ đầu của nó là `0xffff12340` (minh họa). Theo lý thuyết, khi ta ghi các ký tự vào bộ đệm, địa chỉ sẽ tăng dần lên để chứa từng dữ liệu đó vào mỗi ô nhớ trong ngăn xếp, ví dụ ghi ký tự `'A'` vào nó:

<div align="center">

| bộ đệm | `buf[0]` | `buf[1]` | `buf[2]` | `buf[3]` |
|-|-|-|-|-|
| Ascii `'A'` | `0x41` | `0x41` | `0x41` | `0x41` |
| địa chỉ | `0xffff12340` | `0xffff12341` | `0xffff12342` | `0xffff12343` |

</div>

> [!NOTE]
> Với C thông thường, kiểu dữ liệu `char` sau khi biên dịch đều chuyển thành `int`. Vì vậy, các ký tự `'A'` đều sẽ đổi thành mã ASCII tương đương

ta thấy, khi cung cấp vào bộ đệm thì địa chỉ sẽ tăng dần để chứa riêng các ký tự đầu vào. Như thế, khi vượt quá sức chứa của vùng nhớ ấy thì địa chỉ vẫn lớn dần lên các tầng ngăn xếp khác ở phía dưới, từ đó có thể ghi các địa chỉ đè lên các lớp vốn có như `return vaddr`, `saved RBP`, `canary` (nếu có) giống trên hình.

> Để biết được địa chỉ thật của bộ đệm, nó thường xảy ra khi lệnh `sub rsp, 16` hay giá trị cao hơn thực thi trong chương trình. Ta chỉ cần cho lệnh đó chạy xong và xem đỉnh stack (giá trị RSP) là thấy địa chỉ thật của buffer

- **Cách CPU fetch và thực thi các payload được ghi vào ngăn xếp?:** ta để ý, ở trong hình ngăn xếp trên, các tải trọng được cung cấp vào theo trình tự có chủ đích của attacker. Vậy phần này sẽ giải thích, CPU sẽ thực thi điều đó như thế nào, đầu tiên cần phải hiểu rõ nó không thực thi toàn lệnh mà là các đoạn nhị phân theo quy tắc của ISA (instruction encode), dịch ra theo cấu trúc và sang hợp ngữ sẽ ra từng đoạn mã nhỏ, mỗi đoạn ấy thường điều khiển một tác vụ chi tiết trong máy tính

  Như thế, với ROPchain, nó là một mắt xích dây chuyền. Căn cứ vào hình minh họa, nếu địa chỉ `0xtufftuff` tại `return vaddr` được thực thi sau khi lệnh `ret` đã chạy, thì tương đương `RIP = 0xtufftuff (pop rdx)` sẽ được thực hiện và cộng 8 vào RSP. Ở đây, có một mắt xích là sau khi cộng theo quy tắc vào thanh ghi RSP, thì nó sẽ lia tới vùng ngăn xếp có địa chỉ cao hơn (nơi chứa địa chỉ trỏ tới giá trị `2`), mà lệnh `pop` trong hợp ngữ (ở trường hợp này) lại lấy địa chỉ trong stack hiện tại (sau khi cộng 8) nghĩa là giá trị tại thanh ghi đỉnh của ngăn xếp vào cho rdx. Chính vì thế `rdx = 2`, tuy nhiên về thực tế nó sẽ tiếp tục thực hiện nếu gadget tuân theo kiểu `pop rdx; ret`, nếu không chương trình sẽ lỗi (thường là SIGSEGV). Một phần tùy thuộc vào gadget được cung cấp và hiện có trong chương trình mục tiêu.

---

## 2.Debug và dịch ngược binary
### 2.1 Lỗ hổng hiện có

Phần này chúng ta sẽ hiểu chương trình có gì và sẽ hoạt động thế nào, các cơ chế bảo mật hiện có. Đầu tiên chúng ta nói đến ghidra và soi tổng quan xem, cấu trúc lẫn các hàm bên trong đó có gì:

<table>
<tr>
<td width="35%" length="50%">

<p align="center">
	<kbd>
	<img src="image/image0.png" alt="ghidra debug"/>
	</kbd>
</p>

</td>
<td>

ở đây là chương trình chính của chúng ta, phần `init()` có trong đoạn mã khuyến nghị bỏ qua, vì phần đấy cấp phát bộ nhớ (không quá quan trọng). Cấu trúc của bài này khá đơn giản, in ra một chuỗi `Say something:` và yêu cầu nhập đầu vào cho hàm `gets()` truyền sang bộ đệm. Thoáng qua, ta đã thấy một lỗi buffer overflow do không kiểm tra trước kích thước và giới hạn của hàm `gets()`.

</td>
</tr>
</table>

Kế tiếp, chúng ta tiến hành kiểm tra các cơ chế bảo vệ với `checksec`. 

<p align="center">
	<kbd>
	<img src="image/image1.png" alt="checksec"/>
	</kbd>
</p>

như thế, kết quả cho thấy chương trình không pie, điều này khiến nhị phân và cấu trúc vốn có từ khi biên dịch của nó không thể bị can thiệp bởi cơ chế như ASLR, các địa chỉ của nó luôn cố định cho mỗi lần chạy. Kế tiếp, là cờ NX (không cho thực thi trên ngăn xếp) và cuối cùng đáng thấy và để ý nhất đó là canary, nhìn vào cứ ngỡ là không thi hành khai thác được lỗi tràn bộ đệm, nhưng hãy nhìn lại hình ảnh debug của ghidra ta thấy hoàn toàn không có câu điều kiện nào liên quan tới cơ chế này, nên nó không hoạt động.

### 2.2 Xác định buffer vaddr

Chúng ta cần địa chỉ của bộ đệm để tính offset cho padding, có thể dùng công cụ như `pwn cyclic -l` để xác định. Tuy nhiên, do nó có thể giải thích vì sao `pwn cyclic` lại xác định được khoảng cách ấy, nên địa chỉ này và cũng làm bằng chứng khá tốt để khẳng định đó là offset cần để padding đến return vaddr.

Theo lý thuyết kỹ thuật, để xác định đựa địa chỉ của bộ đệm (chúng thường ở trên ngăn xếp) ta cần tìm lệnh `sub rsp, 0x..` nghĩa là nó trừ đi để cấp phát một vùng nhớ trên stack theo hướng địa chỉ thấp dần xuống, chạy qua địa chỉ đó và trích xuất giá trị rsp, kết quả của nó chính là địa chỉ vùng đệm mà ta cần tìm. Muốn tìm vùng đệm ở hàm nào thì vào chính nó để làm việc, ta không thể tìm một lệnh cấp phát và xem nó như thể dành cho cả chương trình