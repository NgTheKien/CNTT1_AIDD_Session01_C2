# C2. Mở lại việc đã xong

## Nhận xét từng dòng bản agent

- `const task = list.find(t => t.id === id);` — Tìm việc có mã `id` và trả về chính object nằm trong danh sách gốc, không phải bản sao; nếu mã không có (ví dụ 'T9') thì `task` là `undefined`. Dòng này tự nó không sai, nhưng tạo điều kiện cho hai lỗi ở dòng sau.
- `task.done = false;` — Ghi thẳng vào object gốc nên việc T3 trong danh sách gốc cũng thành chưa xong, sai yêu cầu 1 (giữ nguyên danh sách gốc cho màn hình lịch sử); với mã không có thì đọc `.done` của `undefined` ném TypeError, sai yêu cầu 2 (không được làm hỏng trang).
- `return list;` — Trả lại chính mảng gốc thay vì mảng mới, nên "bản trả về" và "danh sách gốc" là một, sai yêu cầu 1.

## Vì sao Nam chạy thử thấy đúng

Nam chỉ xem bản trả về (T3 chưa xong) mà không xem danh sách gốc. Thực tế danh sách gốc cũng đã bị đổi, và Nam không thử mã không có trong danh sách.

## Bản sửa

    function reopen(list, id) {
      return list.map(t => (t.id === id ? { ...t, done: false } : t));
    }

- `map` luôn tạo mảng mới nên `list` không bị đổi; mã không có thì chỉ trả bản sao giống `list`, không lỗi.
- `{ ...t, done: false }` tạo object mới cho việc cần mở lại, object gốc giữ nguyên `done: true`.

## Kết quả

| Lời gọi | Bản trả về | Danh sách gốc sau lời gọi |
|---|---|---|
| reopen(tasks, 'T3') | 8 việc, T3 chưa xong | T3 vẫn đã xong |
| reopen(tasks, 'T9') | 8 việc như cũ, không báo lỗi | không đổi |
