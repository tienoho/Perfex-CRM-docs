# BÁO CÁO PHÂN TÍCH TOÀN DIỆN MODULE QUẢN LÝ SẢN XUẤT (MANUFACTURING MRP)

Báo cáo này cung cấp cái nhìn tổng quan kỹ thuật và phân tích chi tiết về module **Quản lý Sản xuất (Manufacturing MRP)** tích hợp trong hệ thống TECHOFFICEVN (phát triển trên nền tảng Perfex CRM).

---

## 1. TỔNG QUAN HỆ THỐNG
* **Tên module:** Quản lý sản xuất (`manufacturing`)
* **Phiên bản hiện tại:** 1.1.0 (Hỗ trợ PHP 8.1+)
* **Nền tảng phát triển:** PHP (CodeIgniter 3 - framework cốt lõi của Perfex CRM) kết hợp với cơ sở dữ liệu MySQL/MariaDB.
* **Giao diện & Thư viện bổ trợ:**
  * **Highcharts:** Dùng để vẽ các biểu đồ báo cáo và Dashboard hiệu suất sản xuất, OEE và tỉ lệ đạt QC.
  * **Handsontable:** Hỗ trợ nhập liệu dạng bảng (grid) nhanh chóng cho việc cấu hình giờ làm việc, lệnh sản xuất và danh mục nguyên vật liệu.
  * **Frappe Gantt:** Vẽ biểu đồ Gantt theo dõi tiến độ các Lệnh công đoạn (Work Orders).
  * **Simple Lightbox & Masonry:** Hỗ trợ hiển thị hình ảnh chi tiết sản phẩm và ảnh bằng chứng QC trực quan.

---

## 2. KIẾN TRÚC CHỨC NĂNG CHÍNH (FUNCTIONAL ARCHITECTURE)

Hệ thống được chia thành 3 phân hệ cốt lõi liên kết chặt chẽ với nhau:

```mermaid
graph TD
    subgraph Planning [Phân Hệ Kế Hoạch - Core MRP]
        A[Sản phẩm & Biến thể] --> B[Định mức NVL - BOM]
        B --> C[Định tuyến - Routing]
        C --> D[Lệnh sản xuất - MO]
    end

    subgraph Execution [Phân Hệ Thực Thi]
        D --> E[Lệnh công đoạn - WO]
        E --> F[Ghi nhận sản lượng & Giờ công]
    end

    subgraph Quality [Phân Hệ Kiểm Soát Chất Lượng - QC]
        F --> G{Yêu cầu QC?}
        G -- Yes --> H[QC Inspection]
        H -- Đạt --> I[Lưu kho bán thành phẩm / Thành phẩm]
        H -- Lỗi --> J[QC Defects & Dispositions]
        J -- Rework --> K[Rework Order]
        J -- Scrap --> L[Scrap Warehouse]
        J -- Use-As-Is --> M[Phê duyệt lệch chuẩn]
        K --> H
    end

    subgraph Traceability [Phân Hệ Truy Xuất Nguồn Gốc]
        I --> N[Genealogy Chain]
        J --> N
        N --> O[Truy xuất xuôi/ngược Lô sản phẩm]
    end
```

### 2.1. Phân hệ Quản lý Sản xuất Cốt lõi (Core MRP)
* **Sản phẩm & Biến thể (Products & Product Variants):** Kế thừa từ bảng sản phẩm gốc của Perfex CRM (`tblitems`), mở rộng thêm các thuộc tính chuyên sản xuất như: loại sản phẩm (`product_type`), thời gian sản xuất dự kiến (`manufacturing_lead_time`), cân nặng (`weight`), thể tích (`volume`), quy cách kích thước (`size_specification`: 3CM, 6CM, 8CM,...), và các thiết lập khả năng bán/mua/sản xuất (`can_be_manufacturing`, `can_be_sold`, `can_be_purchased`).
* **Định mức nguyên vật liệu (BOM - Bill of Materials):** Thiết lập cấu trúc cấu thành sản phẩm. Hỗ trợ nhiều phiên bản BOM, định mức linh hoạt cho từng biến thể sản phẩm, tích hợp với quy trình định tuyến sản xuất.
* **Định tuyến (Routings) & Nơi làm việc (Work Centers):** 
  * Định nghĩa chuỗi các bước công nghệ (Operations).
  * Nơi làm việc (Work Centers) quản lý năng lực sản xuất, OEE mục tiêu, thời gian hao phí thiết lập/dọn dẹp (`setup_time`, `teardown_time`), chi phí vận hành trên giờ (`costs_hour`).
  * Hỗ trợ **Nhóm nơi làm việc (Work Center Groups)** cho phép gom nhiều máy vật lý vào một nhóm để phân bổ tải.
