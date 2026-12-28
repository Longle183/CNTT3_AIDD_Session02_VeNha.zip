# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `8cccfbf` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ cài đặt `filterByStatus` trong `src/filters.js`; 3 test phần A và 4 test cũ qua; thử `node -e` với `' Done '` ra `['T3']`, dữ liệu xấu `done: 'false'` và `done: 1` được tính chưa xong, `null`/số trả mảng mới đủ phần tử |
| 2 | B | `5a967fb` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ cài đặt `countOverdueByAssignee` trong `src/report.js` dùng ngày giờ máy (`getFullYear/getMonth/getDate`); 2 test phần B qua; thử `node -e` lúc `00:30` ngày `2026-12-08` ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, trim tên người và ném `Thời điểm không hợp lệ` khi `now` sai |
| 3 | C | `43adcb6` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ cài đặt `renameTask` trong `src/tasks.js` không đổi mảng gốc; 3 test phần C qua; thử `node -e` kiểm tra trim tiêu đề, đúng 60 ký tự hợp lệ, 61 ký tự ném `Tiêu đề tối đa 60 ký tự`, rỗng/`null`/số ném `Tiêu đề phải là chuỗi khác rỗng`, thiếu mã ném `Không có việc T9` |
| - | D | `5391422` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết `renderTabs` trong `src/tabs.js`; cả 14/14 test qua; thử `node -e` với `'ACTIVE'` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)`, `' Done '` và `null` đều đúng, không đổi dữ liệu gốc |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Chỉ sửa tệp `src/filters.js` để cài đặt hàm `filterByStatus(tasks, status)`, không sửa hàm khác hay tệp khác:
- Một việc chỉ được xem là đã xong khi `done === true`; mọi giá trị khác (`false`, `'false'`, `1`, thiếu trường `done`) là chưa xong.
- `status` bỏ khoảng trắng hai đầu, không phân biệt hoa thường: `'all'` lấy mọi việc, `'active'` lấy việc chưa xong, `'done'` lấy việc đã xong.
- Giá trị khác ba giá trị trên (kể cả `undefined`, `null`, số) trả mọi việc, không báo lỗi.
- Luôn trả mảng mới, giữ đúng thứ tự và không làm thay đổi danh sách hay từng việc gốc.

### Lượt 2

Chỉ sửa tệp `src/report.js` để cài đặt hàm `countOverdueByAssignee(tasks, now)`, không sửa tệp khác:
- Nếu `now` không phải đối tượng `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`.
- Việc quá hạn là việc chưa xong (`done !== true`) và có `due` (`YYYY-MM-DD`, không trống) nhỏ hơn ngày hiện tại của `now` theo giờ máy (dùng `getFullYear`, `getMonth`, `getDate` để đúng ở mọi múi giờ; đúng ngày hôm nay chưa quá hạn).
- Tên người phụ trách (`assignee`) bỏ khoảng trắng hai đầu; nếu rỗng, `null` hoặc không có thì gán `'Chưa giao'`.
- Trả đối tượng đếm số việc quá hạn của từng người có ít nhất 1 việc quá hạn; không có ai thì trả `{}`; không làm thay đổi dữ liệu gốc.

### Lượt 3

Chỉ sửa tệp `src/tasks.js` để cài đặt hàm `renameTask(list, id, newTitle)`, giữ nguyên `tasks` và `markDone`, không sửa tệp khác:
- Kiểm tra `newTitle`: nếu không phải chuỗi hoặc sau khi `.trim()` bị rỗng thì ném `Error('Tiêu đề phải là chuỗi khác rỗng')`.
- Nếu sau khi `.trim()` dài hơn 60 ký tự thì ném `Error('Tiêu đề tối đa 60 ký tự')`.
- Nếu trong `list` không có việc nào có `id` khớp thì ném `Error('Không có việc ' + id)`.
- Trả danh sách mới với việc có mã `id` mang tiêu đề đã `.trim()`, các trường khác và các việc khác giữ nguyên; tuyệt đối không làm thay đổi danh sách gốc.
