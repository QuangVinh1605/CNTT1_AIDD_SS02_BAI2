# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `976bc5f` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa hàm `filterByStatus` trong `src/filters.js`, giữ nguyên `todayLocal`/`overdue`; 4 test cũ + 3 test phần A qua; thử `node -e` với `' Done '`, `'ACTIVE'`, `null`, `123`, `done: 'false'`, `done: 1` đều trả mảng mới đúng quy tắc. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Cài đặt hàm `filterByStatus(tasks, status)` trong `src/filters.js` (không sửa hàm khác hay tệp khác):
- Một việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, không có trường `done`, `'false'`, `1`) là chưa xong.
- `status` bỏ khoảng trắng hai đầu, không phân biệt hoa thường (`'all'` trả mọi việc, `'active'` trả việc chưa xong, `'done'` trả việc đã xong; giá trị khác, không truyền, `null`, số thì trả mọi việc, không báo lỗi).
- Luôn trả mảng mới, giữ thứ tự ban đầu và không làm thay đổi `tasks` hay phần tử bên trong.