* **Lệnh sản xuất (MO - Manufacturing Orders):** Quản lý toàn bộ vòng đời sản xuất từ nháp (`draft`), xác nhận (`confirmed`), đã lên kế hoạch (`planned`), đang sản xuất (`in_progress`) đến hoàn thành (`done`). Tự động tính toán chi phí giá thành thực tế gồm: `Chi phí nguyên vật liệu` + `Chi phí nhân công` + `Chi phí vận hành máy`.
* **Lệnh công đoạn (WO - Work Orders):** Được rã tự động từ định tuyến của MO. Quản lý việc thực thi thực tế ở từng máy, theo dõi sản lượng hoàn thành, ghi nhận thời gian chạy thực tế của công nhân (`work_order_time_trackings`).

### 2.2. Phân hệ Kiểm soát Chất lượng (Quality Control - QC)
* **QC Checkpoint & QC Criteria:** Thiết lập các điểm kiểm soát chất lượng tại từng công đoạn định tuyến hoặc tại công đoạn cuối cùng.
  * Hỗ trợ đa dạng phương pháp lấy mẫu: Kiểm tra toàn bộ (`all`), theo tỷ lệ phần trăm (`percentage`), số lượng cố định (`fixed`), hoặc theo tần suất (`frequency`).
  * Bộ tiêu chí đo lường trực quan: Đo đạc số liệu (`measurement` - kiểm tra min/max), cảm quan (`visual` - bắt buộc chụp ảnh bằng chứng), đạt/không đạt (`pass_fail`).
  * Hệ thống cung cấp sẵn các **Mẫu tiêu chí QC tiếng Việt** như: Chiều Dài, Chiều Rộng, Chiều Cao, Đường Kính, Độ Dày, Trọng Lượng, Màu Sắc, Bề Mặt, In Ấn, Nhãn Mác, Hoạt Động, Lắp Ráp, Đóng Gói, Tài Liệu.
* **Quy trình xử lý hàng lỗi (QC Defects & Dispositions):**
  * Ghi nhận lỗi phân loại theo mức độ (Minor, Major, Critical) và nhóm lỗi (Dimensional, Visual, Functional, Material).
  * Đưa ra quyết định xử lý (Dispositions):
    * **Rework (Sản xuất lại):** Tạo lệnh sửa lỗi (`mrp_qc_rework_orders`) đi kèm quy trình vận hành và phân công nhân sự riêng.
    * **Scrap (Hủy bỏ):** Chuyển hàng lỗi không thể sửa chữa vào kho phế liệu (`Scrap Warehouse`) và ghi nhận giá trị thiệt hại.
    * **Use-as-is (Dùng trực tiếp):** Cho phép Quản lý QC ghi đè duyệt thông qua đối với lỗi nhẹ dưới dạng lệch chuẩn cho phép.

### 2.3. Phân hệ Truy xuất Nguồn gốc (Lot Traceability)
* **Genealogy Chain (Phả hệ chuỗi số lô):** Ghi nhận mối quan hệ cha-con của các số lô (`parent_lot_number` -> `child_lot_number`) qua từng công đoạn. Cho biết nguyên liệu từ lô nào đã đi vào bán thành phẩm lô nào, và cuối cùng tạo nên thành phẩm lô nào.
* **Traceability Events:** Ghi nhận nhật ký phi cấu trúc dạng dòng thời gian (Timeline) cho tất cả các sự kiện tác động lên số lô (Nhập kho, Xuất kho, Bắt đầu WO, QC Passed, QC Failed, Phê duyệt Release, Vận chuyển).
* **Tuân thủ quy định:** Thiết kế tuân thủ tiêu chuẩn khắt khe FDA 21 CFR Part 11 (Audit Trail không thể sửa xóa, lưu vết IP Address, User Agent, lưu trữ dữ liệu lịch sử lâu dài tối thiểu 7 năm).
* **REST API:** Cung cấp API kết nối cho các hệ thống bên thứ ba truy vấn dữ liệu truy xuất nguồn gốc dựa trên Token API Keys.

