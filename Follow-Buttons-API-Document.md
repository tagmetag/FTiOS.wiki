## Cách hiển thị nút Follow trên screen `User Profile`:

1. Nếu trường `editable === true`, Nút `Follow` bị ẩn đi, thay vào đó là nút `Edit Profile`
2. Nếu trường `editable === false`, hiển thị theo 2 field `followed_by_viewer` và `follows_viewer`.

Trong đó:

* `followed_by_viewer`: Check xem người bạn đang view có theo dõi bạn hay chưa
* `follows_viewer`: Check bạn đã theo dõi người bạn đang view hay không. Nếu có thì theo dõi theo kiểu gì

## Có các case sau:

**IF** Case **`followed_by_viewer = 0` và `follows_viewer = 2`** (người bạn đang xem đang follow bạn và bạn chưa follow họ), thì hiển thị nút `Follow Back`, bấm vào sẽ Follow.

**ELSE** Hiển thị theo `follows_viewer` theo `SWITCH CASE` như sau:

* case `0` (bạn đang follow người bạn đang xem): Hiển thị `Following`. Bấm vào sẽ Unfollow

* case `1` (bạn đang **secret follow** người bạn đang xem): Hiển thị `Secret Following`. Bấm vào sẽ Unfollow

* default Hiển thị `Follow`. Bấm vào sẽ Follow

## API Documentation:

### Follow

POST `/api/v1/users/${username}/follow/`

### Secret Follow

POST `/api/v1/users/${username}/secret_follow/`

### UnFollow

POST `/api/v1/users/${username}/unfollow/`