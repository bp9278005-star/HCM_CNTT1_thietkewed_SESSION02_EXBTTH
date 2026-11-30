# BÀI TẬP THỰC HÀNH TYPOGRAPHY: HÓA ĐƠN CHUYẾN ĐI
**Tên file FigJam quy định:** `[Tên Lớp]_IT103_Session02_Ex08`

---

## PHẦN 1: KHU VỰC REPORT (NỘI DUNG VIẾT)

### Bước 1: Gán tầng chữ và tính toán Line-height

#### 1. Hệ thống font chữ sử dụng
* **Font chính (Sans-serif - Tiêu đề & Nội dung):** `Inter` (Hỗ trợ tốt dấu tiếng Việt, dễ đọc ở kích thước nhỏ 12px, các con số thẳng hàng).
* **Font định danh (Monospace - Biển số & Mã chuyến):** `JetBrains Mono` (Phân biệt rõ số `0` có gạch chéo/chấm ở giữa với chữ `O`, số `1` với chữ `I`).

#### 2. Bảng tính toán Line-height chuẩn cho 5 tầng
*Quy tắc: H1, H2, H3 nhân hệ số $1,2 - 1,35$; Body, Caption nhân hệ số $1,4 - 1,6$ (làm tròn số nguyên px).*

* **H1 ($32\text{px}$):** $32 \times 1,25 = 40\text{px}$ *(Hệ số $1,25$ - nằm trong khoảng $1,2 - 1,35$)*
* **H2 ($24\text{px}$):** $24 \times 1,25 = 30\text{px}$ *(Hệ số $1,25$ - nằm trong khoảng $1,2 - 1,35$)*
* **H3 ($20\text{px}$):** $20 \times 1,30 = 26\text{px}$ *(Hệ số $1,30$ - nằm trong khoảng $1,2 - 1,35$)*
* **Body ($16\text{px}$):** $16 \times 1,50 = 24\text{px}$ *(Hệ số $1,50$ - nằm trong khoảng $1,4 - 1,6$)*
* **Caption ($12\text{px}$):** $12 \times 1,50 = 18\text{px}$ *(Hệ số $1,50$ - nằm trong khoảng $1,4 - 1,6$)*

#### 3. Gán 8 nội dung bắt buộc vào các tầng chữ (8 dòng)
1. **Tổng thanh toán (`68.400đ`):** Gán tầng **H1** ($32\text{px}$ / Line-height: $40\text{px}$ — Phép tính: $32 \times 1,25 = 40\text{px}$).
2. **Biển số xe (`30K-108.01`):** Gán tầng **H2** ($24\text{px}$ / Line-height: $30\text{px}$ — Phép tính: $24 \times 1,25 = 30\text{px}$).
3. **Tên tài xế (`Lê Quang Minh`):** Gán tầng **H3** ($20\text{px}$ / Line-height: $26\text{px}$ — Phép tính: $20 \times 1,30 = 26\text{px}$).
4. **Lộ trình (`85 Hàng Nón đến Sân bay Nội Bài`):** Gán tầng **Body** ($16\text{px}$ / Line-height: $24\text{px}$ — Phép tính: $16 \times 1,50 = 24\text{px}$).
5. **Dòng cước (`Cước 12 km: 57.000đ`):** Gán tầng **Body** ($16\text{px}$ / Line-height: $24\text{px}$ — Phép tính: $16 \times 1,50 = 24\text{px}$).
6. **Dòng phụ phí (`Phụ phí giờ cao điểm x1.2: +11.400đ`):** Gán tầng **Body** ($16\text{px}$ / Line-height: $24\text{px}$ — Phép tính: $16 \times 1,50 = 24\text{px}$).
7. **Mã chuyến (`GR-20108K`):** Gán tầng **Caption** ($12\text{px}$ / Line-height: $18\text{px}$ — Phép tính: $12 \times 1,50 = 18\text{px}$). *(Ghi chú: Có thể đẩy lên Body $16\text{px}$ nếu muốn tăng độ nhận diện mã đối chiếu).*
8. **Ghi chú (`Hóa đơn điện tử đã gửi về email của bạn`):** Gán tầng **Caption** ($12\text{px}$ / Line-height: $18\text{px}$ — Phép tính: $12 \times 1,50 = 18\text{px}$).