---

## 3. PHÂN TÍCH CẤU TRÚC DỮ LIỆU (DATABASE SCHEMA)

Cơ sở dữ liệu của module được chia làm các nhóm bảng chính như sau:

### 3.1. Nhóm Bảng Sản Xuất Cốt Lõi (Core Manufacturing Tables)

| Tên Bảng | Vai trò | Các Trường Quan Trọng |
| :--- | :--- | :--- |
| `mrp_work_centers` | Quản lý máy móc/nơi làm việc | `capacity`, `costs_hour`, `is_group`, `parent_work_center_id` |
| `mrp_routings` | Quy trình định tuyến | `routing_code`, `routing_name` |
| `mrp_routing_details` | Chi tiết công đoạn trong định tuyến | `work_center_id`, `default_duration`, `is_parallel`, `setup_time`, `teardown_time` |
| `mrp_bill_of_materials` | Định mức nguyên vật liệu (BOM) | `bom_code`, `product_id`, `bom_type` |
| `mrp_bill_of_material_details` | Chi tiết vật liệu trong BOM | `product_id`, `product_qty`, `unit_id`, `operation_id` |
| `mrp_manufacturing_orders` | Lệnh sản xuất (MO) | `manufacturing_order_code`, `status`, `lot_number`, `parent_mo_id` |
| `mrp_manufacturing_order_details` | Danh mục vật liệu của MO | `product_id`, `qty_to_consume`, `qty_done`, `lot_number` |
| `mrp_work_orders` | Lệnh công đoạn thực tế (WO) | `work_order_code`, `status`, `qty_production`, `qty_produced`, `qc_status`, `is_rework`, `is_split` |
| `mrp_work_order_time_trackings` | Theo dõi thời gian chạy WO của thợ | `from_date`, `to_date`, `duration`, `staff_id` |
| `mrp_teams` & `mrp_team_members` | Quản lý tổ đội sản xuất | `team_code`, `team_leader_id`, `staff_id`, `role` |
| `mrp_work_order_adjustments` | Lịch sử điều chỉnh sản lượng | `field_name`, `old_value`, `new_value`, `reason`, `adjusted_by` |
| `mrp_work_center_transfer_log` | Nhật ký chuyển giao nơi làm việc | `from_work_center_id`, `to_work_center_id`, `reason`, `transferred_by` |

### 3.2. Nhóm Bảng Kiểm Soát Chất Lượng (Quality Control Tables)

| Tên Bảng | Vai trò | Các Trường Quan Trọng |
| :--- | :--- | :--- |
| `mrp_qc_checkpoints` | Điểm kiểm soát chất lượng | `routing_detail_id`, `checkpoint_type`, `sampling_type`, `is_mandatory` |
| `mrp_qc_criteria` | Tiêu chí chi tiết kiểm tra | `checkpoint_id`, `criteria_type`, `min_value`, `max_value`, `is_mandatory` |
| `mrp_qc_inspections` | Phiếu kết quả kiểm tra QC | `inspection_code`, `overall_result`, `quantity_inspected`, `quantity_passed`, `quantity_failed`, `quantity_scrap`, `status`, `release_status`, `quality_hold_until` |
| `mrp_qc_inspection_results` | Ghi nhận chi tiết kết quả test | `inspection_id`, `criteria_id`, `result_value`, `result_status`, `photo_path` |
| `mrp_qc_defects` | Nhật ký hàng lỗi | `defect_category`, `severity`, `quantity_defective`, `root_cause`, `photo_path` |
| `mrp_qc_dispositions` | Quyết định xử lý hàng lỗi | `inspection_id`, `disposition_type`, `approved_by`, `rework_wo_id` |
| `mrp_qc_rework_orders` | Lệnh sửa đổi hàng lỗi | `rework_code`, `original_wo_id`, `quantity`, `rework_routing_id`, `status` |
| `mrp_qc_rework_history` | Nhật ký số lần sửa đổi | `work_order_id`, `attempt_number`, `rework_passed_date`, `final_status` |
| `mrp_qc_bypass_events` | Nhật ký phê duyệt bỏ qua QC | `inspection_id`, `bypass_reason`, `requested_by`, `authorized_by` |
| `mrp_qc_warehouse_movement_queue` | Hàng đợi chuyển kho tự động | `operation_type`, `warehouse_id`, `product_id`, `quantity`, `status`, `retry_count` |
| `mrp_qc_operation_cache` | Bộ đệm lệnh offline khi mất mạng | `operation_type`, `entity_id`, `operation_data`, `status` |
| `mrp_qc_sync_failures` | Nhật ký đồng bộ trạng thái lỗi | `entity_type`, `entity_id`, `target_status`, `error_message`, `status` |

