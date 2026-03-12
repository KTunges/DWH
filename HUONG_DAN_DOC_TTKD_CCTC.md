# 📖 Walkthrough: Mapping TTKD & CCTC — Module Cơ Sở Giáo Dục

> Tài liệu này sẽ hướng dẫn bạn đọc hiểu file `TTC_CSGD_TTKD_CCTC_FULL.md` từ đầu đến cuối, giải thích từng phần và cách dữ liệu chảy qua hệ thống.

---

## Bước 1: Hiểu bức tranh toàn cảnh

Hệ thống HEMIS-DWH quản lý dữ liệu giáo dục đại học. Dữ liệu đi qua **4 tầng**:

```
📊 File Excel (.xlsx)          ← Người dùng upload dữ liệu
       │
       ▼
🗄️ PostgreSQL Database        ← Lưu trữ dữ liệu thô (mã, khóa ngoại)
       │
       ▼
⚙️ Backend API (Python)        ← Xử lý, JOIN danh mục, trả JSON
       │
       ▼
🖥️ Frontend (React)            ← Hiển thị bảng, form cho người dùng
```

File `TTC_CSGD_TTKD_CCTC_FULL.md` mapping **15 cột** dữ liệu qua 4 tầng này, chia thành 2 bảng:
- **TTKD** = Thông Tin Kiểm Định (6 cột)
- **CCTC** = Cơ Cấu Tổ Chức (9 cột)

---

## Bước 2: Đọc bảng THỐNG KÊ

Phần đầu tiên cho bạn cái nhìn nhanh:

- **Tổng số cột = 15** → tổng cộng 15 trường dữ liệu cần map xuyên suốt hệ thống
- **Danh mục tham chiếu = 3** → có 3 bảng danh mục (bảng tra cứu), ví dụ: "Loại phòng ban" có các giá trị cố định như Phòng, Khoa, Trung tâm...
- **Thiếu mapping FE = 15** → tất cả 15 cột đều chưa có Frontend hiển thị

---

## Bước 3: Đọc bảng mapping chi tiết

Đây là phần cốt lõi. Mỗi **hàng** = 1 trường dữ liệu. Mỗi **cột** cho biết trường đó trông như thế nào ở từng tầng:

### Hãy lấy 1 ví dụ cụ thể — cột "Tổ chức kiểm định":

```
CỘT IMPORT EXCEL:     "Tổ chức kiểm định"
                        ↑ Đây là tên cột mà người dùng thấy trong file Excel
                        
CỘT DATABASE:          MaToChucKiemDinh
                        ↑ Trong database, cột này lưu MÃ (ví dụ: "VNU-CEA")
                          chứ không lưu tên đầy đủ
                          
TYPE DB:                VARCHAR(50) FK
                        ↑ Kiểu dữ liệu: chuỗi tối đa 50 ký tự
                          FK = Foreign Key (khóa ngoại) → tham chiếu bảng khác

THAM CHIẾU DM:         DM_ToChucKiemDinh
                        ↑ Bảng danh mục chứa danh sách tổ chức kiểm định
                          Database chỉ lưu mã, muốn ra tên phải JOIN bảng này

BACKEND FIELD:          ToChucKiemDinh
                        ↑ Tên field trong Python schema (Pydantic)
                          Backend đã JOIN sẵn → trả về TÊN chứ không phải mã

TYPE API:               str
                        ↑ Kiểu dữ liệu API trả về: string (chuỗi)
                          "str | None" = có thể null (không bắt buộc)

API DANH MỤC:          (FROM JOIN)
                        ↑ Giá trị lấy từ JOIN trong View SQL
                          Nếu hiện URL (ví dụ /api/v1/danh-muc/...) 
                          → Frontend cần gọi API đó để lấy danh sách dropdown

FE STATUS:              ❌ Chưa có
                        ↑ Frontend chưa implement cột này

FRONTEND UI:            Tổ chức kiểm định
                        ↑ Tên header hiển thị trên bảng UI (khi FE implement)
```

