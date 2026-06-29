# BÁO CÁO PHÂN TÍCH CHUYÊN SÂU CÁC TRƯỜNG DỮ LIỆU WORK CENTER

## (`capacity`, `time_start`, `time_stop`)

Báo cáo này làm rõ chi tiết cấu trúc dữ liệu, cơ chế lưu trữ, logic nghiệp vụ và cách áp dụng thực tế của ba trường thông tin: **Sức chứa/Công suất (`capacity`)**, **Bắt đầu chu trình (`time_start`)**, và **Kết thúc chu trình (`time_stop`)** trong cấu hình Nơi làm việc (Work Center) của Module Quản lý Sản xuất (MRP).

---

## 1. Cấu Trúc Dữ Liệu và Giao Diện Người Dùng

Cả ba trường này được khai báo và lưu trữ trong bảng cơ sở dữ liệu chính quản lý Nơi làm việc: **`tblmrp_work_centers`**.

### 1.1. Đặc tả cơ sở dữ liệu (`install.php`)

* **`capacity`**: `DECIMAL(15,2)`, giá trị mặc định ban đầu là `1.00`.
* **`time_start`**: `DECIMAL(15,2)`, giá trị mặc định ban đầu là `0.00`.
* **`time_stop`**: `DECIMAL(15,2)`, giá trị mặc định ban đầu là `0.00`.

### 1.2. Biểu diễn trên giao diện thêm/sửa (`add_edit_work_center.php`)

Các trường được thiết kế dưới dạng ô nhập liệu số (`input type="number"`) với nhãn đa ngôn ngữ:

* **`capacity`**: Nhãn `work_center_capacity` (Tiếng Việt: *"Sức chứa nơi làm việc" / "Công suất"*).
* **`time_start`**: Nhãn `work_center_time_start` (Tiếng Việt: *"Bắt đầu chu trình(phút)"*, Tiếng Anh: *"Time before prod (m)"*).
* **`time_stop`**: Nhãn `time_stop` (Tiếng Việt: *"Kết thúc chu trình(phút)"*, Tiếng Anh: *"Time after prod"*).

---

## 2. Logic Xử Lý & Lưu Trữ Dữ Liệu

Khi người dùng gửi form thêm mới hoặc chỉnh sửa Nơi làm việc, dữ liệu được truyền qua Controller và Model như sau:

### 2.1. Tại Controller (`controllers/Manufacturing.php`)

Hàm `add_edit_work_center($id = '')` tiếp nhận các giá trị từ `$this->input->post()` và chuyển thẳng xuống Model:

* **Thêm mới**: Gọi `$this->manufacturing_model->add_work_center($data)`.
* **Chỉnh sửa**: Gọi `$this->manufacturing_model->update_work_center($data, $id)`.

Đồng thời, Controller thực hiện kiểm tra cấu trúc phân cấp (Cha - Con) để kích hoạt cơ chế tính toán lại công suất nhóm:

* Nếu Nơi làm việc con được thêm mới hoặc thay đổi thuộc tính (đổi nhóm cha, đổi công suất, thay đổi trạng thái hoạt động), hệ thống sẽ gọi:
  ```php
  $this->manufacturing_model->recalculate_group_capacity($parent_id);
  ```

### 2.2. Tại Model (`models/Manufacturing_model.php`)

Model thực thi các thao tác cơ bản:

* `add_work_center($data)`: Thêm trực tiếp dòng dữ liệu vào bảng `tblmrp_work_centers`.
* `update_work_center($data, $id)`: Cập nhật dòng dữ liệu theo ID.

> [!NOTE]
> Hệ thống quản lý công suất nhóm (`is_group = 1`) thông qua cột riêng biệt là `group_capacity`. Giá trị này không do người dùng nhập thủ công trên giao diện của Nhóm, mà do hệ thống tự động tính toán từ dưới lên.

---

## 3. Phân Tích Logic Áp Dụng Thực Tế

### 3.1. Trường `capacity` (Công suất)

Trường này đóng vai trò quan trọng trong việc xác định tải và lập kế hoạch sản xuất:

#### A. Đối với Nơi làm việc đơn lẻ (Máy vật lý/Nhân sự cụ thể)

* `capacity` thể hiện năng suất chuẩn của máy đó (mặc định là `1`).

#### B. Đối với Nhóm Nơi làm việc (Work Center Group - `is_group = 1`)