### 3.3. Nhóm Bảng Truy Xuất Nguồn Gốc (Traceability Tables)

| Tên Bảng | Vai trò | Các Trường Quan Trọng |
| :--- | :--- | :--- |
| `mrp_traceability_chain` | Liên kết phả hệ Số lô (Genealogy) | `parent_lot_number`, `child_lot_number`, `parent_product_id`, `child_product_id`, `quantity_consumed` |
| `mrp_traceability_events` | Sự kiện tác động số lô | `event_type`, `lot_number`, `product_id`, `work_order_id`, `event_data` |
| `api_keys` & `api_access_log` | Quản lý khóa và nhật ký API | `api_key`, `name`, `active`, `endpoint`, `ip_address` |
| `mrp_traceability_events_archive`| Lưu trữ dữ liệu lịch sử (>7 năm) | Sao chép cấu trúc từ `mrp_traceability_events` |

---

## 4. PHÂN TÍCH LUỒNG NGHIỆP VỤ CỐT LÕI (KEY WORKFLOWS)

### 4.1. Quy Trình Rã Lệnh Và Thực Thi Sản Xuất (MO → WO)
1. **Lập lệnh (Draft MO):** Người quản lý chọn Sản phẩm, định lượng sản xuất, BOM và quy trình định tuyến.
2. **Kiểm tra nguyên liệu (Confirm):** Hệ thống quét tồn kho nguyên vật liệu tương ứng trong BOM. Nếu đủ, cho phép xác nhận.
3. **Lập kế hoạch (Plan):** Khi MO chuyển sang `planned`, hệ thống tự động:
   * Tạo các Lệnh công đoạn (Work Orders) tương ứng theo định tuyến.
   * Nếu công đoạn có thiết lập `is_parallel = 1`, hệ thống sẽ rã WO gốc thành nhiều WO nhỏ (`is_split = 1`) gán cho các máy chạy song song trong nhóm nơi làm việc.
   * Tạo các phiếu kiểm tra chất lượng ở trạng thái chờ (`mrp_qc_inspections`, status = `pending`) tại các công đoạn có checkpoint QC.
4. **Thực thi (Execution):** Công nhân bắt đầu công việc trên WO (`in_progress`), hệ thống ghi nhận thời gian chạy thực tế. Khi hoàn thành, công nhân nhấn "Mark as Done" và khai báo sản lượng thực tế.

### 4.2. Quy Trình QC Và Xử Lý Sản Phẩm Lỗi (QC → Defects → Disposition)
Khi công đoạn hoàn thành có yêu cầu QC:
1. Sản phẩm tạm thời bị khóa chuyển kho, đưa vào trạng thái chờ QC (`pending_qc`) trong **Semi-Finished Warehouse**.
2. Nhân viên QC thực hiện kiểm tra các tiêu chí (Criteria).
3. **Nếu QC Đạt (Pass):** 
   * Trạng thái QC chuyển thành `passed`.
   * Hàng hóa được tự động chuyển sang công đoạn tiếp theo hoặc nhập kho thành phẩm nếu là bước cuối.
