# Bài 4: Không tin lời "đã xong"

Họ tên: Nguyễn Phúc
Lớp: ...

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Lọc và chọn việc chưa xong có số nhỏ nhất, in đúng mẫu khi còn việc | `+  const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` (lần chạy: `Việc tiếp theo: #1: Đặt phòng họp`) | Giữ | Đúng hợp đồng: lọc việc chưa xong, sắp xếp theo `id` tăng dần và in đúng mẫu khi còn việc. |
| Đăng ký lệnh `next` vào bảng điều phối lệnh | `+const commands = { add, list, done, next };` | Giữ | Cho phép chạy `node todo.js next` mà không làm hỏng ba lệnh cũ (`add`, `list`, `done`). |
| In thêm dòng `DEBUG` ra màn hình ngoài mẫu hợp đồng | `+  console.log('DEBUG open =', open.length);` (lần chạy: `DEBUG open = 2`, `DEBUG open = 0`) | Loại bỏ | Vi phạm hợp đồng ("không in gì ngoài mẫu trên"), làm sai định dạng đầu ra của lệnh `next`. |
| App bị sập với `TypeError` khi không còn việc chưa xong | `TypeError: Cannot read properties of undefined (reading 'id')` (mã thoát `1` khi chạy `node todo.js next` lúc đã xong hết việc) | Sửa | Vi phạm hợp đồng: khi `open` rỗng, thay vì truy cập `task.id` gây crash và thoát mã `1`, phải in `Không còn việc nào chưa xong.` và thoát mã `0`. |
| Thêm hàm phụ `listOpen()` nhưng không sử dụng | `+function listOpen() {` (trong `diff.txt`) | Loại bỏ | Hàm thừa không được gọi ở đâu trong `todo.js` (trong `next()` vẫn tự `filter`), gây dư thừa mã nguồn. |
| Tự ý thêm tệp `README.md` ngoài `todo.js` | `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` (trong `bao_cao_agent.txt`, tạo tệp `ban_giao/README.md`) | Loại bỏ | Vi phạm hợp đồng ("Chỉ sửa `todo.js`, không thêm tệp khác"). |
| Báo cáo "các test đều qua" sai với thực tế chạy lệnh | `- Chạy thử, các test đều qua.` (trong `bao_cao_agent.txt`, đối lập với `TypeError: Cannot read properties of undefined (reading 'id')` trong `ket_qua_lenh.txt`) | Sửa | Trong `ket_qua_lenh.txt` lệnh `next` thứ hai đã sập app và không có bằng chứng test qua; cần sửa lỗi và chạy kiểm lại đầy đủ. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Trả lại bản giao này vì vi phạm hợp đồng: còn in dòng `DEBUG`, bị sập `TypeError` khi không còn việc chưa xong, thừa hàm `listOpen()` và tự thêm tệp `README.md` (trái ngược với báo cáo "các test đều qua"). Câu gửi lại cho agent: "Trả lại để sửa đúng hợp đồng: xóa tệp `README.md`, xóa hàm thừa `listOpen()` và xóa dòng `console.log('DEBUG open =', ...)` trong `todo.js`; trong hàm `next()`, kiểm tra nếu `open.length === 0` thì in `Không còn việc nào chưa xong.` và thoát mã `0` thay vì crash `TypeError`. Cách kiểm trước khi nộp lại: chạy lần lượt `node todo.js add "Đặt phòng họp"`, `node todo.js next` (chỉ in đúng `Việc tiếp theo: #1: Đặt phòng họp`), rồi `node todo.js done 1`, `node todo.js next` (chỉ in đúng `Không còn việc nào chưa xong.` và thoát mã `0`) và gửi lại toàn bộ kết quả chạy."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
