# TTMN
# Puzzle Confession — Interactive 4x4 Sliding Puzzle Web App

**English** | **[Vietnamese below / Tiếng Việt bên dưới]**

A lightweight, single-file static web app (`index.html`, zero external dependencies or backend required) disguised as a classic 4x4 sliding puzzle game. Once the player solves the puzzle, the interface unexpectedly transforms into a pastel-pink confession screen complete with floating hearts, a personal message, a teleporting **"No"** button, and heart-shaped fireworks.

**Live Demo:** `https://ltkcoder.github.io/TTMN/`

---

## Features

- **Convincing Game Disguise:** Clean puzzle UI with **Easy / Medium / Hard** difficulty levels, live timer, move counter, tile number toggle (`1–15`), and tap-to-zoom reference image.
- **Surprise Romantic Reveal:** Completing the final tile triggers a full theme transition to pastel pink with floating hearts and your custom confession letter.
- **Teleporting "Decline" Button:** Every tap leaves a sparkle effect , instantly teleports the button to a new safe random coordinate (never overlapping the "Accept" button), and cycles through playful prompts.
- **"Accept" Celebration:** Launches fullscreen Canvas heart fireworks alongside a Polaroid-style keepsake photo.
- **Mobile & Outdoor 4G Ready:**
  - Built with `100dvh` responsive sizing so it renders cleanly inside Zalo and Messenger in-app browsers.
  - Automatically preloads the keepsake photo on startup so the reveal still works smoothly even on weak 4G or sudden signal drops.
- **Built-in Dev Mode:** Includes a quick-test toolbar to skip straight to the reveal and preview local images before pushing to GitHub.

---

## Project Structure

```text
TTMN/
├── index.html      # All-in-one HTML, CSS, JavaScript, and CONFIG
├── puzzle-image.jpg      # Custom image for the 4x4 puzzle (replace with yours)
├── final-image.jpg      # Keepsake photo revealed on "Accept" (replace with yours)
└── README.md
```

---

## Fork & Personalize

### 1. Clone the repository
Fork this repo or clone it directly to your machine:

```bash
git clone [https://github.com/ltkcoder/TTMN.git](https://github.com/ltkcoder/TTMN.git)
cd TTMN
```