---

### Bước 3: Kiểm tra mã định danh (Monospace)
* **Font sử dụng:** `JetBrains Mono` (hoặc `Roboto Mono` / `Source Code Pro` trên FigJam).
* **Phân tích chuỗi mã chuyến `GR-20108K`:**
  * Danh sách các ký tự dễ gây nhầm lẫn cần kiểm tra: `0` (số không), `O` (chữ O hoa), `1` (số một), `I` (chữ I hoa).
  * Trong mã `GR-20108K` có xuất hiện:
    * **2 ký tự số `0`** (ở vị trí thứ 5 và thứ 7).
    * **1 ký tự số `1`** (ở vị trí thứ 4).
    * Không có chữ `O` và chữ `I`.
  * **Kết luận:** Tổng cộng có **3 ký tự dễ nhầm lẫn** trong mã chuyến `GR-20108K` (gồm một số `1` và hai số `0`). Việc dùng font Monospace giúp số `0` có dấu gạch chéo/chấm tâm và số `1` có chân đế rõ ràng, giúp Quỳnh đối chiếu chính xác tuyệt đối.

---

### Bước 4: Áp dụng thực tế vào ứng dụng hay dùng
**Mình đã áp dụng ở đâu:**
* Mình áp dụng cấu trúc phân tầng chữ này cho màn hình **Chi tiết đơn hàng (Hóa đơn giao đồ ăn)** trên ứng dụng **ShopeeFood** (tự vẽ lại wireframe đơn giản, không sử dụng logo hay hình ảnh bản quyền).
* Cách chia tầng giúp tách biệt rõ tổng số tiền cần thanh toán ở trên cùng, mã đơn hàng bằng font đơn cách để dễ đọc cho shipper, và danh sách món ăn cùng phí vận chuyển được gióng thẳng hàng hai bên.

**Bảng gán 4 nội dung thật vào 4 tầng chữ:**
1. **Tổng thanh toán (`145.000đ`):** Tầng **H1** — Size: $32\text{px}$, Weight: Bold, Line-height: $40\text{px}$ ($32 \times 1,25$).
2. **Trạng thái đơn hàng (`Giao hàng thành công`):** Tầng **H3** — Size: $20\text{px}$, Weight: SemiBold, Line-height: $26\text{px}$ ($20 \times 1,30$).
3. **Tên món & Giá (`Trà sữa trân châu đường đen` — `55.000đ`):** Tầng **Body** — Size: $16\text{px}$, Weight: Regular, Line-height: $24\text{px}$ ($16 \times 1,50$).
4. **Mã đơn hàng (`#SF-901204`):** Tầng **Caption** — Size: $12\text{px}$, Weight: Medium (Font Monospace), Line-height: $18\text{px}$ ($12 \times 1,50$).

---

## PHẦN 2: HƯỚNG DẪN DỰNG KHU VỰC DESIGN TRÊN FIGJAM

Để đạt điểm tối đa phần thực hành trên FigJam, bạn hãy tạo một Section tên là **Design** và dựng theo đúng thông số sau:

### 1. Thiết lập khung màn hình & Lưới (Grid)
* **Khung màn hình (Frame):** Vẽ hình chữ nhật kích thước chuẩn **$375\text{px} \times 812\text{px}$**, nền màu trắng `#FFFFFF` hoặc xám rất nhạt `#F8FAFC`.
* **Lưới cột (Layout Grid):** Vẽ 4 dải hình chữ nhật mờ (màu đỏ/hồng nhạt, Opacity $10\%$) đặt dọc theo khung với thông số:
  * **Lề trái/phải (Margin):** $16\text{px}$ mỗi bên.
  * **Khoảng cách giữa các cột (Gutter):** $12\text{px}$.
  * **Độ rộng mỗi cột (Column width):** $(375 - 16 \times 2 - 12 \times 3) \div 4 = 76.75\text{px}$.

### 2. Bố cục 8 thành phần bên trong khung $375 \times 812$ (Từ trên xuống dưới)

