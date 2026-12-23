# SESSION06 - Bài tập 5: AGENTS.md cho device-api

Bài làm của sinh viên `Trần Nguyễn Hữu Khánh` cho Bài tập 5 Session 06 (`AI Driven Software Development`).

## Tệp nộp

- `starter/device-api/AGENTS.md`: file quy ước gồm 4 mục (`Lệnh`, `Cấu trúc thư mục`, `Quy ước code`, `Không được làm`), 25 dòng có chữ, cập nhật theo commit mới nhất `671b810` và không còn tên lỗi thời.

## Kết quả tự kiểm

Chạy tại thư mục `ex5`:

```text
python check.py --part 2
Kết quả: 16/16 mục đạt.
```

Chạy lệnh kiểm trong `device-api` trên bản chưa sửa:
- `npm test`: `11/11` test qua (`exit 0`).
- `npm run check` và `node scripts/check_names.js`: báo đủ 4 chỗ sai quy ước đặt tên (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`, `exit 1`).
