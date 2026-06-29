# BÁO CÁO VÍ DỤ MINH HỌA THỰC TẾ: TÍNH THỜI GIAN VÀ CHI PHÍ MRP

Báo cáo này cụ thể hóa các thuật toán tính toán giờ công, lập lịch dự kiến và tính chi phí sản xuất trong module **Manufacturing (MRP)** thông qua các ví dụ bằng số liệu thực tế dựa trên logic mã nguồn.

---

## 1. VÍ DỤ 1: GHI NHẬN THỜI GIAN THỰC TẾ (TIME TRACKING LOGIC)

Giả sử Lệnh công đoạn **WO-001** (công đoạn *Cắt tấm*) có thời gian dự kiến (`duration_expected`) là **180 phút**. 

Công nhân Nguyễn Văn A thực hiện bấm nút trên phần mềm Perfex CRM qua các phiên làm việc như sau:

### Kịch bản bấm giờ thực tế:
1. **Phiên 1 (Buổi sáng):**
   * **08:30:00 (28/06/2026):** Công nhân nhấn nút **"Start Working"**.
     * Hệ thống tạo bản ghi trong bảng `tblmrp_work_order_time_trackings`:
       * `from_date` = `"2026-06-28 08:30:00"`
       * `to_date` = `NULL`
       * `duration` = `0`
       * `staff_id` = `12` (ID của Nguyễn Văn A)
   * **11:30:00 (28/06/2026):** Công nhân nhấn nút **"Pause"** để nghỉ trưa.
     * Hệ thống gọi hàm `update_time_tracking` để tính khoảng thời gian của phiên 1:
       $$\text{duration}_1 = \frac{|\text{strtotime}(\text{"2026-06-28 11:30:00"}) - \text{strtotime}(\text{"2026-06-28 08:30:00"})|}{60} = \frac{10.800 \text{ giây}}{60} = 180 \text{ phút}$$
     * Cập nhật bản ghi phiên 1: `to_date` = `"2026-06-28 11:30:00"`, `duration` = `180.00`.

2. **Phiên 2 (Buổi chiều):**
   * **13:30:00 (28/06/2026):** Công nhân nhấn nút **"Resume/Start Working"** tiếp tục công việc.
     * Hệ thống tạo bản ghi tiếp theo: `from_date` = `"2026-06-28 13:30:00"`, `to_date` = `NULL`, `duration` = `0`.
   * **15:30:00 (28/06/2026):** Công nhân nhấn nút **"Mark as Done"** (Hoàn thành công đoạn).
     * Hệ thống cập nhật phiên 2:
       $$\text{duration}_2 = \frac{|\text{strtotime}(\text{"2026-06-28 15:30:00"}) - \text{strtotime}(\text{"2026-06-28 13:30:00"})|}{60} = \frac{7.200 \text{ giây}}{60} = 120 \text{ phút}$$
     * Cập nhật bản ghi phiên 2: `to_date` = `"2026-06-28 15:30:00"`, `duration` = `120.00`.

### Cập nhật tổng thời gian thực tế:
Khi nhấn Hoàn thành, hệ thống chạy hàm `get_total_duration(WO-001)`:
$$\text{real\_duration} = \sum (\text{duration}) = 180 + 120 = 300 \text{ phút (tương đương 5 giờ)}$$
Hệ thống lưu giá trị `300` vào cột `real_duration` trong bảng `tblmrp_work_orders` cho dòng WO-001.

---

## 2. VÍ DỤ 2: LẬP LỊCH THỜI GIAN DỰ KIẾN (SCHEDULING LOGIC)

Giả sử công đoạn **WO-002** (*Lắp ráp khung*) được lên lịch thực hiện tại Nơi làm việc **Work Center X** (WC-001).
* **Thời gian định mức dự kiến (`duration_expected`):** **500 phút**.
* **Thời điểm bắt đầu dự kiến (`date_planned_start`):** **09:00:00 Thứ Hai (29/06/2026)**.

### Cấu hình lịch làm việc của Work Center X (từ cơ sở dữ liệu):
* **Ngày làm việc:** Thứ Hai đến Thứ Sáu.
* **Ca làm việc trong ngày:**
  * **Ca sáng (Morning Period):** `08:00` đến `12:00` (4 giờ $\to$ 240 phút).
  * **Ca chiều (Afternoon Period):** `13:00` đến `17:00` (4 giờ $\to$ 240 phút).
  * *Nghỉ trưa (Không làm việc): `12:00` đến `13:00` (60 phút).*