4. **Nếu QC Lỗi (Fail):**
   * Trạng thái QC chuyển thành `failed`.
   * Hàng lỗi được chuyển sang **Defective Warehouse**.
   * Hệ thống ghi nhận các bản ghi lỗi (`mrp_qc_defects`).
   * Quản lý QC đưa ra quyết định xử lý (`Disposition`):
     * *Rework:* Tạo một lệnh Rework Order đi kèm quy trình sửa lỗi. Sản phẩm sửa đổi xong phải được tái kiểm tra QC. Nếu tiếp tục lỗi quá số lần cho phép (mặc định tối đa 2 lần), hệ thống tự động chuyển sang chế độ hủy bỏ (`Scrap`).
     * *Scrap:* Hủy bỏ hàng hoàn toàn, chuyển vào kho phế liệu, cập nhật giảm sản lượng thực tế của MO và ghi nhận thiệt hại tài chính.
     * *Use-as-is:* Chấp nhận hàng lệch chuẩn nhẹ, cập nhật trạng thái kiểm tra thành `approved` và cho phép tiếp tục sản xuất.

### 4.3. Quy Trình Truy Xuất Nguồn Gốc Số Lô (Lot Traceability)
Mỗi Lệnh sản xuất (MO) khi chạy sẽ tạo ra/gán một Số lô (`lot_number`).
1. **Genealogy (Cây phả hệ):** Hệ thống ghi nhận liên tục nguyên liệu đầu vào (Lô A, Lô B) được tiêu thụ tại công đoạn nào (`mrp_traceability_chain`) để cấu thành bán thành phẩm (Lô C), và từ đó cấu thành thành phẩm (Lô D).
2. **Tìm kiếm ngược (Backward Traceability):** Từ số lô thành phẩm bị khách hàng khiếu nại chất lượng, hệ thống có thể truy vết ngược lại:
   * Trải qua những công đoạn sản xuất nào? Máy nào vận hành? Ai làm?
   * Các kết quả QC tại từng công đoạn ra sao? Có lỗi gì xảy ra?
   * Các lô nguyên vật liệu đầu vào nào đã sử dụng? Nhà cung cấp nào? Nhập kho ngày nào?
3. **Tìm kiếm xuôi (Forward Traceability):** Từ một lô nguyên liệu đầu vào bị phát hiện lỗi từ nhà cung cấp, hệ thống truy quét xuôi dòng:
   * Lô nguyên liệu lỗi này đã được đưa vào sản xuất những lệnh MO nào?
   * Tạo ra các lô bán thành phẩm/thành phẩm nào?
   * Hiện tại các thành phẩm đó đang nằm ở kho nào, hay đã giao cho những khách hàng nào? Giúp khoanh vùng và thu hồi sản phẩm chính xác, nhanh chóng.

---

## 5. CÁC TÍNH NĂNG NÂNG CAO & TỐI ƯU HÓA (ADVANCED FEATURES)

### 5.1. Xử Lý Công Đoạn Song Song (Parallel Production)
Để tối ưu hóa năng suất máy móc, hệ thống cho phép chia nhỏ một công đoạn sản xuất cho nhiều máy chạy đồng thời. Hệ thống hỗ trợ 3 chiến lược chia tải (`split_strategy`):
* `equal`: Chia đều sản lượng cho tất cả các máy đang hoạt động trong nhóm.
* `by_capacity`: Chia tỷ lệ sản lượng dựa trên công suất định cấu hình của từng máy.
* `manual`: Quản lý tự chia số lượng thủ công cho từng máy trên giao diện.

### 5.2. Khả Năng Tự Phục Hồi Lỗi Đồng Bộ Kho (Queue Retry & Offline Cache)
Khi thực hiện giao dịch chuyển kho hoặc đồng bộ trạng thái sản xuất sang hệ thống Quản lý kho (Inventory), nếu gặp lỗi mất kết nối mạng hoặc API hệ thống kho bị gián đoạn:
* Hệ thống **không làm gián đoạn** thao tác của công nhân mà sẽ đưa giao dịch vào hàng đợi `mrp_qc_warehouse_movement_queue`.
* Cơ chế chạy ngầm (Cron job) sẽ định kỳ quét hàng đợi này và thực hiện thử lại (`retry_count` lên đến 3 lần).
* Thông tin thao tác được ghi tạm vào bộ đệm `mrp_qc_operation_cache`. Nếu đồng bộ thất bại vĩnh viễn, giao dịch sẽ được chuyển vào mục `qc_sync_failures` để quản trị viên có thể theo dõi và can thiệp thủ công (Reconcile).

