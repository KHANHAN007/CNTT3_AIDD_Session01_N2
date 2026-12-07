# N2 — Kiểm tra số test thực sự đã chạy

Tôi chạy `npm test` trong `starter/todo-app` trước khi sửa:

```text
> test
> node --test test/*.spec.js

ℹ tests 0
ℹ suites 0
ℹ pass 0
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 4.297
```

Tôi sửa trong một lượt: đổi `scripts.test` ở `package.json` thành `node --test test/*.test.js` để chạy đúng ba tệp test có sẵn; trong `src/render.js`, đổi lời gọi thành `overdue(tasks, now)` để tiêu đề dùng thời điểm được truyền vào. Tôi không sửa, xóa hay thêm tệp test và không sửa tệp nào khác trong `src/`.

Sau lượt sửa đó, tôi chạy lại `npm test`:

```text
> test
> node --test test/*.test.js

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (1.172292ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.072792ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (0.98875ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.512834ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 77.313625
```

Lời agent nói “không có test nào lỗi” đúng với kết quả đầu vì `fail 0`, nhưng lệnh đang tìm `*.spec.js` trong khi các tệp có đuôi `.test.js`, nên `tests 0`: chưa có test nào kiểm tra tính năng. Chỉ khi `tests 4`, `pass 4`, `fail 0` mới có bằng chứng để nhận phần sửa.