### Cách thuật toán đệ quy phân bổ 500 phút:

```mermaid
gantt
    title Phân bổ thời gian thực hiện WO-002 (500 phút)
    dateFormat  YYYY-MM-DD HH:mm
    axisFormat %H:%M
    
    section Thứ Hai (29/06)
    Ca Sáng (Bắt đầu từ 09:00) :active, day1_am, 2026-06-29 09:00, 2026-06-29 12:00
    Nghỉ Trưa (12:00 - 13:00) :crit, break, 2026-06-29 12:00, 2026-06-29 13:00
    Ca Chiều (13:00 - 17:00) :active, day1_pm, 2026-06-29 13:00, 2026-06-29 17:00
    
    section Thứ Ba (30/06)
    Hoàn thành nốt (08:00 - 09:20) :active, day2_am, 2026-06-30 08:00, 2026-06-30 09:20
```

1. **Phân bổ vào Ca sáng ngày Thứ Hai (29/06):**
   * Thời gian bắt đầu: `2026-06-29 09:00:00`.
   * Thời gian làm việc còn lại trong ca sáng: `12:00:00 - 09:00:00 = 180 phút`.
   * Trừ bớt vào thời gian cần phân bổ: $500 - 180 = 320$ phút còn lại.
   * Con trỏ thời gian nhảy tới điểm cuối ca sáng: `2026-06-29 12:00:00`.

2. **Bỏ qua giờ nghỉ trưa:**
   * Vì `12:00:00` là điểm cuối ca sáng, thuật toán chuyển sang đầu ca chiều là `2026-06-29 13:00:00`.

3. **Phân bổ vào Ca chiều ngày Thứ Hai (29/06):**
   * Thời gian bắt đầu: `2026-06-29 13:00:00`.
   * Thời gian làm việc trong ca chiều: `17:00:00 - 13:00:00 = 240 phút`.
   * Trừ bớt vào thời gian cần phân bổ: $320 - 240 = 80$ phút còn lại.
   * Con trỏ thời gian nhảy tới điểm cuối ca chiều: `2026-06-29 17:00:00`.

4. **Chuyển sang ngày tiếp theo (Thứ Ba 30/06):**
   * Thời gian kết thúc ca chiều cũng là hết ngày làm việc của Thứ Hai. Con trỏ thời gian tự động dịch chuyển qua ngày hôm sau và lấy mốc bắt đầu ca sáng Thứ Ba: `2026-06-30 08:00:00`.

5. **Phân bổ lượng thời gian còn lại (80 phút):**
   * Thời gian bắt đầu: `2026-06-30 08:00:00`.
   * Vì $80 \text{ phút} \le 240 \text{ phút}$ (thời lượng ca sáng Thứ Ba), hệ thống phân bổ toàn bộ 80 phút này.
   * Thời gian kết thúc thực tế: `2026-06-30 08:00:00 + 80 phút = 2026-06-30 09:20:00`.
   * Thời gian cần phân bổ còn lại: `0`. Kết thúc thuật toán.

### Kết quả lập lịch lưu vào bảng `tblmrp_work_orders`:
* `date_planned_start`: `"2026-06-29 09:00:00"`
* `date_planned_finished`: `"2026-06-30 09:20:00"`

---

## 3. VÍ DỤ 3: TÍNH TOÁN CHI PHÍ LỆNH SẢN XUẤT (COSTING LOGIC)

Giả sử cần tính chi phí cho Lệnh sản xuất **MO-005** sản xuất **100 chiếc Ghế gỗ tựa**.

### A. Dữ liệu đầu vào:
1. **Giá vốn nguyên vật liệu đầu vào (lấy từ `tblitems`):**
   * Gỗ tấm: Cần 2 tấm/chiếc ghế. Đơn giá mua (`purchase_price`): **150.000 VNĐ / tấm**.
   * Đinh vít: Cần 20 cái/chiếc ghế. Đơn giá mua (`purchase_price`): **500 VNĐ / cái**.
2. **Chi phí tại Nơi làm việc (Work Centers):**
   * **Work Center 1 (Khu Cắt gỗ):** Chi phí vận hành máy (`costs_hour`): **50.000 VNĐ / giờ**.
   * **Work Center 2 (Khu Lắp ráp):** Chi phí vận hành máy (`costs_hour`): **30.000 VNĐ / giờ**.
3. **Đơn giá giờ công nhân viên (`cost_hour` cấu hình trong Option hệ thống):**
   * Cấu hình hệ thống: **40.000 VNĐ / giờ**.

