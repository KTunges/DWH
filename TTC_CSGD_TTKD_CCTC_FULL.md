# BÁO CÁO KỸ THUẬT: MAPPING MODULE CƠ SỞ GIÁO DỤC — TTKD & CCTC (15 CỘT)

**Mục đích**: Mapping chi tiết giữa Database, Backend API, Frontend Service và Frontend UI. Bao gồm kiểm tra Frontend đã map đầy đủ chưa.

**Ngày cập nhật**: 11/03/2026

---

## THỐNG KÊ

| Thành phần             | Số lượng |
| ---------------------- | -------- |
| Tổng số cột            | 15       |
| Danh mục tham chiếu    | 3        |
| Frontend API Endpoints | 0        |
| Frontend Static Data   | 0        |
| **Thiếu mapping FE**   | **15**   |

---

## BẢNG MAPPING CHI TIẾT: V_ThongTinKiemDinh_CSGD (6 CỘT)

| STT | CỘT IMPORT EXCEL                               | CỘT DATABASE               | TYPE DB          | THAM CHIẾU DM         | BACKEND FIELD               | TYPE API      | API DANH MỤC | FE STATUS  | FRONTEND UI (Header)      |
| --- | ----------------------------------------------- | --------------------------- | ---------------- | ---------------------- | --------------------------- | ------------- | ------------ | ---------- | ------------------------- |
| 1   | STT                                             | ID                          | SERIAL PK        | -                      | `ID`                        | `int`         | -            | ❌ Chưa có  | STT                       |
| 2   | Tổ chức kiểm định                               | MaToChucKiemDinh            | VARCHAR(50) FK   | DM_ToChucKiemDinh      | `ToChucKiemDinh`            | `str`         | (FROM JOIN)  | ❌ Chưa có  | Tổ chức kiểm định         |
| 3   | Kết quả kiểm định                               | MaKetQuaKiemDinh            | VARCHAR(2) FK    | DM_KetQuaKiemDinh      | `KetQuaKiemDinh`            | `str`         | (FROM JOIN)  | ❌ Chưa có  | Kết quả kiểm định         |
| 4   | Số Quyết định kiểm định                         | SoQuyetDinhKiemDinh         | VARCHAR(100)     | -                      | `SoQuyetDinhKiemDinh`       | `str`         | -            | ❌ Chưa có  | Số QĐ kiểm định           |
| 5   | Ngày tháng năm cấp chứng nhận kiểm định         | NgayCapChungNhanKiemDinh    | DATE→DD/MM/YYYY  | -                      | `NgayCapChungNhanKiemDinh`  | `str`         | -            | ❌ Chưa có  | Ngày cấp CN               |
| 6   | Thời hạn kiểm định                              | ThoiHanKiemDinh             | DATE→DD/MM/YYYY  | -                      | `ThoiHanKiemDinh`           | `str \| None` | -            | ❌ Chưa có  | Thời hạn KĐ               |

---

## BẢNG MAPPING CHI TIẾT: V_CoCauToChuc (9 CỘT)

| STT | CỘT IMPORT EXCEL          | CỘT DATABASE          | TYPE DB          | THAM CHIẾU DM           | BACKEND FIELD          | TYPE API      | API DANH MỤC | FE STATUS  | FRONTEND UI (Header)      |
| --- | -------------------------- | ---------------------- | ---------------- | ------------------------ | ---------------------- | ------------- | ------------ | ---------- | ------------------------- |
| 1   | STT                       | ID                     | SERIAL PK        | -                        | `ID`                   | `int`         | -            | ❌ Chưa có  | STT                       |
| 2   | Mã phòng ban, đơn vị      | MaPhongBan             | VARCHAR(50) UQ   | -                        | `MaPhongBan`           | `str`         | -            | ❌ Chưa có  | Mã phòng ban              |
| 3   | Loại phòng ban             | MaLoaiPhongBan         | VARCHAR(50) FK   | DM_LoaiPhongBan          | `LoaiPhongBan`         | `str`         | (FROM JOIN)  | ❌ Chưa có  | Loại phòng ban            |
| 4   | Mã phòng ban đơn vị cha   | MaPhongBanCha          | VARCHAR(50) FK   | CoCauToChuc(MaPhongBan)  | `MaPhongBanCha`        | `str \| None` | (SELF REF)   | ❌ Chưa có  | Mã PB cha                 |
| 5   | Tên phòng ban, đơn vị     | TenPhongBan            | VARCHAR(500)     | -                        | `TenPhongBan`          | `str`         | -            | ❌ Chưa có  | Tên phòng ban             |
| 6   | Số quyết định thành lập   | SoQuyetDinhThanhLap    | VARCHAR(100)     | -                        | `SoQuyetDinhThanhLap`  | `str \| None` | -            | ❌ Chưa có  | Số QĐ thành lập           |
| 7   | Ngày ra quyết định        | NgayRaQuyetDinh        | DATE→DD/MM/YYYY  | -                        | `NgayRaQuyetDinh`      | `str \| None` | -            | ❌ Chưa có  | Ngày ra QĐ                |
| 8   | Trạng thái hoạt động      | MaTrangThaiHoatDong    | INT FK           | DM_TrangThaiHoatDong     | `TrangThaiHoatDong`    | `str`         | (FROM JOIN)  | ❌ Chưa có  | Trạng thái HĐ             |
| 9   | Mã định danh điện tử      | MaDinhDanhDienTu       | VARCHAR(100)     | -                        | `MaDinhDanhDienTu`     | `str \| None` | -            | ❌ Chưa có  | Mã ĐDĐT                   |

