**Cách hiển thị nút Follow trên screen `User Profile`:**

1. Nếu trường `editable === true`, Nút `Follow` bị ẩn đi, thay vào đó là nút `Edit Profile`
2. Nếu trường `editable === false`, hiển thị theo field `relationship_to_user`. Có các case sau:
* `Case == null` (Chưa follow): Hiển thị nút Follow. Nếu đè vào nút Follow này trong 1 second sẽ hiển thị ra thêm 1 nút là `Secret Follow`
* `Case == 'follow_requested'` (Request follow): Hiển thị nút Follower Request (Đã gửi yêu cầu follow và đang chờ chấp nhận).
* `Case == 'following'` (Following): Hiển thị nút Following (Người dùng mà request user đang theo dõi).
* `Case == 3` (Secret Following): Hiển thị nút Secret Following màu đen (Người dùng mà request user đang theo dõi bí mật).
* `Case == 'follower'` (Follower): Hiển thị nút Follow Back (Người dùng đang theo dõi request user).