# Nhật ký giao việc S2: Thêm mục "Việc đã xong:" ở cuối báo cáo tuần

## Trước khi giao

### Việc nhỏ tự chọn
Thêm mục **`Việc đã xong:`** ở cuối **báo cáo tuần** (`weeklyReport`) để chị Linh và nhóm xem nhanh danh sách các việc đã hoàn thành trong tuần (khác với các việc trong ngân hàng bài như `Việc chưa giao:`, ghi `- Không có việc nào` ở báo cáo riêng hay gom hàm `line`).

### Câu hỏi người mới cần hỏi và câu trả lời của chị Linh (bạn cùng lớp đóng vai)

1. **Hỏi:** Mục `Việc đã xong:` đặt ở vị trí nào trong báo cáo tuần để không ảnh hưởng bảng tính đang đọc dữ liệu?
   - **Chị Linh trả lời:** Đặt ở cuối cùng, ngay sau mục `Sắp đến hạn (thứ Bảy – thứ Hai):`. Tuyệt đối không đổi nội dung hay thứ tự 3 dòng đầu (`Tổng số việc:`, `Đã xong:`, `Quá hạn:`) và giữ nguyên toàn bộ 12 dòng hiện có.
2. **Hỏi:** Mỗi dòng việc đã xong cần hiển thị những thông tin nào và theo định dạng nào?
   - **Chị Linh trả lời:** Hiển thị giống định dạng dòng việc hiện có trong báo cáo: `- <tiêu đề> · <người phụ trách hoặc 'Chưa giao'> · <DD/MM>`.
3. **Hỏi:** Việc đã xong có cần lọc theo ngày hạn (ví dụ chỉ lấy trong tuần) hay lấy tất cả việc có `done === true` trong danh sách hiện tại?
   - **Chị Linh trả lời:** Lấy tất cả việc có `done === true` trong danh sách `tasks`, giữ nguyên thứ tự trong mảng; không làm thay đổi mảng gốc.
4. **Hỏi:** Nếu không có việc nào đã xong thì có in tiêu đề `Việc đã xong:` không, hay ghi dòng phụ?
   - **Chị Linh trả lời:** Vẫn in dòng tiêu đề `Việc đã xong:` và không thêm dòng phụ nào bên dưới (đồng nhất với cách hiển thị hiện tại của mục `Sắp đến hạn (thứ Bảy – thứ Hai):`).
5. **Hỏi:** Báo cáo riêng (`personalReport`) và cách gọi lệnh CLI có thay đổi gì không?
   - **Chị Linh trả lời:** Không đổi. Hai lệnh cũ `node src/app.js 2026-12-11` và `node src/app.js 2026-12-11 Nam` vẫn chạy bình thường; báo cáo riêng giữ nguyên hoàn toàn.

### Kế hoạch chia bước
- **Bước 1:** Thêm hàm `completedTasks(tasks)` vào `src/filters.js` (lọc `t.done === true`) và export ra. Không sửa báo cáo, đầu ra ứng dụng giữ nguyên 100% so với `ban_luu.txt`.
- **Bước 2:** Dùng `completedTasks` trong `weeklyReport` của `src/report.js` để thêm mục `Việc đã xong:` ở cuối báo cáo tuần.

### Bản lưu và trạng thái trước khi giao
- Commit gốc trước khi giao: `73f5642` (`Báo cáo riêng: quá hạn và sắp đến hạn (4/4 test)`).
- Bản lưu `ban_luu.txt` đã có sẵn từ `node tao_repo.js` (tương ứng đầu ra thật của `node src/app.js 2026-12-11` ở commit gốc) và được `.gitignore` bỏ qua (`git check-ignore -v ban_luu.txt` -> `.gitignore:1:ban_luu*.txt	ban_luu.txt`).
- Đã kiểm nền trước khi giao: `npm test` đạt `# tests 4`, `# pass 4`, `# fail 0`.

## Yêu cầu

Mục tiêu:
Bổ sung mục `Việc đã xong:` ở cuối báo cáo tuần (`weeklyReport`) liệt kê các việc đã hoàn thành (`done === true`) theo định dạng `- <title> · <owner ?? 'Chưa giao'> · <DD/MM>`, chia làm 2 bước (Bước 1 thêm hàm lọc `completedTasks` ở `src/filters.js`, Bước 2 hiển thị mục mới ở `src/report.js`).

