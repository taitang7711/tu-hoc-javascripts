# 🛠️ Cài Đặt Môi Trường Lập Trình JavaScript

---

## BƯỚC 1: Cài Đặt Node.js

Node.js cho phép chạy JavaScript bên ngoài trình duyệt.

1. Truy cập: https://nodejs.org
2. Tải bản **LTS** (Long Term Support) — ổn định nhất
3. Cài đặt theo wizard (Next → Next → Finish)
4. Kiểm tra cài đặt thành công:

```powershell
node --version    # Ví dụ: v20.11.0
npm --version     # Ví dụ: 10.2.4
```

---

## BƯỚC 2: Cài Đặt VS Code

VS Code là trình soạn thảo code miễn phí, mạnh nhất cho JavaScript.

1. Truy cập: https://code.visualstudio.com
2. Tải và cài đặt phiên bản Windows
3. Mở VS Code → **Extensions** (`Ctrl+Shift+X`)

### Extensions Cần Cài Ngay:

| Extension | Tác dụng |
|-----------|----------|
| **ESLint** | Phát hiện lỗi cú pháp |
| **Prettier** | Tự động format code đẹp |
| **JavaScript (ES6) Snippets** | Gõ tắt nhanh |
| **Live Server** | Xem kết quả trực tiếp trong trình duyệt |
| **Bracket Pair Colorizer** | Tô màu ngoặc đóng/mở |
| **GitHub Copilot** | AI gợi ý code (miễn phí cho sinh viên) |
| **indent-rainbow** | Tô màu indent dễ đọc |

---

## BƯỚC 3: Cài Đặt Git

Git giúp lưu lịch sử code và làm việc nhóm.

1. Truy cập: https://git-scm.com
2. Tải và cài đặt (chọn mặc định là được)
3. Kiểm tra:

```powershell
git --version    # Ví dụ: git version 2.44.0
```

4. Cấu hình ban đầu:

```powershell
git config --global user.name "Tên của bạn"
git config --global user.email "email@example.com"
```

---

## BƯỚC 4: Tạo Tài Khoản GitHub

GitHub lưu trữ code online, miễn phí.

1. Truy cập: https://github.com
2. Đăng ký tài khoản
3. Tạo repository đầu tiên tên `javascript-learning`

---

## BƯỚC 5: Tạo Dự Án Đầu Tiên

```powershell
# Mở PowerShell / Terminal trong VS Code (Ctrl+`)
mkdir javascript-learning
cd javascript-learning
code .              # Mở thư mục trong VS Code
```

Tạo file `index.js`:

```javascript
// File JavaScript đầu tiên của tôi!
console.log("Xin chào thế giới JavaScript!");

const ten = "Nguyễn Văn A";
const nam = 2026;
console.log(`Tôi tên ${ten}, bắt đầu học JS năm ${nam}`);
```

Chạy file:

```powershell
node index.js
```

---

## BƯỚC 6: Môi Trường Browser (Cho DOM/Web)

Không cần cài thêm gì — dùng Chrome DevTools:

1. Mở Google Chrome
2. Nhấn `F12` → tab **Console**
3. Gõ JavaScript trực tiếp và thấy kết quả ngay

Hoặc dùng **CodePen** (online, không cần cài đặt):
- https://codepen.io — thích hợp thực hành HTML + CSS + JS

---

## BƯỚC 7: Môi Trường Thực Hành Online (Không Cần Cài Đặt)

Nếu muốn bắt đầu ngay mà chưa muốn cài:

| Công cụ | Link | Tính năng |
|---------|------|-----------|
| **CodePen** | codepen.io | HTML + CSS + JS |
| **JSFiddle** | jsfiddle.net | Nhanh, đơn giản |
| **StackBlitz** | stackblitz.com | VS Code online |
| **Replit** | replit.com | IDE online đầy đủ |
| **PlayCode** | playcode.io | Chạy JS ngay lập tức |

---

## Kiểm Tra Môi Trường Hoàn Tất

```powershell
node --version    ✓ (v18+ hoặc v20+)
npm --version     ✓
git --version     ✓
code --version    ✓
```

Nếu tất cả có phiên bản → **Sẵn sàng bắt đầu học!** 🎉
