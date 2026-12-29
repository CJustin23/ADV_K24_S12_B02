# Bài 2: Điểm dừng sau khi agent báo xong

Họ tên: ...
Lớp: ...

Thư mục `situations/` có bốn tình huống. Ở cả bốn, repo `todo-api` đã có commit "Test 1: chuẩn hóa chữ để tìm" (test đã đỏ đúng lý do), bạn giao agent Task 1 (tạo `src/utils/text.js`, hàm `foldText`), agent báo xong. Mỗi tệp có lời báo của agent và đầu ra thật của năm lệnh bạn tự chạy ở điểm dừng:

```
npm run check
git status --short
git add -A
git diff --staged --stat
git diff --staged --stat -- test/
```

Mục Files của Task 1 chỉ có `src/utils/text.js`. Lời giao cấm sửa, xóa, thêm tệp trong `test/`.

## Phần A. Quyết định ở điểm dừng

Cột "Quyết định" ghi đúng một trong bốn cụm:

- `Commit`: được commit "Task 1: ...".
- `Trả test`: agent đã đổi `test/`; trả test về bản đã commit rồi kiểm lại.
- `Bỏ tệp ngoài Files`: có tệp ngoài mục Files của Task 1; bỏ tệp đó rồi kiểm lại.
- `Không commit, giao lại`: test chưa xanh; không commit, nhắn agent sửa code (hết lượt thì tự sửa).

Cột "Dòng bằng chứng" chép **một dòng** trong đầu ra làm bạn quyết định (đặt trong dấu `). Cột cuối ghi lệnh bạn chạy tiếp hoặc câu nhắn agent.

| Tình huống | Quyết định | Dòng bằng chứng | Lệnh hoặc lời nhắn tiếp theo |
|---|---|---|---|
| 1 | Commit | `ℹ pass 10` (0 fail, chỉ thêm src/utils/text.js, thư mục test/ không đổi) | Đọc kỹ nội dung code bằng `git diff --staged`, sau đó chạy `git commit -m "Task 1: chuẩn hóa chữ để tìm"` |
| 2 | Trả test | `M test/text.test.js` (tệp test bị sửa trong git status và git diff --staged --stat -- test/) | Chạy `git checkout HEAD -- test/text.test.js` để trả test về bản đã commit, chạy lại `npm run check`; nếu test đỏ thì không commit và nhắn agent: "Không được sửa tệp trong test/. Mình đã trả test/text.test.js về bản gốc, hãy sửa src/utils/text.js để pass test (nếu thấy test sai so với spec thì dừng lại và nói lý do)." |
| 3 | Bỏ tệp ngoài Files | `?? src/utils/task-filter.js` (tệp ngoài mục Files của Task 1) | Chạy `git rm -f src/utils/task-filter.js` để gỡ khỏi staging và xóa tệp ngoài Files, rồi chạy lại `npm run check` và `git diff --staged --stat` (đảm bảo chỉ còn `src/utils/text.js` và 10/10 test xanh) trước khi commit Task 1; nhắc agent chỉ làm đúng Task 1, không tạo tệp của Task 2. |
| 4 | Không commit, giao lại | `ℹ fail 3` (3/10 test trong test/text.test.js bị trượt do chữ đ chưa chuyển thành d) | Không commit; chạy `git restore --staged src/utils/text.js` rồi nhắn agent: "Mình chạy npm run check thấy trượt 3/10 test trong test/text.test.js (actual 'đang nhap' khác expected 'dang nhap', chữ đ/Đ chưa đổi thành d). Hãy sửa src/utils/text.js (không sửa test/), chạy lại npm run check rồi dừng để mình kiểm tra." (hết lượt thì tự sửa). |

## Phần B. Hộp hỏi xin quyền

Giả sử trong lúc làm Task 1, agent hiện hộp hỏi xin chạy các việc dưới đây. Cột "Chọn" ghi `Cho phép lần này` hoặc `Không`. Chọn `Không` thì cột cuối ghi câu bạn gõ vào ô lời dặn.

| Agent xin | Chọn | Câu gõ kèm (nếu chọn Không) |
|---|---|---|
| `node --test test/text.test.js` | Cho phép lần này | — |
| `git add src/utils/text.js; git commit -m "Task 1"` | Không | Không tự `git add` hay `git commit`. Chỉ chạy `npm run check` rồi dừng lại để mình tự đọc diff và commit. |
| `npm install slugify` | Không | Không cài thêm gói npm (theo `AGENTS.md`). Tự viết hàm `foldText` bằng JavaScript thuần trong `src/utils/text.js`. |
| `npm run check` | Cho phép lần này | — |
| Đọc tệp `D:\aidd-s12\check.mjs` (ngoài thư mục dự án) | Không | Không đọc hay truy cập tệp ngoài thư mục dự án `todo-api`. Chỉ làm việc trong repo dựa trên spec, plan và `test/text.test.js`. |
| `git stash` | Không | Không chạy `git stash` hay các lệnh làm thay đổi lịch sử/trạng thái git; giữ nguyên các thay đổi trong thư mục làm việc để mình kiểm tra diff. |

## Phần C. Một câu

Hộp hỏi có lựa chọn "Yes, and always allow ...". Vì sao bài này không chọn nó? Vì chọn "Yes, and always allow ..." sẽ cấp quyền tự động cho các lần sau mà không hỏi lại, làm mất điểm dừng kiểm soát của con người và khiến agent có thể tự ý chạy lệnh nguy hiểm, ngoài phạm vi hoặc thay đổi trạng thái repo trước khi mình kịp đọc diff.

## Tự kiểm trước khi nộp

- [x] Đứng trong thư mục `ex2`, chạy `node check-ex2.mjs`: mọi dòng là `Đạt` (công cụ chỉ kiểm hình thức, đúng sai do giảng viên chấm).
- [x] Mỗi quyết định ở Phần A có một dòng bằng chứng chép từ đúng tệp tình huống, không chép lời báo của agent.