---

## KIỂM TRA FRONTEND MAPPING

### Backend Endpoints Đã Có (8 API)

| STT | Backend Function                       | API Endpoint                                      | Module |
| --- | -------------------------------------- | ------------------------------------------------- | ------ |
| 1   | `get_co_cau_to_chuc()`                 | `/co-so-giao-duc/views/co-cau-to-chuc`            | CCTC   |
| 2   | `export_co_cau_to_chuc()`              | `/co-so-giao-duc/views/co-cau-to-chuc/excel`      | CCTC   |
| 3   | `import_co_cau_to_chuc()`              | `/co-so-giao-duc/co-cau-to-chuc`                  | CCTC   |
| 4   | `update_co_cau_to_chuc()`              | `/co-so-giao-duc/co-cau-to-chuc/{id}`             | CCTC   |
| 5   | `get_thong_tin_kiem_dinh_csgd()`       | `/co-so-giao-duc/views/thong-tin-kiem-dinh-csgd`   | TTKD   |
| 6   | `export_thong_tin_kiem_dinh_csgd()`    | `/co-so-giao-duc/views/thong-tin-kiem-dinh-csgd/excel` | TTKD |
| 7   | `import_thong_tin_kiem_dinh_csgd()`    | `/co-so-giao-duc/thong-tin-kiem-dinh-csgd`         | TTKD   |
| 8   | `update_thong_tin_kiem_dinh_csgd()`    | `/co-so-giao-duc/thong-tin-kiem-dinh-csgd/{id}`    | TTKD   |

### API Danh Mục Chưa Có Frontend Service

| STT | Danh Mục              | API Endpoint (đề xuất)                  | Cần thêm reference_service.ts |
| --- | --------------------- | --------------------------------------- | ----------------------------- |
| 1   | Tổ chức kiểm định     | `/danh-muc/to-chuc-kiem-dinh`           | ❌ Chưa có                     |
| 2   | Kết quả kiểm định     | `/danh-muc/ket-qua-kiem-dinh`           | ❌ Chưa có                     |
| 3   | Loại phòng ban        | `/danh-muc/loai-phong-ban`              | ❌ Chưa có                     |
| 4   | Trạng thái hoạt động  | `/danh-muc/trang-thai-hoat-dong`        | ❌ Chưa có                     |

---

## GHI CHÚ

### Thiếu Frontend App

> **⚠️ LƯU Ý**: Frontend app cho module Cơ Sở Giáo Dục **CHƯA CÓ**.
> Hiện tại chỉ có: `can-bo`, `nguoi-hoc`, `portal`, `tuyen-sinh`.
> Cần tạo app `co-so-giao-duc` + `reference_service.ts` để load danh mục dropdown cho form Add/Edit.

### Type Mapping (đúng kiểu)

| Backend Type  | Frontend Type         | Match |
| ------------- | --------------------- | ----- |
| `str`         | `string`              | ✅    |
| `str \| None` | `string \| undefined` | ✅    |
| `int`         | `number`              | ✅    |

---

## KẾT LUẬN

- **View 1 (ThongTinKiemDinh_CSGD)**: **6/6 cột** đã có Database + Backend, **0/6** có Frontend
- **View 2 (CoCauToChuc)**: **9/9 cột** đã có Database + Backend, **0/9** có Frontend
- **Type mapping** giữa Frontend và Backend đã **ĐÚNG KIỂU**
- **Thiếu**: Frontend app `co-so-giao-duc` + `reference_service.ts` để load danh mục dropdown

---

## NGUỒN THAM CHIẾU

- **Database**: `HEMIS-DWH-Database-Binh/sql_pg/co_so_giao_duc/tables/ThongTinKiemDinh.sql`
- **Database**: `HEMIS-DWH-Database-Binh/sql_pg/co_so_giao_duc/tables/CoCauToChuc.sql`
- **Database**: `HEMIS-DWH-Database-Binh/sql_pg/co_so_giao_duc/views/V_ThongTinKiemDinh.sql`
- **Database**: `HEMIS-DWH-Database-Binh/sql_pg/co_so_giao_duc/views/V_CoCauToChuc.sql`
- **Backend**: `HEMIS-DWH-Backend-Binh/app/modules/co_so_giao_duc/schemas.py`
- **Backend**: `HEMIS-DWH-Backend-Binh/app/api/v1/endpoints/co_so_giao_duc/views.py`
- **Excel Template**: `Export_CoSoGiaoDuc_1768273334241.xlsx` (Sheet: TTKD, CCTC)
- **Frontend Service**: ❌ Chưa có
- **Frontend UI**: ❌ Chưa có