### Giải thích các ký hiệu TYPE DB thường gặp:

| Bạn thấy | Nghĩa là |
| --- | --- |
| `SERIAL PK` | Số tự tăng, khóa chính — cột ID, tự động sinh |
| `VARCHAR(50) FK` | Chuỗi max 50 ký tự, là khóa ngoại → liên kết bảng khác |
| `VARCHAR(50) UQ` | Chuỗi max 50 ký tự, giá trị duy nhất — không trùng lặp |
| `DATE→DD/MM/YYYY` | Kiểu ngày, View SQL sẽ format hiển thị DD/MM/YYYY |
| `INT FK` | Số nguyên, khóa ngoại |

---

## Bước 4: Hiểu module TTKD — Thông Tin Kiểm Định

### Nó lưu gì?

Thông tin về **kiểm định chất lượng** của trường. Mỗi hàng = 1 lần kiểm định:

> *"Trường X được Tổ chức Y kiểm định, kết quả Đạt, theo QĐ số Z, ngày cấp A, hết hạn ngày B"*

### Thực tế trong Excel trông thế nào?

| STT | Tổ chức kiểm định | Kết quả | Số QĐ | Ngày cấp | Thời hạn |
| --- | --- | --- | --- | --- | --- |
| 1 | TT Kiểm định CLGD Sài Gòn | Đạt | 70/QĐ-KĐCLGDSG | 27/01/2024 | 27/01/2029 |

### Trong database lưu thế nào?

Database **không lưu tên** mà lưu **mã**:
- `MaToChucKiemDinh = "SG-CEA"` thay vì lưu tên dài
- `MaKetQuaKiemDinh = "02"` thay vì lưu "Đạt"

Khi cần hiển thị, **View SQL** sẽ JOIN với bảng danh mục để lấy tên:
```sql
-- View V_ThongTinKiemDinh_CSGD làm gì:
SELECT 
    tckd.TenToChuc      AS ToChucKiemDinh,    -- "TT Kiểm định CLGD Sài Gòn"
    kqkd.TenKetQua      AS KetQuaKiemDinh     -- "Đạt"
FROM ThongTinKiemDinh_CSGD ttkd
LEFT JOIN DM_ToChucKiemDinh tckd ON ttkd.MaToChucKiemDinh = tckd.Ma
LEFT JOIN DM_KetQuaKiemDinh kqkd ON ttkd.MaKetQuaKiemDinh = kqkd.Ma
```

→ Backend chỉ cần query View này là được dữ liệu sạch, có tên đầy đủ.

---

## Bước 5: Hiểu module CCTC — Cơ Cấu Tổ Chức

### Nó lưu gì?

Danh sách **phòng ban, đơn vị** trong trường. Mỗi hàng = 1 đơn vị:

> *"Phòng CNTT, mã G03.57.01, loại Phòng, đang hoạt động"*

### Điểm đặc biệt: Cấu trúc phân cấp

Cột `MaPhongBanCha` là **SELF REF** — tham chiếu chính bảng CoCauToChuc. Nghĩa là 1 đơn vị có thể là **con** của đơn vị khác:

```
Trường ĐH Sư phạm TP.HCM
├── 📁 Phòng CNTT              (MaPhongBanCha = NULL → cấp cao nhất)
├── 📁 Phòng Đào tạo           (MaPhongBanCha = NULL)
├── 📂 Khoa Toán - Tin học     (MaPhongBanCha = NULL)
│   ├── 📄 BM Toán Giải tích   (MaPhongBanCha = "G03.57.16")
│   └── 📄 BM Đại số           (MaPhongBanCha = "G03.57.16")
└── 📂 Khoa Ngữ văn            (MaPhongBanCha = NULL)
    └── 📄 BM Văn học VN       (MaPhongBanCha = "G03.57.15")
```