| Thứ tự | Thành phần | Nội dung hiển thị trên màn hình | Quy tắc căn lề & Cắt chữ | Ghi chú thông số đặt cạnh khối (Annotation) |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Header & Mã chuyến** | `Hóa đơn chuyến đi`<br>`GR-20108K` | Căn trái (lề $16\text{px}$). Mã chuyến dùng font Monospace. | Font: `JetBrains Mono` \| Size: $12\text{px}$ \| Weight: Medium \| LH: $18\text{px}$ \| Color: `#64748B` |
| **2** | **Tổng thanh toán** | Nhãn: `Tổng thanh toán`<br>Giá trị: **`68.400đ`** | Nổi bật nhất màn hình (có thể đặt trong thẻ Card màu nhạt `#F0FDF4`). | Font: `Inter` \| Size: $32\text{px}$ \| Weight: Bold ($700$) \| LH: $40\text{px}$ \| Color: `#16A34A` |
| **3** | **Tài xế & Biển số** | Biển số: **`30K-108.01`**<br>Tài xế: **`Lê Quang Minh`** | Căn trái, đặt chung khối thông tin phương tiện. | **Biển số:** `JetBrains Mono` \| $24\text{px}$ \| Bold \| LH: $30\text{px}$ \| `#0F172A`<br>**Tài xế:** `Inter` \| $20\text{px}$ \| SemiBold \| LH: $26\text{px}$ \| `#1E293B` |
| **4** | **Lộ trình** | `85 Hàng Nón đến Sân bay Nội Bài` | Căn trái. Quy tắc: Tối đa 2 dòng, nếu dài hơn cắt bằng `...` | Font: `Inter` \| Size: $16\text{px}$ \| Weight: Medium \| LH: $24\text{px}$ \| Color: `#334155` |
| **5** | **Dòng cước** | Trái: `Cước 12 km`<br>Phải: `57.000đ` | **Bắt buộc:** Tên căn trái ($16\text{px}$), số tiền căn phải ($16\text{px}$) trên cùng 1 hàng ngang (1 dòng). | Font: `Inter` \| Size: $16\text{px}$ \| Weight: Regular \| LH: $24\text{px}$ \| Color: `#334155` |
| **6** | **Dòng phụ phí** | Trái: `Phụ phí giờ cao điểm x1.2`<br>Phải: `+11.400đ` | **Bắt buộc:** Tên căn trái ($16\text{px}$), số tiền căn phải ($16\text{px}$) trên cùng 1 hàng ngang (1 dòng). | Font: `Inter` \| Size: $16\text{px}$ \| Weight: Regular \| LH: $24\text{px}$ \| Color: `#D97706` |
| **7** | **Dòng tổng kết** | Trái: `Tổng thanh toán`<br>Phải: `68.400đ` | Gióng thẳng hàng lề phải với `57.000đ` và `+11.400đ` phía trên. | Font: `Inter` \| Size: $16\text{px}$ \| Weight: Bold \| LH: $24\text{px}$ \| Color: `#0F172A` |
| **8** | **Ghi chú cuối** | `Hóa đơn điện tử đã gửi về email của bạn` | Căn trái/giữa ở đáy hóa đơn. Tối đa 2 dòng, dài hơn cắt `...` | Font: `Inter` \| Size: $12\text{px}$ \| Weight: Regular \| LH: $18\text{px}$ \| Color: `#64748B` |

### 3. Mẹo nhỏ khi thao tác trên FigJam để không bị trừ điểm
* **Ghi chú thông số (Callout):** Vì FigJam không cho chỉnh chi tiết `line-height`, hãy dùng công cụ **Sticky Note** hoặc **Text** nối đường kẻ (Connector) chỉ vào từng dòng chữ trên màn hình và dán đúng nội dung ở cột *"Ghi chú thông số"* phía trên.
* **Kiểm tra gióng hàng tiền:** Kẻ một đường thẳng dọc (Line màu xanh/đỏ mảnh) sát lề phải của cột 4 (cách mép phải khung $16\text{px}$) để chứng minh ba con số `57.000đ`, `+11.400đ`, và `68.400đ` thẳng hàng tuyệt đối ở ký tự `đ`.
* **Dựng thêm màn hình Bước 4:** Tạo thêm một khung hình chữ nhật $375 \times 812$ thứ hai nằm bên cạnh khung Hóa đơn chuyến đi để dựng 4 nội dung của ứng dụng bạn hay dùng (ví dụ ShopeeFood) kèm các ghi chú thông số tương tự.