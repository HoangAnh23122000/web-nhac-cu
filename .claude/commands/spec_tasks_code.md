---
description: Chia kế hoạch đã duyệt thành tasks.md, rồi code và test từng việc theo SDD, dừng sau mỗi việc cho nhóm xem
argument-hint: <mã spec, ví dụ 11>
---

# /spec_tasks_code — Chia việc, code và kiểm thử theo SDD

Người dùng gọi lệnh này với: $ARGUMENTS

Đây là nửa sau của quy trình SDD, nối tiếp `/spec_plan`. Làm đúng `CLAUDE.md` và `specs/README.md`. Người dùng là sinh viên mới học web: giải thích bằng tiếng Việt đơn giản, không dùng thuật ngữ khi chưa giải thích.

**Nguyên tắc chính: làm MỘT việc rồi DỪNG cho người dùng xem.** Không làm liền nhiều việc, kể cả khi người dùng đang vội.

## Bước 0 — Kiểm tra điều kiện

1. Tìm thư mục spec theo mã trong `$ARGUMENTS` (ví dụ `11` → `specs/11-*/`). Nếu không có mã, xem `specs/README.md` và hỏi người dùng muốn làm chức năng nào.
2. Đọc `spec.md`, `plan.md`, `tasks.md` (nếu có) và `nhat-ky.md`.
3. **Từ chối làm tiếp** nếu:
   - `spec.md` chưa ở trạng thái "Đã duyệt", hoặc chưa có `plan.md`: nhắc người dùng chạy `/spec_plan <mã>` trước.
   - Nhật ký không ghi lại việc nhóm đã duyệt plan (hoặc phần "Thay đổi ..." mới nhất của plan): hỏi người dùng đã duyệt plan chưa.
4. Xác định đang ở đâu:
   - Chưa có `tasks.md`, hoặc plan có phần "Thay đổi ..." chưa được chia việc: sang **Bước 1**.
   - `tasks.md` đã viết nhưng nhật ký chưa ghi nhóm duyệt: nhắc người dùng duyệt.
   - Đã duyệt, còn việc chưa đánh dấu `[x]`: sang **Bước 2**, làm việc đầu tiên chưa xong.
   - Mọi việc đã `[x]`: sang **Bước 3**.

## Bước 1 — Viết tasks.md rồi DỪNG

1. `tasks.md` nằm cùng thư mục với `spec.md`. Chưa có thì tạo từ `specs/_mau/tasks.md`. Đã có thì **không ghi đè**: thêm mục mới ở cuối "Thay đổi <ngày> — <tên thay đổi>" và đánh số việc nối tiếp (ví dụ T14, T15).
2. Chia plan thành việc nhỏ, mỗi việc làm xong trong một lần và kiểm tra được. Nhóm theo phần: Máy chủ, Kiểm thử, Giao diện, Dữ liệu demo và tài liệu (xem mẫu `specs/10-danh-gia-san-pham/tasks.md`).
3. Mỗi việc ghi: `- [ ] **Tn.** <việc> — *xong khi:* <điều kiện, thường là "test XX-01 qua" hoặc "XX-05 đúng khi bấm thử">`.
4. Việc viết test đặt **trước** việc code phía máy chủ tương ứng (viết test trước, chạy thấy lỗi, rồi code cho qua).
5. Việc cuối luôn là: điền tên bài test vào cột "Kiểm tra" của spec, cập nhật `specs/README.md`, `README.md`, `TODO.md` nếu cần, và bấm thử các tiêu chí thủ công.
6. Ghi **Bước 3 — Danh sách việc** vào `nhat-ky.md`.
7. Trả lời người dùng: liệt kê các việc bằng lời dễ hiểu, rồi hỏi: *"Bạn duyệt danh sách việc này chưa? Duyệt xong mình sẽ làm việc T1 trước."*

**DỪNG Ở ĐÂY. Không viết code cho đến khi người dùng duyệt.**