* Công suất của nhóm (`group_capacity`) được tính toán tự động bằng cách cộng dồn `capacity` của tất cả các Nơi làm việc con bên trong đang hoạt động.
* **Hàm tính toán:**
  ```php
  public function get_work_center_group_capacity($group_id) {
      $machines = $this->get_work_center_group_machines($group_id);
      $total_capacity = 0;
      foreach ($machines as $machine) {
          // Chỉ cộng dồn các máy con đang hoạt động (không bị inactive hoặc maintenance)
          if (!isset($machine['status']) || ($machine['status'] != 'inactive' && $machine['status'] != 'maintenance')) {
              $total_capacity += (float)$machine['capacity'];
          }
      }
      return $total_capacity;
  }
  ```

#### C. Phân chia sản lượng khi chạy song song (Parallel Production)

Khi thiết lập một công đoạn sản xuất chạy song song tại một Nhóm Nơi làm việc, nếu chọn chiến lược phân tải **"Theo công suất" (`by_capacity`)**, hệ thống sẽ sử dụng giá trị `capacity` của từng máy con để chia sản lượng cần sản xuất theo công thức:

$$
\text{Sản lượng phân bổ cho máy}_i = \text{Tổng sản lượng công đoạn} \times \left( \frac{\text{capacity của máy}_i}{\text{group\_capacity}} \right)
$$

---

### 3.2. Trường `time_start` & `time_stop`

Mục đích ban đầu của hai trường này là xác định khoảng thời gian chuẩn bị tĩnh (định mức tĩnh) của máy móc tại Nơi làm việc. Tuy nhiên, qua phân tích chi tiết mã nguồn lập lịch và vận hành thực tế:

> [!WARNING]
> **Hiện trạng tích hợp:** Hai trường `time_start` và `time_stop` trong bảng Nơi làm việc (`tblmrp_work_centers`) hiện tại **chưa được sử dụng trực tiếp** trong các thuật toán lập lịch kế hoạch thời gian (như hàm đệ quy `get_plan_start_finished`) hay trong công thức tính toán thời gian chạy thực tế của Lệnh công đoạn (WO).

#### Thay thế bằng thông số động trong Định tuyến (Routing Details)

Thay vì sử dụng thời gian cố định của máy móc (vốn có thể thay đổi tùy thuộc vào từng loại sản phẩm khác nhau), hệ thống quản lý khoảng thời gian khởi động và dọn dẹp một cách linh hoạt hơn thông qua các trường:

* **`setup_time`** (Thời gian chuẩn bị/thiết lập): Cấu hình trực tiếp trên từng bước công nghệ của Định tuyến chi tiết (`tblmrp_routing_details`).
* **`teardown_time`** (Thời gian thu dọn/nghỉ): Cấu hình trực tiếp trên từng bước công nghệ của Định tuyến chi tiết (`tblmrp_routing_details`).

Các tham số động này mới là các yếu tố trực tiếp được cộng vào tổng thời gian hoạt động dự kiến của Lệnh công đoạn khi lập lịch và phân bổ nhân sự sản xuất.

---

## 4. Nơi Sử Dụng và Các Báo Cáo Liên Quan

### 4.1. Nơi sử dụng trên Giao diện & Chức năng hệ thống
*   **Bảng quản lý Nơi làm việc (`views/work_centers/work_center_table.php` & `work_center_manage.php`):**
    *   Hệ thống hiển thị thông tin công suất tại cột **"Loại & Công suất"** (`type_and_capacity`).
    *   Đối với máy đơn lẻ, hiển thị: `Capacity: [giá trị capacity]`.
    *   Đối với nhóm máy, hiển thị: `Group Capacity: [giá trị group_capacity]`.
*   **Trang chi tiết Nơi làm việc (`views/work_centers/view_work_center.php`):**
    *   Hiển thị trực tiếp các thông số tĩnh gồm `capacity` (Sức chứa), `time_start` (Bắt đầu chu trình), và `time_stop` (Kết thúc chu trình) để người quản lý theo dõi cấu hình máy móc.
*   **Cấu hình phân chia công đoạn song song (`views/routings/routing_details/add_edit_operation_modal.php`):**
    *   Sử dụng chiến lược chia tải `by_capacity` (Theo công suất) để rã lệnh sản xuất.

### 4.2. Tác động đến các Báo cáo (Reports)
Hiện tại, hệ thống không xuất dữ liệu `capacity`, `time_start`, hay `time_stop` thành một báo cáo thống kê độc lập. Tuy nhiên, giá trị `capacity` **gián tiếp quyết định kết quả số liệu** hiển thị trên các báo cáo sau thông qua việc phân bổ sản lượng lệnh công đoạn (WO):

1.  **Báo cáo theo Lệnh công đoạn (Work Order Report - `report_by_work_order`):**
    *   Khi công việc được chia tải theo công suất, sản lượng phân bổ (`qty_production`) của từng máy con sẽ khác nhau. Báo cáo này sẽ hiển thị chi tiết sản lượng mục tiêu và sản lượng hoàn thành của từng Nơi làm việc con, từ đó đánh giá hiệu suất hoàn thành thực tế của từng thiết bị.
