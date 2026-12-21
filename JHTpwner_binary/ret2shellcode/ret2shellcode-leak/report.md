# Report : nghiên cứu bài ret2shellcode cần leak địa chỉ của ngăn xếp

**mục lục**

- 1.Danh mục hình ảnh
- 2.Lời nói đầu
- 3.Tổng quan
  - 3.1 Ret2shellcode cần leak là gì?
  - 3.2 Vì sao bài này lại cần đến việc leak địa chỉ của ngăn xếp?
- 4.Phân tích và lỗ hổng trong chương trình mục tiêu
- 5.Gia công mã khai thác
- 6.Khai thác, kiểm chứng và kết quả
- 7.Tổng kết
- 8.Tài liệu tham khảo

---

## 1.Danh mục hình ảnh

---

## 2.Lời nói đầu

Bản báo cáo nghiên cứu bài ret2shellcode cần leak

---

## 3.Tổng quan
### 3.1 Ret2shellcode cần leak là gì?

Ret2shellcode cần leak trong trường hợp này là việc dựa vào lỗ hổng làm rò rỉ địa chỉ của ngăn xếp (stack) bên trong chương trình nhị phân kết hợp với lỗi tràn bộ đệm để cung cấp shellcode thực thi trong ngăn xếp ấy.

### 3.2 Vì sao bài này lại cần đến việc leak địa chỉ của ngăn xếp?

Khi thanh ghi