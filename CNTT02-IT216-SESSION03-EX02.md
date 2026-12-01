# User Flow và wireframe mobile cho luồng chọn suất chiếu và đặt chỗ


## 1. PHÂN TÍCH & USER FLOW

* **Điểm rẽ nhánh:**
  * **[R1] Phim T18?** Có ➔ hiện ô xác nhận ≥18 tuổi (chưa tích = khóa nút Tiếp tục) | Không ➔ mở nút.
  * **[R2] Ghế còn trống?** Còn ➔ sang Màn 3 | Mất ➔ về Màn 2, đánh dấu `X` ghế mất, giữ ghế cũ, báo lý do.
  * **[R3] Tổng ghế > 4?** Có (ghế 5) ➔ chặn thêm, báo lỗi giới hạn | Không (1–4) ➔ thêm ghế, cộng tạm tính.
  * **[R4] Ngày thường (T2–T6) + HSSV?** Đúng ➔ giảm 20% giá gốc (`90k -> 72k`) | Sai ➔ tính 100% giá chuẩn.
* **Luồng đi (4 ký hiệu: Oval, Chữ nhật, Thoi, Mũi tên):**
  `(Bắt đầu)` ➔ `[Màn 1: Chọn suất]` ➔ `<R1: Phim T18?>` *(Có: tích xác nhận)* ➔ `[Màn 2: Chọn ghế]` *(Quay lại: giữ suất)* ➔ `<R3: > 4 ghế?>` *(Có: báo lỗi, về Màn 2)* ➔ `[Cập nhật tạm tính & Bấm Tiếp tục]` ➔ `<R2: Ghế trống?>` *(Không: đánh dấu X, giữ ghế cũ, báo lý do, về Màn 2)* ➔ `[Màn 3: Tóm tắt đơn]` *(Quay lại: giữ ghế)* ➔ `<R4: T2–T6 + HSSV?>` *(Đúng: -20% | Sai: 100%)* ➔ `[Bấm Thanh toán]` ➔ `(Sang cổng thanh toán)`.

---

## 2. WIREFRAME MOBILE (THANG XÁM)

* **Thông số chung:** Khung `375px` | Lưới 4 cột (lề `16px`, rãnh `16px`) | Nội dung `343px` | Chữ: H1 `24px`, H2 `20px`, Body `16px`, Caption `12px` | Màu: Nền `#FFFFFF`, Chữ chính `#212121`, Chữ phụ `#595959`, Viền `#757575`, Khóa `#E0E0E0` | Mọi vùng chạm `≥ 48x48px`.
* **Màn 1 (Chọn suất):** Nút `[←]` (`48x48px`) | Tên phim T18 (`H1 24px`) | 3 thẻ suất `[17:00]`, `[19:30]` (`#E0E0E0`), `[21:45]` (`48px`) | Checkbox `[✓] Đủ 18 tuổi` (`48px`, thẻ **`[R1]`**) | Nút đáy `[Tiếp tục]` (`343x48px`, thẻ **`[Heuristic #5]`** — khóa `#E0E0E0` khi chưa tích T18).
* **Màn 2 (Chọn ghế):** Nút `[←]` (`48x48px`, thẻ **`[Heuristic #3]`**) | Lưới 2 hàng x 6 ghế (`48x48px`, cách `8px`, rộng `328px`): Hàng B (`B3, B4 VIP`) & Hàng C | Chú giải (`12px`): `[ ] Trống`, `[■] Chọn`, `[X] Đã bán` | Dòng trạng thái (`16px`, thẻ **`[Heuristic #1]`**): `Đã chọn: 2 ghế | Tạm tính: 195.000đ` | Nút đáy `[Tiếp tục]` (`343x48px`, `#212121`).
  * *Biến thể 2A (`[R2]`):* `B3` thành `[X]`, giữ `[B2*]` + Box báo: *"Ghế B3 vừa có người đặt. Đã giữ ghế B2, mời chọn ghế trống khác."*
  * *Biến thể 2B (`[R3]`):* Box báo: *"Chỉ được chọn tối đa 4 ghế mỗi đơn. Không thể thêm ghế thứ 5."*
* **Màn 3 (Tóm tắt đơn):** Nút `[←]` (`48x48px`, thẻ **`[Heuristic #3]`**) | Suất `T6 19:30`, ghế `B2, B3` | Radio loại vé (`48px`, thẻ **`[R4]`**): `(•) Người lớn` / `( ) HSSV (-20% T2–T6)` | Chi tiết tiền & `Tổng: 195.000đ` (`H1 24px`) | Nút đáy `[Thanh toán]` (`343x48px`, `#212121`).

---

## 3. GHI CHÚ HEURISTIC

* **#1 (Hiển thị trạng thái):** Thanh đếm ghế và tiền tạm tính Màn 2 cập nhật tức thì khi chạm ghế.
* **#3 (Kiểm soát & Tự do):** Nút `Quay lại` (`48x48px`) mọi màn giữ nguyên suất và ghế đã chọn.
* **#5 (Ngăn ngừa lỗi):** Nút `Tiếp tục` Màn 1 khóa mặc định với phim T18 cho đến khi tích xác nhận tuổi.

---

## 4. PROMPT AI (C.R.A.F.T) & MICROCOPY

* **Prompt:** **C:** App đặt vé mobile, dùng 1 tay | **R:** UX Writer | **A:** Viết 3 microcopy tiếng Việt (ghế mất, quá 4 ghế, nút chọn ghế) | **F:** Danh sách + đếm ký tự | **T:** Lịch sự, không đổ lỗi; giới hạn `≤90`, `≤70`, `≤24` ký tự.
* **Kết quả chuẩn:**
  1. *Ghế bị đặt (Max 90):* `Ghế B3 vừa có người đặt. Hệ thống đã giữ ghế B2, mời bạn chọn ghế trống khác.` (**78 ký tự**)
  2. *Giới hạn 4 ghế (Max 70):* `Mỗi đơn chỉ được chọn tối đa 4 ghế. Vui lòng bỏ bớt ghế nếu muốn đổi.` (**70 ký tự**)
  3. *Nhãn nút (Max 24):* `Tiếp tục đặt vé` (**15 ký tự**)
* **Lỗi AI & Sửa:** AI viết câu 1 dài **145 ký tự** (*"Rất tiếc, ghế B3 bạn vừa chọn đã bị khách hàng khác thanh toán trước đó vài giây..."*) ➔ **Sửa:** Bỏ từ thừa, thêm ý giữ ghế cũ để giảm còn **78 ký tự**.

---

## 5. TÍNH TIỀN HAI KỊCH BẢN

* **Kịch bản 1 (T6 19:30, Người lớn, B2 thường + B3 VIP):** `90.000 + (90.000 + 15.000) = 195.000đ`.
* **Kịch bản 2 (CN 09:00, HSSV, C1 + C2 thường):** Cuối tuần không giảm HSSV ➔ `110.000 x 2 = 220.000đ`.

 

## figjam
link: https://www.figma.com/board/FRr6Ag1UjlUWJlP60Cyexg/Untitled?node-id=0-1&t=98NlZUBuBhdrhv2i-1