Bối cảnh:
Dự án Todo chạy bằng Node.js (CommonJS) trong thư mục `todo-s2`, gồm 7 việc mẫu (`T1`–`T7`), nhóm 4 người (`An`, `Bình`, `Hà`, `Nam`) và 4 test sẵn trong `test/filters.test.js`, `test/report.test.js`. Báo cáo tuần chạy bằng `node src/app.js 2026-12-11`, báo cáo riêng chạy bằng `node src/app.js 2026-12-11 Nam`.

Ràng buộc:
- Không sửa các tệp test cũ (`test/filters.test.js`, `test/report.test.js`), không sửa `src/tasks.js`, `src/team.js`, `src/app.js` và `package.json`.
- Giữ nguyên 3 dòng bảng tính đọc (`Tổng số việc: 7`, `Đã xong: 1`, `Quá hạn: 4`) và toàn bộ 12 dòng hiện có của báo cáo tuần.
- Giữ nguyên đầu ra của báo cáo riêng (`personalReport`).
- Chỉ dùng JavaScript thuần (Node CommonJS, `const`/`let`, `===`, thụt lề 2 khoảng trắng, tên biến và hàm tiếng Anh, lưu UTF-8), không cài thêm thư viện ngoài, không làm thay đổi mảng `tasks` đầu vào.
- Giao từng bước theo đúng phạm vi từng tệp: Bước 1 chỉ sửa `src/filters.js`, Bước 2 chỉ sửa `src/report.js`.

Tiêu chí hoàn thành:
- `npm test` chạy qua toàn bộ 4/4 test (`# tests 4`, `# fail 0`).
- `completedTasks(tasks)` trả về mảng mới chỉ gồm các phần tử có `done === true` (không nhận giá trị truthy khác như `'true'` hay `1`).
- Chạy `node src/app.js 2026-12-11 | diff ban_luu.txt -` ở Bước 1 không có khác biệt; ở Bước 2 chỉ thêm đúng 2 dòng ở cuối:
  - `Việc đã xong:`
  - `- Duyệt giao diện · Hà · 07/12`
- Khi không có việc đã xong, chỉ in tiêu đề `Việc đã xong:`; khi việc đã xong có `owner: null`, hiển thị `Chưa giao`.
- Lệnh cũ `node src/app.js 2026-12-11 Nam` cho đầu ra y hệt trước khi sửa.

## Bước 1

- **Commit trước khi giao:** `73f5642`
- **Yêu cầu gửi (Lượt 1):** Chỉ sửa `src/filters.js`: thêm hàm `completedTasks(tasks)` trả về mảng mới gồm các việc có `t.done === true` và export thêm `completedTasks` trong `module.exports`. Không sửa các hàm cũ hay tệp khác.
- **Lời báo của agent:** Đã thêm hàm `completedTasks(tasks)` dùng `tasks.filter(t => t.done === true)` vào `src/filters.js`, export cùng `todayLocal` và `overdue`, không chạm tệp khác.

| Nguồn | Lệnh | Kết quả thật | Quyết định |
|---|---|---|---|
| Test | `npm test` | `# tests 4`, `# pass 4`, `# fail 0` | Đạt |
| Diff | `git diff --stat` và `git diff` | Chỉ đổi 1 tệp `src/filters.js` (`+4/-1`), thêm đúng hàm `completedTasks` và export, không đụng tệp test hay tệp khác | Đạt |
| Chạy ứng dụng (báo cáo chung & bản lưu) | `node src/app.js 2026-12-11` so với `ban_luu.txt` | Khớp 100% (`Match ban_luu.txt: True`), 3 dòng bảng tính đọc giữ nguyên | Đạt |
| Chạy ứng dụng (lệnh cũ báo cáo riêng) | `node src/app.js 2026-12-11 Nam` | In đúng báo cáo riêng của Nam (2 việc quá hạn, mục Sắp đến hạn trống) | Đạt |
| Kiểm tra hàm mới | `node -e "...completedTasks..."` | Với `tasks` ra `['T4']`; với dữ liệu bẩn `done: 'true'` và `done: 1` chỉ nhận `done === true` (`['C']`) | Đạt |