Khi `MaPhongBanCha = NULL` → đơn vị cấp cao nhất (không có cha).

### Danh mục tham chiếu

| Bảng | Giá trị có thể | Dùng cho |
| --- | --- | --- |
| `DM_LoaiPhongBan` | Phòng, Khoa, Trung tâm, Viện, Ban/Xưởng/Trạm | Phân loại đơn vị |
| `DM_TrangThaiHoatDong` | Đang hoạt động, Dừng hoạt động | Trạng thái hiện tại |

---

## Bước 6: Hiểu phần KIỂM TRA FRONTEND

### Backend đã có gì?

8 API endpoint sẵn sàng, chờ frontend gọi:

```
GET  /co-so-giao-duc/views/co-cau-to-chuc            → Xem danh sách
GET  /co-so-giao-duc/views/co-cau-to-chuc/excel       → Tải Excel
POST /co-so-giao-duc/co-cau-to-chuc                   → Tạo mới (import)
PUT  /co-so-giao-duc/co-cau-to-chuc/{id}              → Sửa

GET  /co-so-giao-duc/views/thong-tin-kiem-dinh-csgd        → Xem danh sách
GET  /co-so-giao-duc/views/thong-tin-kiem-dinh-csgd/excel  → Tải Excel
POST /co-so-giao-duc/thong-tin-kiem-dinh-csgd              → Tạo mới (import)
PUT  /co-so-giao-duc/thong-tin-kiem-dinh-csgd/{id}         → Sửa
```

### Frontend cần làm gì?

Hiện tại **chưa có app frontend** cho module này. Cần tạo:

```
apps/co-so-giao-duc/
├── src/modules/co_so_giao_duc/
│   ├── services/
│   │   ├── ttkd_service.ts          ← Gọi API kiểm định
│   │   ├── cctc_service.ts          ← Gọi API cơ cấu tổ chức
│   │   └── reference_service.ts     ← Load dropdown danh mục
│   └── components/views/
│       ├── ThongTinKiemDinhTable.tsx ← Bảng hiển thị kiểm định
│       └── CoCauToChucTable.tsx      ← Bảng hiển thị cơ cấu tổ chức
```

---

## Bước 7: Đọc KẾT LUẬN

Kết luận tóm tắt nhanh:

| Tầng | TTKD | CCTC |
| --- | --- | --- |
| Database | ✅ 6/6 cột | ✅ 9/9 cột |
| Backend | ✅ 4 API | ✅ 4 API |
| Frontend | ❌ 0/6 cột | ❌ 0/9 cột |

**Tóm lại**: "Phía server đã xong, phía client chưa có gì."

---

## Bước 8: Nguồn tham chiếu — Đọc ở đâu?

Nếu muốn xem code gốc, đây là các file tương ứng:

| Tầng | File | Đường dẫn |
| --- | --- | --- |
| DB Table | `ThongTinKiemDinh.sql` | `HEMIS-DWH-Database-Binh/sql_pg/co_so_giao_duc/tables/` |
| DB Table | `CoCauToChuc.sql` | `HEMIS-DWH-Database-Binh/sql_pg/co_so_giao_duc/tables/` |
| DB View | `V_ThongTinKiemDinh.sql` | `HEMIS-DWH-Database-Binh/sql_pg/co_so_giao_duc/views/` |
| DB View | `V_CoCauToChuc.sql` | `HEMIS-DWH-Database-Binh/sql_pg/co_so_giao_duc/views/` |
| Backend | `schemas.py` | `HEMIS-DWH-Backend-Binh/app/modules/co_so_giao_duc/` |
| Backend | `views.py` | `HEMIS-DWH-Backend-Binh/app/api/v1/endpoints/co_so_giao_duc/` |
| Excel | Sheet TTKD, CCTC | `Export_CoSoGiaoDuc_*.xlsx` |
