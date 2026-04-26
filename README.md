# 🎮 Pacman Game (CatWomen) - 2D Java Game

Đây là một tựa game 2D kinh điển Pacman được viết hoàn toàn bằng **Java**, kết hợp thêm các tính năng hiện đại như chế độ nhiều người chơi (2-Player), tích hợp thuật toán tìm đường (A*), và hệ thống âm thanh, hình ảnh được đầu tư kỹ lưỡng mang chủ đề CatWomen.

## ✨ Các tính năng nổi bật
- **Chế độ chơi đa dạng:**
  - **Single Player:** Người chơi điều khiển nhân vật chính chống lại các Ghost AI thông minh (sử dụng thuật toán A*).
  - **2-Player Mode:** Hỗ trợ 2 người chơi trên cùng một bàn phím. Một người đóng vai Cat (người chơi chính) và người kia điều khiển Ghost.
- **Hệ thống cấp độ (Maps & Levels):** Hỗ trợ nạp bản đồ động từ file, với nhiều màn chơi đa dạng, thử thách tăng dần.
- **Đồ họa và Âm thanh:** Sử dụng `Graphics2D` cho hình ảnh sắc nét, tích hợp hệ thống âm thanh, nhạc nền, và hiệu ứng sfx cho các hành động (ăn điểm, ăn sức mạnh, va chạm...).
- **Menu trực quan:** Giao diện đẹp mắt với màn hình chờ (Title Screen), Settings, chọn Map và Pause game.

---

## 🛠 Yêu cầu hệ thống (Prerequisites)
- **Java Development Kit (JDK):** Yêu cầu phiên bản JDK 8 trở lên (khuyến nghị JDK 11 hoặc 17).
- Một IDE hỗ trợ Java (khuyến nghị **IntelliJ IDEA**, hoặc có thể dùng Eclipse, VS Code).

---

## 🚀 Hướng dẫn tải và cài đặt

**Bước 1: Tải mã nguồn về máy**
Bạn có thể clone repository này thông qua Git hoặc tải trực tiếp file `.zip`.
```bash
git clone https://github.com/Nta30/PacmanGame.git
# Hoặc tải file ZIP và giải nén vào một thư mục
```

**Bước 2: Mở dự án trong IDE (Khuyến nghị IntelliJ IDEA)**
1. Mở IntelliJ IDEA.
2. Chọn **File -> Open...**
3. Tìm đến thư mục `2DGame` vừa tải về và chọn `OK`.
4. Nếu IDE hỏi có muốn thiết lập SDK (JDK) cho project hay không, hãy chọn phiên bản JDK có sẵn trên máy của bạn (Ví dụ: Java 17).
5. Đợi IDE index các file của dự án.

---

## 🎮 Hướng dẫn chạy game

### Cách 1: Chạy trực tiếp từ IntelliJ IDEA (Dễ nhất)
1. Trong cửa sổ **Project Explorer** ở bên trái, mở thư mục theo đường dẫn:
   `src/main/Main.java`
2. Nhấn chuột phải vào file `Main.java`.
3. Chọn **Run 'Main.main()'** (hoặc nhấn tổ hợp phím tắt `Shift + F10`).
4. Cửa sổ game sẽ hiện lên và bạn có thể bắt đầu trải nghiệm!

### Cách 2: Chạy thông qua Command Line (Terminal/CMD)
Nếu bạn không muốn dùng IDE, bạn có thể biên dịch và chạy bằng terminal.
1. Mở Terminal / Command Prompt và di chuyển đến thư mục của project:
```bash
cd D:\2DGame
```
2. Biên dịch toàn bộ mã nguồn Java:
```bash
javac -d out/production/2DGame/ -sourcepath src src/main/Main.java
```
*(Nếu bạn muốn bao gồm luôn cả thư mục res, hãy nhớ cấu hình đường dẫn tài nguyên)*

3. Chạy file Main:
```bash
java -cp out/production/2DGame/ main.Main
```
*(Lưu ý: Game sử dụng các file hình ảnh và âm thanh trong thư mục `res/`, đảm bảo khi chạy command line thư mục này nằm đúng đường dẫn để game có thể load asset)*

---

## 🕹 Phím tắt và Cách điều khiển (Controls)

**Trong Menu (Title Screen / Settings):**
- **W / S** hoặc **Mũi tên Lên / Xuống:** Di chuyển giữa các lựa chọn.
- **Enter:** Chọn/Xác nhận.

**Trong Game:**

| Người chơi | Phím di chuyển | Hành động |
| :--- | :--- | :--- |
| **Player 1 (Cat)** | `Mũi tên Lên`, `Xuống`, `Trái`, `Phải` | Điều khiển nhân vật chính (Ăn điểm, chạy trốn) |
| **Player 2 (Ghost)**| `W`, `A`, `S`, `D` | Điều khiển Ghost săn tìm Player 1 (chỉ trong chế độ 2-Player) |
| **Hệ thống** | `P` | Tạm dừng trò chơi (Pause) |
| **Hệ thống** | `ESC` | Quay lại Menu / Cài đặt |

---

## 📁 Cấu trúc thư mục dự án
- `src/main/`: Chứa các class cốt lõi của game (GamePanel, Main, KeyHandler, UI, Sound).
- `src/entity/`: Chứa định nghĩa các thực thể trong game (Entity, Player).
- `src/ghost/`: Chứa các loại Ghost và thuật toán AI (A* Pathfinding).
- `src/tile/`: Chứa cấu trúc Map, Tile và trình quản lý vẽ nền.
- `res/`: Chứa toàn bộ tài nguyên (assets) của game như:
  - Hình ảnh (`res/player/`, `res/ghost/`, `res/map/`, `res/UI/`).
  - Âm thanh (`res/sound/`).

---

## 👨‍💻 Tác giả
Dự án này được phát triển như một báo cáo / bài tập lớn về lập trình Java và cấu trúc dữ liệu đồ họa 2D. 
Chúc bạn chơi game vui vẻ! 🎉
