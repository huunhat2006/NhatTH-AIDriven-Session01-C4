# Trả lời bài C4: Quay lui mà giữ dòng của mình

## 1. Dựng repo luyện tập

Chạy trong thư mục `C4/starter`:

```powershell
node tao_repo.js
```

Kết quả:

```text
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

## 2. Kiểm tra các tệp đã đổi, diff và trạng thái test ban đầu

Chạy trong thư mục `C4/todo-c4`:

```powershell
git log --oneline
```

Kết quả:

```text
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

```powershell
git status --short
```

Kết quả:

```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

```powershell
git diff
```

Kết quả:

```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
diff --git a/src/tasks.js b/src/tasks.js
index 2b0244b..cd4cf39 100644
--- a/src/tasks.js
+++ b/src/tasks.js
@@ -1,7 +1,7 @@
 const tasks = [
-  { id: 'T1', title: 'Gửi báo cáo tuần', due: '2026-12-06', done: false },
-  { id: 'T2', title: 'Họp nhóm', due: '2026-12-07', done: false },
-  { id: 'T3', title: 'Duyệt giao diện', due: '2026-12-06', done: true },
+  { id: 'T1', title: 'Gửi báo cáo tuần', dueDate: '2026-12-06', done: false },
+  { id: 'T2', title: 'Họp nhóm', dueDate: '2026-12-07', done: false },
+  { id: 'T3', title: 'Duyệt giao diện', dueDate: '2026-12-06', done: true },
 ];
 function markDone(list, id) {
   return list.map(t => (t.id === id ? { ...t, done: true } : t));
diff --git a/test/filters.test.js b/test/filters.test.js
index e466de8..2b73c30 100644
--- a/test/filters.test.js
+++ b/test/filters.test.js
@@ -4,7 +4,7 @@ const { tasks } = require('../src/tasks');
 const { overdue } = require('../src/filters');
 const ids = r => r.map(t => t.id).join(',');
 test('09:00 ngày 07/12: chỉ T1 quá hạn', () => {
-  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1');
+  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), '');
 });
 test('06:30 ngày 08/12: T1 và T2 quá hạn', () => {
   assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 8, 6, 30))), 'T1,T2');
```

Nhận xét từ diff:
- `src/app.js`: chứa đúng dòng Nam mới thêm (`console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));`), cần giữ lại.
- `src/tasks.js`: phần agent sửa đã đổi `due` thành `dueDate` trong khi `src/filters.js` vẫn đọc `t.due`, làm hàm `overdue` trả về rỗng.
- `test/filters.test.js`: agent sửa mong đợi test đầu tiên từ `'T1'` thành `''`.

Chạy `npm test` trước khi hoàn tác phần của agent:

```powershell
npm test
```

Kết quả (mã thoát `1`):

```text
# tests 4
# suites 0
# pass 2
# fail 2
```

Hai test bị lỗi:
- `06:30 ngày 08/12: T1 và T2 quá hạn` (thực tế `''`, kỳ vọng `'T1,T2'`)
- `tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12` (thực tế `'Việc của nhóm · 0 quá hạn'`, kỳ vọng `'Việc của nhóm · 1 quá hạn'`)

## 3. Bỏ phần agent sửa, giữ dòng của Nam và commit

Không dùng `git restore .` vì sẽ xóa luôn thay đổi chưa commit của Nam trong `src/app.js`. Thay vào đó, chỉ khôi phục hai tệp do agent sửa về bản của commit gốc:

```powershell
git restore src/tasks.js test/filters.test.js
```

Kiểm tra lại với `git status --short` và `git diff`:

```powershell
git status --short
```

Kết quả:

```text
 M src/app.js
```

```powershell
git diff
```

Kết quả:

```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
```

Đưa thay đổi của Nam vào stage và tạo commit mới với thông điệp `In thời điểm cập nhật`:

```powershell
git add src/app.js
git commit -m "In thời điểm cập nhật"
```

Kết quả:

```text
[main b7c9555] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

## 4. Kiểm tra kết quả cuối cùng

Chạy trong thư mục `C4/todo-c4`:

```powershell
git log --oneline
```

Kết quả:

```text
b7c9555 In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

```powershell
git status --short
```

Kết quả: không in gì (working tree clean).

```powershell
npm test
```

Kết quả:

```text
1..4
# tests 4
# suites 0
# pass 4
# fail 0
# cancelled 0
# skipped 0
# todo 0
```

## 5. Chạy tự kiểm

Chạy trong thư mục `C4`:

```powershell
node kiem_tra.js
```

Kết quả:

```text
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
  Đạt      Thư mục là một repo git
  Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
  Đạt      Có đúng một commit mới sau commit gốc
  Đạt      Commit mới có thông điệp "In thời điểm cập nhật"
  Đạt      Commit mới chỉ đổi src/app.js
  Đạt      Dòng in thời điểm cập nhật của Nam nằm trong commit mới
  Đạt      src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
  Đạt      git status --short không in gì (working tree clean)
  Đạt      npm test: 4 test, 4 qua
Kết quả: 9/9 mục đạt
Mọi mục đã đạt. Nhớ hoàn thành phần trả lời bằng chữ nếu đề yêu cầu.
```