2.  **Báo cáo theo Lệnh sản xuất (Manufacturing Order Report - `report_by_manufacturing_order`):**
    *   Gián tiếp thể hiện tiến độ hoàn thành chung của Lệnh sản xuất (MO) sau khi đã tổng hợp kết quả thực hiện từ các Nơi làm việc con được chia tải theo công suất.

---

## 5. Các Ví Dụ Minh Họa Số Liệu Thực Tế

### Ví dụ 1: Tính toán tự động công suất nhóm (`group_capacity`)

Ta cấu hình một Nhóm nơi làm việc tên là **"Tổ Máy May A"** (`is_group = 1`).
Trực thuộc Tổ Máy May A có 3 máy con (`parent_work_center_id` trỏ về Tổ Máy May A, `is_group = 0`):

1. **Máy May 01**: `capacity = 1.0`, Trạng thái = `active`
2. **Máy May 02**: `capacity = 1.5`, Trạng thái = `active`
3. **Máy May 03**: `capacity = 1.2`, Trạng thái = `maintenance` (Đang bảo trì)

**Cách tính:**

* Khi chạy hàm `recalculate_group_capacity` cho Tổ Máy May A, hệ thống thực hiện quét danh sách máy con và chỉ cộng dồn các máy đang hoạt động (Máy 01 và Máy 02).
* $$
  \text{group\_capacity của Tổ Máy May A} = 1.0 \text{ (Máy 01)} + 1.5 \text{ (Máy 02)} = 2.5
  $$
* Giá trị `2.5` được lưu vào cột `group_capacity` của dòng Tổ Máy May A trong database.

---

### Ví dụ 2: Phân chia sản lượng song song theo công suất

Sử dụng dữ liệu của **Tổ Máy May A** ở Ví dụ 1 (có tổng công suất hoạt động $\text{group\_capacity} = 2.5$).
Một lệnh sản xuất yêu cầu may **1,000 chiếc áo** chạy song song tại Tổ Máy May A với chiến lược phân bổ là `by_capacity`.

**Cách hệ thống chia tải:**

* **Máy May 01** (công suất $1.0$):
  $$
  \text{Sản lượng} = 1,000 \times \left( \frac{1.0}{2.5} \right) = 400 \text{ chiếc áo}
  $$
* **Máy May 02** (công suất $1.5$):
  $$
  \text{Sản lượng} = 1,000 \times \left( \frac{1.5}{2.5} \right) = 600 \text{ chiếc áo}
  $$
* **Máy May 03** (đang bảo trì):
  $$
  \text{Sản lượng} = 0 \text{ chiếc áo}
  $$

Hệ thống sẽ tự động rã Lệnh công đoạn (WO) ban đầu thành 2 Lệnh công đoạn nhỏ: một lệnh 400 chiếc gán cho Máy May 01, và một lệnh 600 chiếc gán cho Máy May 02.

---

### Ví dụ 3: Cách thức áp dụng thời gian Setup/Teardown thực tế

Một doanh nghiệp may mặc có quy trình sản xuất sản phẩm **"Áo thun Polo"** đi qua công đoạn "May cổ áo".

* **Cấu hình tại Work Center (Máy May 01):**
  * `time_start = 10` phút (Thời gian khởi động/vệ sinh đầu ngày của máy).
  * `time_stop = 15` phút (Thời gian tra dầu/tắt máy cuối ngày).
* **Cấu hình tại Quy trình Định tuyến (May cổ áo thun Polo):**
  * `setup_time = 5` phút (Thời gian đổi gá, thay chỉ màu thun Polo).
  * `teardown_time = 3` phút (Thời gian tháo gá cũ).
  * `default_duration = 2` phút/sản phẩm (Thời gian may 1 chiếc cổ áo).

**Quy tắc áp dụng:**

* Khi lên kế hoạch sản xuất 100 chiếc áo thun Polo, tổng thời gian hoạt động của công đoạn này được tính bằng:

  $$
  \text{Tổng thời gian} = \text{setup\_time (Định tuyến)} + (\text{Sản lượng} \times \text{Định mức trên đơn vị}) + \text{teardown\_time (Định tuyến)}
  $$

  $$
  \text{Tổng thời gian} = 5 \text{ phút} + (100 \times 2 \text{ phút}) + 3 \text{ phút} = 208 \text{ phút}
  $$
* *Lưu ý:* Giá trị `time_start = 10` và `time_stop = 15` của Nơi làm việc không được cộng vào tổng thời gian này vì đây là các thuộc tính vận hành tĩnh của thiết bị, không thay đổi theo lệnh sản xuất cụ thể.
