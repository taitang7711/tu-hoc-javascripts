# 🛠️ Cài Đặt Môi Trường JavaScript Cho Trẻ Em (8–14 tuổi)

> Mục tiêu của tài liệu này: trẻ có thể tự mở công cụ và học được ngay, phụ huynh chỉ hỗ trợ phần cài đặt ban đầu.

---

## 0) Chọn cách học trước khi cài

| Cách học | Phù hợp | Cần cài đặt | Khuyến nghị |
|----------|---------|-------------|-------------|
| **Cách A: Học online** | Trẻ mới bắt đầu, chưa biết gõ lệnh | Không | Bắt đầu tuần 1–2 |
| **Cách B: Học trên máy** | Trẻ đã quen khái niệm cơ bản | Có (VS Code + Node.js) | Từ tuần 3 trở đi |

**Lời khuyên:** Bắt đầu bằng Cách A để trẻ không bị “ngợp”, sau đó chuyển sang Cách B.

---

## 1) Chuẩn bị trước khi bắt đầu (phụ huynh + trẻ)

### Checklist nhanh
- [ ] Máy tính Windows 10/11
- [ ] Internet ổn định
- [ ] Trình duyệt Chrome hoặc Edge
- [ ] 1 email để đăng ký tài khoản học online
- [ ] Phụ huynh ngồi cùng trẻ 15–20 phút ở buổi đầu

### 3 quy tắc an toàn cho trẻ
1. Không tải phần mềm lạ ngoài danh sách tài liệu này
2. Không chia sẻ thông tin cá nhân (số điện thoại, địa chỉ, trường học)
3. Khi thấy thông báo lạ, gọi phụ huynh trước khi bấm

---

## 2) CÁCH A — Không cần cài đặt (tuần 1–2)

### Bước A1: Code.org (20 phút)
1. Vào https://studio.code.org
2. Chọn bài dành cho độ tuổi phù hợp
3. Làm 1–2 bài kéo thả mỗi buổi

### Bước A2: Scratch (20 phút)
1. Vào https://scratch.mit.edu
2. Chọn **Create**
3. Làm hoạt cảnh đơn giản: nhân vật di chuyển + nói 1 câu

### Bước A3: p5.js Editor (20 phút)
1. Vào https://editor.p5js.org
2. Bấm **New Sketch**
3. Chạy ví dụ có sẵn để thấy kết quả trực tiếp trên màn hình

### Kết quả mong đợi sau 2 tuần
- Trẻ hiểu tư duy “ra lệnh cho máy tính”
- Trẻ thấy hứng thú vì có sản phẩm nhìn thấy được
- Trẻ sẵn sàng chuyển qua viết JavaScript thật

---

## 3) CÁCH B — Cài trên máy (tuần 3 trở đi)

## Bước B1: Cài Google Chrome (nếu chưa có)
1. Truy cập: https://www.google.com/chrome
2. Tải và cài đặt mặc định

## Bước B2: Cài VS Code
1. Truy cập: https://code.visualstudio.com
2. Tải bản Windows và cài đặt
3. Mở VS Code, vào **Extensions** (`Ctrl+Shift+X`)

### Extensions thân thiện cho trẻ (cài tối thiểu)

| Extension | Vai trò | Bắt buộc |
|-----------|---------|----------|
| **Prettier** | Tự căn lề, giúp code gọn đẹp | ✅ |
| **Live Server** | Chạy trang web nhanh, thấy kết quả ngay | ✅ |
| **Error Lens** | Hiển thị lỗi rõ ngay trên dòng code | ✅ |
| **JavaScript (ES6) code snippets** | Gợi ý gõ nhanh | ⭕ |
| **indent-rainbow** | Tô màu thụt lề cho dễ đọc | ⭕ |

> Gợi ý: với trẻ em, cài ít extension để tránh rối.

## Bước B3: Cài Node.js
Node.js giúp chạy file JavaScript trên máy.

1. Truy cập: https://nodejs.org
2. Tải bản **LTS**
3. Cài đặt mặc định (Next → Next → Finish)
4. Mở PowerShell và kiểm tra:

```powershell
node --version
npm --version
```

## Bước B4: Tạo thư mục học đầu tiên

```powershell
mkdir Hoc-JS-Tre-Em
cd Hoc-JS-Tre-Em
code .
```

Trong VS Code, tạo file `hello.js`:

```javascript
console.log("Xin chào JavaScript!");
console.log("Hôm nay mình học 20 phút.");
```

Chạy file:

```powershell
node hello.js
```

## Bước B5: Dùng trình duyệt để thử lệnh nhanh
1. Mở Chrome
2. Nhấn `F12`
3. Vào tab **Console**
4. Gõ `2 + 3` rồi Enter để thấy kết quả

---

## 4) Lỗi thường gặp (trẻ em hay gặp nhất)

### Lỗi 1: `'node' is not recognized`
- Cách xử lý: đóng và mở lại PowerShell/VS Code rồi thử lại
- Nếu vẫn lỗi: phụ huynh gỡ và cài lại Node.js bản LTS

### Lỗi 2: Chạy sai tên file
- Ví dụ file là `hello.js` nhưng gõ `node helo.js`
- Cách xử lý: nhìn kỹ tên file bên trái VS Code rồi gõ đúng

### Lỗi 3: Không thấy nút Go Live
- Cách xử lý: kiểm tra đã cài extension **Live Server** chưa

---

## 5) Quy trình 1 buổi học cho trẻ (20–30 phút)

1. **Khởi động (3 phút):** mở đúng thư mục bài học
2. **Học mới (10 phút):** 1 khái niệm nhỏ (biến, if, vòng lặp)
3. **Thực hành (10 phút):** làm 1 bài mini
4. **Tổng kết (5 phút):** ghi “hôm nay mình học được gì”

---

## 6) Vai trò phụ huynh mỗi tuần

- Tuần 1–2: hỗ trợ đăng ký tài khoản học online
- Tuần 3: hỗ trợ cài VS Code + Node.js
- Mỗi tuần 1 lần: kiểm tra thư mục học có bài mới không
- Nhắc trẻ “tự làm trước 10 phút, rồi mới hỏi AI”

---

## 7) Khi nào nâng cấp thêm công cụ?

| Mốc học | Có thể thêm |
|--------|--------------|
| Sau 4 tuần | GitHub để lưu bài tập |
| Sau 8 tuần | Replit/CodePen để làm mini project |
| Sau 12 tuần | Git cơ bản + dự án nhóm nhỏ |

Không cần cài quá nhiều ngay từ đầu. Trẻ học tốt nhất khi công cụ đơn giản và kết quả nhìn thấy nhanh.
