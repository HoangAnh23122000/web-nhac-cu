---
description: Lên đặc tả (spec.md) rồi kế hoạch (plan.md) cho một chức năng theo quy trình SDD, có dừng chờ nhóm duyệt
argument-hint: <mô tả chức năng, hoặc mã spec đang làm dở, ví dụ 11>
---

# /spec_plan — Đặc tả và kế hoạch theo SDD

Người dùng gọi lệnh này với yêu cầu: $ARGUMENTS

Yêu cầu có thể đi kèm hình ảnh (bản vẽ giao diện, ảnh chụp trang web khác, phác thảo tay). Nếu có hình, xem kỹ hình và coi đó là một phần của yêu cầu.

Làm đúng quy trình trong `CLAUDE.md` và `specs/README.md`. Người dùng là sinh viên mới học web: giải thích bằng tiếng Việt đơn giản, không dùng thuật ngữ khi chưa giải thích.

## Bước 0 — Xác định đang ở đâu

1. Đọc `specs/README.md` và danh sách thư mục trong `specs/`.
2. Nếu `$ARGUMENTS` là mã của một spec đã có (ví dụ `11`), mở thư mục đó và xem trạng thái:
   - `spec.md` còn "Nháp": đọc câu hỏi mở và hỏi lại người dùng những câu chưa trả lời.
   - `spec.md` đã "Đã duyệt" nhưng chưa có `plan.md`: sang **Bước 2**.
   - Đã có `plan.md` và plan đã bao gồm mọi thay đổi trong spec: báo người dùng bước tiếp theo là chạy `/spec_tasks_code <mã>`, rồi dừng.
3. Nếu là yêu cầu mới: đọc phần mã nguồn liên quan (`server/`, `public/`) để biết hệ thống đang có gì, rồi quyết định:
   - **Sửa chức năng đã có** (ví dụ đổi trang chi tiết sản phẩm, thuộc spec 02): sửa `spec.md` của chức năng đó. Thêm tiêu chí mới với mã tiếp theo, đánh dấu phần thay đổi, chuyển trạng thái về "Nháp". Không xóa tiêu chí cũ đang có test.
   - **Chức năng mới hẳn**: chép `specs/_mau/` thành `specs/<số tiếp theo>-<tên-khong-dau>/`, dùng số lớn hơn số lớn nhất hiện có.
   - Nếu không chắc là loại nào, hỏi người dùng trước khi viết.

## Bước 1 — Viết spec.md rồi DỪNG

1. Điền đủ các mục theo mẫu: bối cảnh, câu chuyện người dùng, phạm vi có làm và không làm, quy tắc nghiệp vụ, tiêu chí nghiệm thu, câu hỏi mở.
2. Tiêu chí nghiệm thu viết dạng "Khi ... thì ...", có mã riêng (ví dụ `SS-01`). Cột "Kiểm tra" ghi "Tự động: (sẽ viết test)" hoặc "Thủ công: <cách bấm thử>".
3. Nếu có hình: liệt kê từng phần nhìn thấy trong hình và ghi rõ phần nào đã có trên web, phần nào cần làm mới, phần nào chưa rõ thì đưa vào câu hỏi mở.
4. Áp dụng các yêu cầu bảo mật trong `specs/06-bao-mat/spec.md` (kiểm tra quyền, kiểm tra dữ liệu nhập, chống XSS) thành quy tắc hoặc tiêu chí cụ thể.
5. Mỗi câu hỏi mở phải kèm **phương án đề xuất** để người dùng chỉ cần trả lời "ok" nếu đồng ý.
6. Đặt trạng thái "Nháp". Thêm dòng vào bảng "Danh sách đặc tả" trong `specs/README.md` nếu là spec mới.
7. Ghi **Bước 1** vào `nhat-ky.md` của chức năng (tạo file nếu chưa có, theo cách viết của `specs/10-danh-gia-san-pham/nhat-ky.md`): chép nguyên văn yêu cầu người dùng, ghi có kèm hình hay không, tóm tắt những gì AI đã viết.
8. Trả lời người dùng: tóm tắt spec trong vài dòng, liệt kê câu hỏi mở kèm đề xuất, rồi hỏi: *"Bạn duyệt spec này chưa? Trả lời 'duyệt' hoặc cho mình biết cần sửa gì."*

**DỪNG Ở ĐÂY. Không viết plan.md, không viết code cho đến khi người dùng duyệt.**

Nếu người dùng yêu cầu sửa: sửa `spec.md`, ghi vào nhật ký người dùng đã sửa gì, rồi hỏi duyệt lại.

## Bước 2 — Sau khi duyệt: viết plan.md rồi DỪNG

Chỉ làm bước này khi người dùng đã duyệt rõ ràng (ví dụ "duyệt", "ok", "đồng ý").

1. Trong `spec.md`: ghi câu trả lời cho từng câu hỏi mở, đổi trạng thái sang "Đã duyệt", điền ngày duyệt.
2. Ghi vào nhật ký: nguyên văn câu duyệt của người dùng.
3. `plan.md` nằm cùng thư mục với `spec.md` (ví dụ `specs/02-san-pham/plan.md`). Nếu thư mục chưa có `plan.md` thì tạo mới từ `specs/_mau/plan.md`. Nếu đã có (chức năng từng được lên kế hoạch), **không ghi đè**: thêm một mục mới ở cuối file, tiêu đề "Thay đổi <ngày> — <tên thay đổi>", chỉ mô tả phần thay đổi.
4. Đọc kỹ mã nguồn liên quan rồi soạn kế hoạch theo mẫu: dữ liệu, API, giao diện, file sẽ sửa, kiểm thử (mỗi tiêu chí tự động ứng với một bài test), rủi ro. Tuân theo quy ước code trong `CLAUDE.md`: `HttpError`, `server/validate.js`, SQL dùng `?`, `transaction()`, `esc()`.
5. Nếu khi đọc code thấy điều gì làm spec không khả thi, báo người dùng và đề nghị sửa spec trước, không tự ý làm khác spec.
6. Ghi **Bước 2** vào nhật ký.
7. Trả lời người dùng: tóm tắt kế hoạch bằng lời dễ hiểu, rồi hỏi: *"Bạn duyệt kế hoạch này chưa? Duyệt xong, bạn gõ `/spec_tasks_code <mã>` để chia việc và bắt đầu code."*

**DỪNG Ở ĐÂY. Không viết tasks.md, không viết code trong lệnh này.**