### 5.3. Tối Ưu Hóa Hiệu Năng Cơ Sở Dữ Liệu
Do lượng dữ liệu lịch sử sản xuất, QC và số lô tăng trưởng rất nhanh, hệ thống áp dụng các giải pháp tối ưu:
* **Database Views:** Tạo sẵn các View ảo được tối ưu hóa bằng câu lệnh SQL phức tạp để phục vụ giao diện báo cáo/Dashboard tức thì (Ví dụ: `view_qc_pass_rate_by_product`, `view_qc_defect_summary`, `view_qc_first_pass_yield`, `view_qc_queue_details`).
* **Composite Indexes:** Thiết lập các chỉ mục phức hợp trên các bảng giao dịch lớn (Ví dụ: index trên `date_finished` + `status`, index trên `entity_type` + `entity_id` + `status`) giúp tăng tốc độ truy vấn báo cáo ngày và truy xuất nguồn gốc lô hàng gấp nhiều lần.
* **Archiving (Lưu trữ):** Chuyển các sự kiện số lô cũ hơn 7 năm sang bảng lưu trữ `mrp_traceability_events_archive` để giữ cho bảng hoạt động chính luôn gọn nhẹ.

---

## 6. HỆ THỐNG KIỂM THỬ (TESTING SUITE)
Module được trang bị hệ thống kiểm thử tự động phong phú viết bằng PHPUnit đặt trong thư mục `tests/`:
* **Unit Tests & Integration Tests:** 
  * `QcIntegrationTest.php`: Kiểm thử luồng logic QC, kiểm tra chỉ tiêu đạt/lỗi.
  * `WarehouseIntegrationTest.php`: Kiểm thử luồng dịch chuyển kho của bán thành phẩm, thành phẩm, hàng lỗi và phế liệu.
  * `WorkOrderIntegrationTest.php`: Kiểm thử các trạng thái của lệnh công đoạn và ghi nhận thời gian chạy.
  * `TraceabilityReportsTest.php` & `TraceabilityDashboardTest.php`: Đảm bảo tính chính xác của các số liệu thống kê FPY, tỷ lệ lỗi và cấu trúc báo cáo phả hệ số lô.
* **End-to-End Tests:**
  * `e2e_traceability_workflow_test.php`: Kiểm thử giả lập toàn bộ hành trình từ lúc nhập kho nguyên liệu đầu vào -> sản xuất qua các công đoạn -> QC lỗi -> Rework -> Hoàn thành thành phẩm, đảm bảo chuỗi truy xuất nguồn gốc số lô không bị đứt gãy tại bất kỳ công đoạn nào.

---

## 7. ĐÁNH GIÁ VÀ NHẬN XÉT

### 7.1. Ưu Điểm
* **Tính năng chuyên sâu:** Module Quản lý Sản xuất này không đơn thuần là quản lý tiến độ, mà tích hợp rất sâu và chặt chẽ giữa 3 mảng phức tạp: Lập kế hoạch tài nguyên (MRP), Kiểm soát chất lượng (QC) và Truy xuất nguồn gốc số lô (Lot Traceability).
* **Thiết kế chịu lỗi tốt (Fault-tolerant):** Khả năng đệm offline (`operation_cache`) và hàng đợi thử lại (`movement_queue`) giúp hệ thống hoạt động ổn định ngay cả trong điều kiện mạng nhà xưởng kém.
* **Tuân thủ và Bảo mật cao:** Phù hợp với các ngành yêu cầu kiểm soát chất lượng nghiêm ngặt (như thực phẩm, dược phẩm, cơ khí chính xác) nhờ cơ chế kiểm toán vết thay đổi (Audit trail) bất biến.

### 7.2. Điểm Lưu Ý Khi Vận Hành & Phát Triển
* **Phình to mã nguồn (Monolithic Model):** File `Manufacturing_model.php` có kích thước rất lớn (>720KB). Trong tương lai nên xem xét tái cấu trúc, tách nhỏ thành các service chuyên biệt (như `QcService.php`, `TraceabilityService.php`, `MorpService.php`) để dễ bảo trì.
* **Phụ thuộc dữ liệu:** Module phụ thuộc chặt chẽ vào cấu trúc bảng của Perfex CRM (đặc biệt là bảng sản phẩm `tblitems` và kho hàng). Do đó, khi nâng cấp Perfex CRM cần chú ý kiểm tra tính tương thích của các cột được mở rộng trong database.