### 2. Replace the images
1. Prepare two `.jpg` or `.png` photos (avoid `.HEIC` files from iPhone as browsers cannot render them).
2. Pick photos with the subject near the center (the board auto-crops to a centered square) and compress them to **200–400 KB** via [TinyPNG](https://tinypng.com/) or [Squoosh](https://squoosh.app/) for fast 4G loading.
3. Place both files in the same folder as `index.html` (e.g., `puzzle-image.jpg` and `final-image.jpg`).

**Note:** GitHub Pages is case-sensitive. Use lowercase filenames without spaces and make sure they match `CONFIG` character-for-character.

### 3. Customize `CONFIG`
Open `index.html` and locate the `CONFIG` object at the top of the `<script>` tag:

| Property | Description | Recommended for Production |
| :--- | :--- | :--- |
| `puzzleImage` | Path to the puzzle image (falls back to built-in artwork if empty) | `"./puzzle-image.jpg"` |
| `couplePhoto` | Path to the Polaroid photo shown after tapping **Accept** | `"./final-image.jpg"` |
| `devMode` | Toggles the bottom test toolbar | Set to **`false`** before sharing |
| **Confession text & titles** | Message lines displayed after solving the puzzle | Customize with your own words |
| **Decline button prompts** | Rotating teasing messages triggered on each teleport | Personalize to match your vibe |
| **Difficulty settings** | Valid shuffle step counts for Easy / Medium / Hard | Keep **Easy** around `5` moves so it stays fun |

### 4. Preview locally
Open `index.html` directly in your browser (or use VS Code **Live Server**). While `devMode: true`, use the bottom toolbar to test custom images and skip straight through the ending animation.

### 5. Deploy for free with GitHub Pages
1. Make sure `devMode` is set to `false` and push your changes to the `main` branch of a **Public** repository.
2. Go to **Settings → Pages** on GitHub.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. Wait 1–2 minutes for deployment to finish, then open `https://<your-username>.github.io/<your-repo>/`.

**Real-world tip:** Turn your GitHub Pages link into a **QR Code** for in-person scanning, or pre-open the tab on your phone beforehand if the spot has weak mobile reception.

---

## Tech Stack

- **HTML5 / CSS3** (Mobile-first responsive layout, CSS animations, Canvas)
- **Vanilla JavaScript** (100% solvable shuffle algorithm, image preloading, Canvas fireworks)
- **GitHub Pages** (Static hosting)

---

## License

Free to fork, customize, and share for personal use. Good luck! 

---

<a id="vietnamese"></a>

## Tiếng Việt — Minigame Ghép Hình Tỏ Tình

[Back to English](#-puzzle-confession--interactive-4x4-sliding-puzzle-web-app)

Một trang web tĩnh gọn nhẹ (chỉ gồm 1 file `gamepuzzle.html`, không cần cài thư viện hay backend) được "ngụy trang" dưới dạng trò chơi xếp hình trượt 4x4. Khi người chơi hoàn thành bức ảnh, giao diện sẽ bất ngờ chuyển sang tông màu hồng lãng mạn kèm lời tỏ tình, nút **Từ chối** biết dịch chuyển tức thời và pháo hoa trái tim.

**Live Demo:** `https://ltkcoder.github.io/TTMN/`

### Tính năng nổi bật

- **Ngụy trang như game thật:** Đầy đủ bộ chọn độ khó (**Dễ / Vừa / Khó**), đồng hồ đếm giờ, đếm số bước đi, bật/tắt số thứ tự (`1–15`) và chạm phóng to ảnh mẫu.
- **Chuyển cảnh bất ngờ:** Ngay khi ghép xong mảnh cuối cùng, toàn bộ giao diện chuyển sang tông hồng pastel cùng hiệu ứng trái tim bay và lời nhắn tỏ tình.
- **Nút "Từ chối" biết Teleport:** Mỗi lần bấm sẽ để lại hiệu ứng lấp lánh , lập tức nhảy sang vị trí ngẫu nhiên mới không đè lên nút **Đồng ý** và đổi câu trêu chọc liên tục.
- **Hiệu ứng khi "Đồng ý":** Bắn pháo hoa trái tim toàn màn hình kèm khung ảnh kỷ niệm dạng Polaroid.
- **Tối ưu cho điện thoại & 4G ngoài trời:**
  - Thiết kế chuẩn `100dvh`, hiển thị gọn đẹp ngay trong trình duyệt tích hợp của Zalo và Messenger.
  - Tự động tải ngầm ảnh kỷ niệm (*preload*) ngay khi mở trang, đảm bảo mượt mà kể cả khi sóng 4G yếu hoặc rớt mạng giữa chừng.
- **Chế độ Dev Mode tích hợp:** Thanh công cụ test nhanh giúp bỏ qua bước giải puzzle và xem thử ảnh từ máy trước khi đẩy lên GitHub.

### Hướng dẫn tải về & cá nhân hóa

1. **Tải mã nguồn:** Bấm **Fork** hoặc chạy `git clone https://github.com/ltkcoder/TTMN.git`.
2. **Thay ảnh:** Chuẩn bị 2 ảnh `.jpg` hoặc `.png` (tránh đuôi `.HEIC`), nén còn khoảng **200–400 KB/ảnh** qua [TinyPNG](https://tinypng.com/) hoặc [Squoosh](https://squoosh.app/), đặt tên chữ thường không dấu (`puzzle-image.jpg`, `couple-image.jpg`) và đặt cùng thư mục với `gamepuzzle.html`.
3. **Sửa nội dung trong `CONFIG`:** Mở `gamepuzzle.html`, tìm `CONFIG` ở đầu thẻ `<script>` để cập nhật đường dẫn ảnh (`puzzle-image`, `final-image`), lời tỏ tình, câu trêu trên nút Từ chối, và **nhớ đổi `devMode: false`** trước khi gửi thật.
4. **Đưa lên GitHub Pages:** Push toàn bộ file lên nhánh `main` của repo **Public**, vào **Settings → Pages**, chọn nhánh `main` và thư mục `/ (root)` rồi bấm **Save**. Chờ 1–2 phút là có link online để gửi hoặc tạo mã QR.