- **Quyết định Bước 1:** Đạt cả ba nguồn bằng chứng -> giữ thay đổi và commit `dc255c2` (`Bước 1: thêm hàm completedTasks lọc việc đã xong trong src/filters.js`).

## Bước 2

- **Commit trước khi giao:** `dc255c2`
- **Yêu cầu gửi (Lượt 2):** Chỉ sửa `src/report.js`: import `completedTasks` từ `./filters`, trong `weeklyReport(tasks, now)` thêm mục `'Việc đã xong:'` ở cuối cùng kèm danh sách việc đã xong theo định dạng `- ${t.title} · ${t.owner ?? 'Chưa giao'} · ${dm(t.due)}`. Giữ nguyên 12 dòng đầu của `weeklyReport` và không đụng `personalReport` hay tệp khác.
- **Lời báo của agent:** Đã import `completedTasks` và bổ sung mục `Việc đã xong:` vào cuối `weeklyReport` trong `src/report.js`, giữ nguyên các dòng phía trên và `personalReport`.

| Nguồn | Lệnh | Kết quả thật | Quyết định |
|---|---|---|---|
| Test | `npm test` | `# tests 4`, `# pass 4`, `# fail 0` | Đạt |
| Diff | `git diff --stat` và `git diff` | Chỉ đổi 1 tệp `src/report.js` (`+4/-1`), import `completedTasks` và thêm `'Việc đã xong:'`, `...finished` ở cuối `weeklyReport`; không sửa tệp test cũ | Đạt |
| Chạy ứng dụng (báo cáo chung) | `node src/app.js 2026-12-11` | In đủ 14 dòng; 3 dòng đầu giữ nguyên (`Tổng số việc: 7`, `Đã xong: 1`, `Quá hạn: 4`); cuối báo cáo có `Việc đã xong:` và `- Duyệt giao diện · Hà · 07/12` | Đạt |
| So với bản lưu (Git Bash) | `node src/app.js 2026-12-11 \| diff ban_luu.txt -` | `12a13,14` -> chỉ thêm đúng 2 dòng `> Việc đã xong:` và `> - Duyệt giao diện · Hà · 07/12`; 12 dòng cũ không đổi | Đạt |
| Chạy ứng dụng (lệnh cũ báo cáo riêng) | `node src/app.js 2026-12-11 Nam` | Đầu ra y hệt bản gốc (`Báo cáo tuần của Nam đến 11/12/2026`, `Quá hạn: 2`, T2, T3, mục Sắp đến hạn trống) | Đạt |
| Kiểm tra trường hợp biên | `node -e "...weeklyReport..."` | Khi 0 việc xong: chỉ in `Việc đã xong:`; khi việc xong có `owner: null`: in `- Việc B · Chưa giao · 09/12` | Đạt |

- **Quyết định Bước 2:** Đạt cả ba nguồn bằng chứng -> giữ thay đổi và commit `685d6dc` (`Bước 2: thêm mục Việc đã xong ở cuối báo cáo tuần`).

## Sau khi duyệt

- Toàn bộ 4/4 test cũ chạy qua (`npm test`: `# tests 4`, `# pass 4`, `# fail 0`); hai tệp `test/filters.test.js` và `test/report.test.js` không bị sửa.
- Ba dòng bảng tính đọc (`Tổng số việc: 7`, `Đã xong: 1`, `Quá hạn: 4`) và toàn bộ 12 dòng đầu của báo cáo tuần giữ nguyên như `ban_luu.txt`.
- Hai lệnh cũ `node src/app.js 2026-12-11` và `node src/app.js 2026-12-11 Nam` đều chạy đúng.
- `ban_luu.txt` vẫn còn trong thư mục nhưng được `.gitignore` bỏ qua; `git status` sạch sau khi commit `nhat_ky.md`.
- Lịch sử commit rõ ràng theo từng bước đã kiểm chứng (`73f5642` -> `dc255c2` -> `685d6dc` -> commit nhật ký).

Tổng số lượt gửi: 2/4
