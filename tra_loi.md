1. Kiểm tra trạng thái
Lệnh:

git status --short
Kết quả:

M src/app.js
M src/tasks.js
M test/filters.test.js
Nhận xét:

src/app.js là thay đổi của Nam.
src/tasks.js và test/filters.test.js là thay đổi do agent.
2. Xem thay đổi
Lệnh:

git diff
Kết quả:

src/app.js thêm dòng:
console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
src/tasks.js đổi trường:
due
thành:

dueDate
test/filters.test.js bị sửa.
3. Vì sao không dùng git restore .
Không dùng:

git restore .
vì lệnh này sẽ khôi phục tất cả các file về commit gần nhất.

Khi đó dòng:

console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
của Nam trong src/app.js cũng bị mất.

Mục tiêu của bài là giữ lại dòng của Nam và chỉ bỏ thay đổi của agent.

4. Khôi phục thay đổi của agent
Lệnh:

git restore src/tasks.js
git restore test/filters.test.js
Kết quả:

Bỏ thay đổi do agent.
Giữ nguyên src/app.js.
5. Chạy kiểm tra
Lệnh:

npm test
Kết quả:

tests 4
pass 4
fail 0
Nhận xét:

Toàn bộ test đều qua.

6. Commit phần của Nam
Lệnh:

git add src/app.js
git commit -m "In thời điểm cập nhật"
Kết quả:

Tạo một commit mới chỉ chứa thay đổi trong src/app.js.

7. Kiểm tra lịch sử
Lệnh:

git log --oneline
Kết quả:

446b2de In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
Nhận xét:

Có đúng 2 commit.

Commit mới nhất là:

In thời điểm cập nhật
8. Kiểm tra trạng thái cuối
Lệnh:

git status --short
Kết quả:

(không in gì)
Nhận xét:

Working tree sạch.

Kết luận
Giữ lại được dòng in thời điểm cập nhật của Nam.
Loại bỏ thay đổi đổi tên trường ngày hạn của agent.
4/4 test qua.
Có đúng một commit mới với thông điệp:
In thời điểm cập nhật