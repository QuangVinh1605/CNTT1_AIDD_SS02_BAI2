# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `976bc5f` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa hàm `filterByStatus` trong `src/filters.js`, giữ nguyên `todayLocal`/`overdue`; 4 test cũ + 3 test phần A qua; thử `node -e` với `' Done '`, `'ACTIVE'`, `null`, `123`, `done: 'false'`, `done: 1` đều trả mảng mới đúng quy tắc. |
| 2 | B | `2cd8e5d` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ thêm `toLocalDateString` và thân `countOverdueByAssignee` trong `src/report.js`; 9 test (cũ + A + B) qua; thử `node -e` trên 4 múi giờ (`UTC`, `Asia/Ho_Chi_Minh`, `America/New_York`, `Asia/Tokyo`) với `00:30`, `'2026-12-07T20:00:00Z'`, `due`/`assignee` rỗng hoặc thừa dấu cách, `done: 'false'`/`1` và `now` lỗi đều đúng. |
| 3 | C | `a1506c4` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân `renameTask` trong `src/tasks.js`, giữ nguyên `tasks` và `markDone`; 12 test (cũ + A + B + C) qua; thử `node -e` với khoảng trắng hai đầu, chuỗi `null`/số/rỗng, 60 vs 61 ký tự sau trim, mã `'T99'` và kiểm tra danh sách gốc không đổi đều đúng. |
| - | D | `3fa10af` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Diff chỉ cài đặt `renderTabs` trong `src/tabs.js`; toàn bộ 14/14 test qua; thử `node -e` với `'ACTIVE'`, `'  Done  '`, `null`, `123`, `'unknown'`, `done: 'false'`/`1`, mảng rỗng `[]` đều đúng định dạng và không đổi danh sách gốc. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Cài đặt hàm `filterByStatus(tasks, status)` trong `src/filters.js` (không sửa hàm khác hay tệp khác):
- Một việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, không có trường `done`, `'false'`, `1`) là chưa xong.
- `status` bỏ khoảng trắng hai đầu, không phân biệt hoa thường (`'all'` trả mọi việc, `'active'` trả việc chưa xong, `'done'` trả việc đã xong; giá trị khác, không truyền, `null`, số thì trả mọi việc, không báo lỗi).
- Luôn trả mảng mới, giữ thứ tự ban đầu và không làm thay đổi `tasks` hay phần tử bên trong.

### Lượt 2
Cài đặt hàm `countOverdueByAssignee(tasks, now)` trong `src/report.js` (không sửa tệp khác):
- Một việc đã xong khi và chỉ khi `done === true`; các giá trị khác (`false`, thiếu `done`, `'false'`, `1`) là chưa xong.
- Việc quá hạn là việc chưa xong và có `due` dạng `YYYY-MM-DD` trước ngày của `now` theo giờ máy (đúng ngày hôm nay chưa quá hạn; hạn `null`, rỗng hoặc thiếu `due` thì bỏ qua).
- `assignee` bỏ khoảng trắng hai đầu; nếu rỗng, `null` hoặc thiếu thì ghi `'Chưa giao'`. Chỉ giữ người có ít nhất 1 việc quá hạn (không ai thì trả `{}`).
- Hoạt động đúng ở mọi múi giờ theo đúng `now` truyền vào; nếu `now` không phải `Date` hợp lệ thì ném `Error` với thông báo `Thời điểm không hợp lệ`. Không sửa danh sách hay phần tử truyền vào.

### Lượt 3
Cài đặt hàm `renameTask(list, id, newTitle)` trong `src/tasks.js` (không sửa `tasks`, `markDone` hay tệp khác):
- Trả về danh sách mới trong đó việc có mã `id` mang `title` mới đã bỏ khoảng trắng hai đầu; các trường khác của việc đó và các việc khác giữ nguyên, danh sách gốc không đổi.
- Kiểm tra và ném `Error` đúng thông báo:
  - `newTitle` không phải chuỗi hoặc rỗng sau khi bỏ khoảng trắng hai đầu: `Tiêu đề phải là chuỗi khác rỗng`.
  - Dài hơn 60 ký tự sau khi bỏ khoảng trắng hai đầu: `Tiêu đề tối đa 60 ký tự`.
  - Không có việc mã `id`: `Không có việc <id>` (ví dụ `Không có việc T9`).