---

### B. Tiến trình sản xuất thực tế:
Lệnh sản xuất hoàn thành với các số liệu thực tế được ghi nhận:
* **Tiêu hao nguyên vật liệu thực tế:**
  * Gỗ tấm: Đã tiêu thụ thực tế $100 \text{ ghế} \times 2 \text{ tấm} = 200$ tấm.
  * Đinh vít: Đã tiêu thụ thực tế $100 \text{ ghế} \times 20 \text{ cái} = 2.000$ cái.
* **Thời gian ghi nhận tại các Lệnh công đoạn (Work Orders):**
  * **WO-001 (Cắt gỗ tại Work Center 1):** Tổng `real_duration` = **300 phút** (5.0 giờ).
  * **WO-002 (Lắp ráp tại Work Center 2):** Tổng `real_duration` = **600 phút** (10.0 giờ).

---

### C. Các bước tính toán chi phí tự động của hàm `get_manufacturing_order_costing`:

#### Bước 1: Tính chi phí nguyên vật liệu (Total Material Cost)
$$\text{Chi phí Gỗ} = 200 \text{ tấm} \times 150.000 \text{ VNĐ} = 30.000.000 \text{ VNĐ}$$
$$\text{Chi phí Đinh vít} = 2.000 \text{ cái} \times 500 \text{ VNĐ} = 1.000.000 \text{ VNĐ}$$
$$\to \text{Total Material Cost} = 30.000.000 + 1.000.000 = \mathbf{31.000.000 \text{ VNĐ}}$$

#### Bước 2: Tính chi phí vận hành máy móc (Total Work Center Cost)
Hệ thống quét qua danh sách WO trực thuộc MO-005:
* Chi phí máy tại WO-001 (Khu Cắt):
  $$\text{Cost}_{\text{WC1}} = \left(\frac{300 \text{ phút}}{60}\right) \times 50.000 \text{ VNĐ/giờ} = 5 \text{ giờ} \times 50.000 \text{ VNĐ} = 250.000 \text{ VNĐ}$$
* Chi phí máy tại WO-002 (Khu Lắp ráp):
  $$\text{Cost}_{\text{WC2}} = \left(\frac{600 \text{ phút}}{60}\right) \times 30.000 \text{ VNĐ/giờ} = 10 \text{ giờ} \times 30.000 \text{ VNĐ} = 300.000 \text{ VNĐ}$$
$$\to \text{Total Work Center Cost} = 250.000 + 300.000 = \mathbf{550.000 \text{ VNĐ}}$$

#### Bước 3: Tính chi phí nhân công làm việc (Total Employee Working Cost)
* Tổng thời gian thực hiện của các công đoạn:
  $$\text{Tổng thời gian} = 300 \text{ phút} + 600 \text{ phút} = 900 \text{ phút (15.0 giờ)}$$
* Tính chi phí nhân công theo đơn giá chung của hệ thống:
  $$\text{Total Employee Working Cost} = 15.0 \text{ giờ} \times 40.000 \text{ VNĐ/giờ} = \mathbf{600.000 \text{ VNĐ}}$$

#### Bước 4: Tổng hợp Chi phí lao động & vận hành (Total Labour Cost)
$$\text{Total Labour Cost} = \text{Total Work Center Cost} + \text{Total Employee Working Cost}$$
$$\text{Total Labour Cost} = 550.000 \text{ VNĐ} + 600.000 \text{ VNĐ} = \mathbf{1.150.000 \text{ VNĐ}}$$

---

### D. Bảng tổng hợp cấu trúc giá thành sản xuất thực tế:

| Thành phần chi phí | Giá trị tính toán (VNĐ) | Tỷ trọng (%) | Mô tả chi tiết |
| :--- | :---: | :---: | :--- |
| **Chi phí nguyên vật liệu** | 31.000.000 | 96.42% | Gỗ tấm (30M) + Đinh vít (1M) |
| **Chi phí vận hành máy** | 550.000 | 1.71% | WC 1 (250K) + WC 2 (300K) |
| **Chi phí nhân công** | 600.000 | 1.87% | 15 giờ công thực tế × 40K |
| **Tổng giá trị Lệnh sản xuất**| **32.150.000** | **100%** | Chi phí sản xuất cho 100 ghế |
| **Giá thành đơn vị sản phẩm** | **321.500** | — | Chi phí sản xuất cho 1 chiếc ghế |
