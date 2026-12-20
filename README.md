# Mini Games Studio

Repository này chứa các game HTML tĩnh. Mỗi game được deploy thành một Cloudflare Pages project riêng, cùng kết nối đến một Git repository.

| Game | Thư mục output | Cloudflare Pages project |
|---|---|---|
| 2048 | `games/number-merge` | `mini-games-studio-2048` |
| Bubble Words | `games/bubble-words` | `mini-games-studio-bubble-words` |
| Melon Merge | `games/melon-merge` | `mini-games-studio-melon-merge` |
| Sweet Fruit Garden | `games/sweet-fruit-garden` | `mini-games-studio-sweet-fruit-garden` |
| Animal Connect | `games/animal-connect` | `mini-games-studio-animal-connect` |

Trang chủ `index.html` ở thư mục gốc không thuộc các game project này.

## 1. Đẩy repository lên GitHub

Cloudflare Pages cần một repository GitHub/GitLab đã có commit. Repository hiện chưa có commit hoặc remote, vì vậy:

1. Tạo một repository trên GitHub (có thể để trống, không tạo README/license trùng lặp).
2. Tại thư mục repository này, commit các file và đẩy nhánh `master` lên GitHub (thay URL mẫu bằng URL repository của bạn):

   ```powershell
   git add -A
   git commit -m "Initial commit"
   git remote add origin https://github.com/<USERNAME>/<REPOSITORY>.git
   git push -u origin master
   ```

   Nếu dùng tên nhánh khác, hãy đẩy nhánh đó và chọn đúng tên làm production branch ở bước tiếp theo.

## 2. Tạo Pages project đầu tiên

1. Mở [Cloudflare Dashboard](https://dash.cloudflare.com/) và chọn **Workers & Pages**.
2. Chọn **Create application** → **Pages** → **Connect to Git** (tên nút có thể thay đổi theo giao diện Dashboard).
3. Kết nối GitHub, cấp quyền cho repository vừa đẩy lên, sau đó chọn repository đó.
4. Đặt **Project name** theo bảng mapping bên dưới.
5. Trong build settings, chọn:
   - **Production branch**: `master` (hoặc nhánh bạn đã đẩy lên).
   - **Framework preset**: `None` / `No framework`.
   - **Root directory**: để mặc định, không điền.
   - **Build command**: để trống.
   - **Build output directory**: nhập đúng thư mục game trong bảng mapping (ví dụ `games/game-2048`).
6. Nhấn **Save and Deploy**. Khi deployment thành công, mở URL `https://<project-name>.pages.dev` và kiểm tra game.

## 3. Tạo các project còn lại

Lặp lại bước 2 bốn lần, vẫn chọn cùng GitHub repository và production branch. Mỗi lần thay **Project name** và **Build output directory** theo bảng:

| Project name | Build output directory |
|---|---|
| `mini-games-studio-bubble-words` | `games/bubble-words` |
| `mini-games-studio-melon-merge` | `games/melon-merge` |
| `mini-games-studio-sweet-fruit-garden` | `games/sweet-fruit-garden` |
| `mini-games-studio-animal-connect` | `games/animal-connect` |

Project 2048 đã tạo ở bước 2 với output `games/number-merge`.

## Cập nhật game sau này

Sau khi đẩy commit mới lên production branch, Cloudflare Pages sẽ tự động build và deploy lại các project đã kết nối. Các project này có thể cũng build lại khi commit thay đổi game khác trong cùng repository.

## Chạy local (tùy chọn)

```powershell
npm install
npm run dev:bubble-words
npm run dev:melon-merge
npm run dev:sweet-fruit-garden
npm run dev:animal-connect
```

Có thể deploy thủ công bằng Wrangler thay vì Git integration:

```powershell
npm run deploy:bubble-words
npm run deploy:melon-merge
npm run deploy:sweet-fruit-garden
npm run deploy:animal-connect
```
