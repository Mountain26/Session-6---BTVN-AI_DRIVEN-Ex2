# Bài nộp Session 6 — Ex2

- Phần 1: [review.md](in-class/starter/review.md), quyết định **Trả lại** với bằng chứng chạy thực tế.
- Phần 2: [AGENTS.md](in-class/starter/device-api/AGENTS.md), đúng bốn mục, 24 dòng có chữ.
- Kết quả: `npm test` qua 11/11; `npm run check` mã thoát 1 với bốn lỗi đặt tên; `py check.py` đạt **22/22 mục**.
- Mã của agent giữ nguyên, gồm cả các lỗi cần phản biện. Không sửa dữ liệu thật.

## Kiểm bài sau khi tải từ GitHub

Git không lưu thư mục `.git` của repo lồng nhau như tệp thông thường. Bản [submission.zip](in-class/submission.zip) giữ nguyên repo `device-api`, gồm hai commit `671b810`, `60851ea`, thay đổi chưa commit của agent và `AGENTS.md` chưa commit.

Giải nén `in-class/submission.zip` vào một thư mục trống riêng. Trong thư mục vừa giải nén (có `check.py` và `starter`), chạy:

```text
python check.py
```

Trên Windows nếu lệnh `python` trỏ tới Microsoft Store, dùng:

```text
py check.py
```

Commit `first commit` thuộc repo nộp bài bên ngoài; repo `device-api` trong bản ZIP vẫn chỉ có hai commit của Nam. Các tệp mã nguồn trên GitHub là bản xem trực tiếp; dùng bản ZIP để kiểm cả trạng thái Git theo đề.