## Bước 2 — Làm MỘT việc rồi DỪNG

Chỉ làm khi `tasks.md` đã được duyệt. Mỗi lần người dùng nói "tiếp", "ok" hoặc gọi lại lệnh, làm đúng **một** việc chưa xong đầu tiên:

1. Nói trước một câu: đang làm việc nào, sẽ sửa file nào.
2. Làm việc đó, bám đúng spec và plan. Quy ước code trong `CLAUDE.md`:
   - Thông báo lỗi và chú thích bằng tiếng Việt.
   - Lỗi có chủ đích dùng `HttpError(status, message)` trong `server/errors.js`.
   - Kiểm tra dữ liệu nhập bằng `server/validate.js`.
   - SQL luôn dùng tham số `?`; nhiều câu ghi liên quan nhau bọc trong `transaction()`.
   - Giao diện: dữ liệu người dùng nhập phải qua `esc()` trước khi đưa vào HTML.
   - Đáp ứng `specs/06-bao-mat/spec.md`.
3. Nếu là việc viết test: viết test trong `test/`, chạy `npm test` và **xác nhận test mới lỗi** trước khi có code (ghi số bài qua/lỗi vào nhật ký).
4. Chạy `npm test`. Nếu có bài lỗi ngoài dự kiến, sửa cho đến khi qua; nếu không sửa được, báo thật cho người dùng kèm kết quả lỗi, không đánh dấu xong.
5. Việc có phần giao diện: khởi động web và tự xem kết quả (chụp màn hình nếu được), kiểm tra cả màn hình điện thoại. Test tự động không bắt được lỗi hiển thị.
6. Nếu phát hiện spec hoặc plan sai hay thiếu: **dừng lại**, báo người dùng, đề nghị sửa `spec.md` trước (quy tắc 4 trong `CLAUDE.md`). Không tự làm khác spec.
7. Đánh dấu `[x]` việc đó trong `tasks.md`. Nếu có test mới, điền tên test vào cột "Kiểm tra" của tiêu chí tương ứng trong `spec.md`.
8. Ghi vào `nhat-ky.md` (mục **Bước 4 — Code và kiểm thử**): việc đã làm, file đã sửa, kết quả `npm test`, lỗi gặp phải và cách xử lý (ghi rõ lỗi do code của AI hay do nguyên nhân khác).
9. Trả lời người dùng:
   - Việc vừa làm, giải thích ngắn gọn bằng lời dễ hiểu.
   - Kết quả `npm test` (bao nhiêu bài qua).
   - Nếu có giao diện: hướng dẫn bạn tự bấm thử để xem (vào trang nào, bấm gì, sẽ thấy gì).
   - Còn bao nhiêu việc, việc tiếp theo là gì.
   - Hỏi: *"Bạn xem ổn chưa? Trả lời 'tiếp' để làm việc Tn, hoặc cho mình biết cần sửa gì."*

**DỪNG Ở ĐÂY sau mỗi việc.** Nếu người dùng yêu cầu sửa, sửa xong ghi vào nhật ký người dùng đã sửa gì, rồi hỏi lại.

## Bước 3 — Hoàn thành

Khi mọi việc đã `[x]`:

1. Chạy lại toàn bộ `npm test`.
2. Kiểm tra mọi tiêu chí trong `spec.md` đều có cột "Kiểm tra" cụ thể (tên test thật trong `test/`, hoặc cách bấm thử).
3. Đổi trạng thái spec sang "Đã xong"; cập nhật bảng trong `specs/README.md`.
4. Ghi **Kết quả cuối** vào nhật ký: số bài test qua, danh sách file đã thay đổi, ảnh chụp màn hình (nếu có).
5. Trả lời người dùng: tóm tắt chức năng đã xong, danh sách tiêu chí cần **bạn tự bấm thử** trên trình duyệt kèm cách làm, và nhắc commit lên git (không tự commit nếu người dùng chưa bảo).
