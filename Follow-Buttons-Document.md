## Cách hiển thị nút Follow trên screen `User Profile`:

1. Nếu trường `editable === true`, Nút `Follow` bị ẩn đi, thay vào đó là nút `Edit Profile`
2. Nếu trường `editable === false`, hiển thị theo 2 field `followed_by_viewer` và `follows_viewer`.

Trong đó:

* `followed_by_viewer`: Check xem người bạn đang view có theo dõi bạn hay chưa
* `follows_viewer`: Check bạn đã theo dõi người bạn đang view hay không. Nếu có thì theo dõi theo kiểu gì

## Có các case sau:

1. `followed_by_viewer`: Nếu trường này = True (người bạn đang xem đang follow bạn), check thêm các case sau:

* `follows_viewer`, nếu bằng False thì hiển thị nút `Follow Back`, bấm vào sẽ Follow.

2. `follows_viewer`: Nếu trường này = null (bạn không follow người bạn đang xem): Hiển thị `Follow`. Bấm vào sẽ Follow

3. `follows_viewer`: Nếu trường này = True (bạn đang follow người bạn đang xem): Hiển thị `Following`. Bấm vào sẽ Unfollow

4. `follows_viewer`: Nếu trường này = 'secret_following' (bạn đang **secret follow** người bạn đang xem): Hiển thị `Secret Following`. Bấm vào sẽ Unfollow


* `Case == null` (Chưa follow): Hiển thị nút Follow. Nếu đè vào nút Follow này trong 1 second sẽ hiển thị ra thêm 1 nút là `Secret Follow`
* `Case == 'follow_requested'` (Request follow): Hiển thị nút Follower Request (Đã gửi yêu cầu follow và đang chờ chấp nhận).
* `Case == 'following'` (Following): Hiển thị nút Following (Người dùng mà request user đang theo dõi).
* `Case == 3` (Secret Following): Hiển thị nút Secret Following màu đen (Người dùng mà request user đang theo dõi bí mật).
* `Case == 'follower'` (Follower): Hiển thị nút Follow Back (Người dùng đang theo dõi request user).