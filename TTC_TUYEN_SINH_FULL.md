# BÁO CÁO KỸ THUẬT: MAPPING MODULE TUYỂN SINH (28 CỘT)

**Mục đích**: Mapping chi tiết giữa Database, Backend API, Frontend Service và Frontend UI. Bao gồm kiểm tra Frontend đã map đầy đủ chưa.

**Ngày cập nhật**: 21/01/2026

---

## THỐNG KÊ

| Thành phần             | Số lượng |
| ---------------------- | -------- |
| Tổng số cột            | 28       |
| Danh mục tham chiếu    | 7        |
| Frontend API Endpoints | 8        |
| Frontend Static Data   | 0        |
| **Thiếu mapping FE**   | **2**    |

---

## BẢNG MAPPING CHI TIẾT: V_ChiTieuTuyenSinh (5 CỘT)

| STT | CỘT IMPORT EXCEL    | CỘT DATABASE    | TYPE DB         | THAM CHIẾU DM     | BACKEND FIELD     | TYPE API | API DANH MỤC                   | FE STATUS           | FRONTEND UI (Header)  |
| --- | ------------------- | --------------- | --------------- | ----------------- | ----------------- | -------- | ------------------------------ | ------------------- | --------------------- |
| 1   | STT                 | ID              | SERIAL PK       | -                 | `ID`              | `int`    | -                              | ✅                   | STT                   |
| 2   | Loại hình đào tạo   | LoaiHinhDaoTao  | VARCHAR (JOIN)  | DM_LoaiHinhDaoTao | `LoaiHinhDaoTao`  | `str`    | (FROM JOIN)                    | ✅ `loaihinhdaotao`  | Loại hình đào tạo     |
| 3   | Mã ngành đào tạo    | MaNganhDaoTao   | VARCHAR(20) FK  | DM_NganhDaoTao    | `MaNganhDaoTao`   | `str`    | /api/v1/danh-muc/nganh-dao-tao | ✅ `manganhdaotao`   | Mã ngành đào tạo      |
| 4   | Năm                 | Nam             | INT             | -                 | `Nam`             | `int`    | -                              | ✅ `nam`             | Năm                   |
| 5   | Chỉ tiêu            | ChiTieu         | INT             | -                 | `ChiTieu`         | `int`    | -                              | ✅ `chitieu`         | Chỉ tiêu              |

---

## BẢNG MAPPING CHI TIẾT: V_DuLieuTrungTuyen (23 CỘT)

| STT | CỘT IMPORT EXCEL                                    | CỘT DATABASE              | TYPE DB            | THAM CHIẾU DM         | BACKEND FIELD             | TYPE API        | API DANH MỤC                           | FE STATUS                       | FRONTEND UI (Header)   |
| --- | --------------------------------------------------- | ------------------------- | ------------------ | --------------------- | ------------------------- | --------------- | -------------------------------------- | ------------------------------- | ---------------------- |
| 1   | STT                                                 | ID                        | SERIAL PK          | -                     | `ID`                      | `int`           | -                                      | ✅                               | STT                    |
| 2   | Số CCCD/Hộ chiếu                                    | SoCCCD                    | VARCHAR(20) UQ     | -                     | `SoCCCD`                  | `str \| None`   | -                                      | ✅ `socccd`                      | CCCD                   |
| 3   | Họ và tên                                           | HoVaTen                   | VARCHAR(200)       | -                     | `HoVaTen`                 | `str \| None`   | -                                      | ✅ `hovaten`                     | Họ và tên              |
| 4   | Mã tuyển sinh                                       | MaTuyenSinh               | VARCHAR(50) UQ     | -                     | `MaTuyenSinh`             | `str \| None`   | -                                      | ✅ `matuyensinh`                 | Mã Tuyển Sinh          |
| 5   | Mã chương trình đào tạo                             | MaChuongTrinhDaoTao       | VARCHAR(50) FK     | ChuongTrinhDaoTao     | `MaChuongTrinhDaoTao`     | `str \| None`   | -                                      | ✅ `machuongtrinhdaotao`         | Mã CTĐT                |
| 6   | Khóa đào tạo trúng tuyển                            | KhoaDaoTaoTrungTuyen      | VARCHAR(50)        | -                     | `KhoaDaoTaoTrungTuyen`    | `str \| None`   | -                                      | ✅ `khoadaotaotrungtuyen`        | Khóa                   |
| 7   | Đối tượng tuyển sinh                                | DoiTuongTuyenSinh         | JOIN → TenDoiTuong | DM_DoiTuongDauVao     | `DoiTuongTuyenSinh`       | `str \| None`   | /api/v1/danh-muc/doi-tuong-dau-vao     | ✅ `doituongtuyensinh`           | Đối tượng TS           |
| 8   | Hình thức tuyển sinh                                | HinhThucTuyenSinh         | JOIN → TenHinhThuc | DM_HinhThucTuyenSinh  | `HinhThucTuyenSinh`       | `str \| None`   | /api/v1/danh-muc/hinh-thuc-tuyen-sinh  | ✅ `hinhthuctuyensinh`           | Hình thức TS           |
| 9   | Đối tượng ưu tiên                                   | DoiTuongUuTien            | JOIN → TenDoiTuong | DM_DoiTuongUuTien     | `DoiTuongUuTien`          | `str \| None`   | /api/v1/danh-muc/doi-tuong-uu-tien     | ✅ `doituonguutien`              | ⚠️ Thiếu header        |
| 10  | Khu vực tuyển sinh                                  | KhuVucTuyenSinh           | JOIN → TenKhuVuc   | DM_KhuVucTuyenSinh    | `KhuVucTuyenSinh`         | `str \| None`   | /api/v1/danh-muc/khu-vuc-tuyen-sinh    | ✅ `khuvuctuyensinh`             | Khu vực                |
| 11  | Trường THPT                                         | TruongTHPT                | VARCHAR(500)       | -                     | `TruongTHPT`              | `str \| None`   | -                                      | ✅ `truongthpt`                  | Trường THPT            |
| 12  | Tổ hợp môn trúng tuyển                              | ToHopMonTrungTuyen        | VARCHAR(200)       | -                     | `ToHopMonTrungTuyen`      | `str \| None`   | -                                      | ⚠️ Thiếu UI cell                | Tổ hợp                 |
| 13  | Điểm môn 1                                          | DiemMon1                  | DECIMAL(4,2)       | -                     | `DiemMon1`                | `float \| None` | -                                      | ✅ `diemmon1`                    | Đ1                     |
| 14  | Điểm môn 2                                          | DiemMon2                  | DECIMAL(4,2)       | -                     | `DiemMon2`                | `float \| None` | -                                      | ✅ `diemmon2`                    | Đ2                     |
| 15  | Điểm môn 3                                          | DiemMon3                  | DECIMAL(4,2)       | -                     | `DiemMon3`                | `float \| None` | -                                      | ✅ `diemmon3`                    | Đ3                     |
| 16  | Điểm ưu tiên                                        | DiemUuTien                | DECIMAL(4,2)       | -                     | `DiemUuTien`              | `float \| None` | -                                      | ✅ `diemuutien`                  | Đ.Ưu tiên              |
| 17  | Tổng điểm xét tuyển                                 | TongDiemXetTuyen          | DECIMAL(5,2)       | -                     | `TongDiemXetTuyen`        | `float \| None` | -                                      | ✅ `tongdiemxettuyen`            | Tổng                   |
| 18  | Số quyết định trúng tuyển                           | SoQuyetDinhTrungTuyen     | VARCHAR(100)       | -                     | `SoQuyetDinhTrungTuyen`   | `str \| None`   | -                                      | ✅ `soquyetdinhtrungtuyen`       | Số QĐ                  |
| 19  | Ngày ban hành QĐ trúng tuyển                        | NgayBanHanhQDTrungTuyen   | DATE→DD/MM/YYYY    | -                     | `NgayBanHanhQDTrungTuyen` | `str \| None`   | -                                      | ✅ `ngaybanhanhqdtrungtuyen`     | Ngày BH                |
| 20  | Chương trình đào tạo đã tốt nghiệp trình độ đại học | MaCTDTTotNghiepDaiHoc     | VARCHAR(50)        | -                     | `MaCTDTTotNghiepDaiHoc`   | `str \| None`   | -                                      | ✅ `mactdttotnghiepdaihoc`       | CT ĐT ĐH               |
| 21  | Ngành đã tốt nghiệp trình độ đại học                | NganhTotNghiepDaiHoc      | VARCHAR(20)        | DM_NganhDaoTao        | `NganhTotNghiepDaiHoc`    | `str \| None`   | /api/v1/danh-muc/nganh-dao-tao         | ✅ `nganhtotnghiepdaihoc`        | Ngành TN ĐH            |
| 22  | Chương trình đào tạo đã tốt nghiệp trình độ thạc sĩ | MaCTDTTotNghiepThacSi     | VARCHAR(50)        | -                     | `MaCTDTTotNghiepThacSi`   | `str \| None`   | -                                      | ✅ `mactdttotnghiepthacsi`       | CT ĐT Thạc sĩ          |
| 23  | Ngành đã tốt nghiệp trình độ thạc sĩ                | NganhTotNghiepThacSi      | VARCHAR(20)        | DM_NganhDaoTao        | `NganhTotNghiepThacSi`    | `str \| None`   | /api/v1/danh-muc/nganh-dao-tao         | ✅ `nganhtotnghiepthacsi`        | Ngành TN Thạc sĩ       |

---

## KIỂM TRA FRONTEND MAPPING

### Endpoints Đã Map (8 API)

| STT | Frontend Function     | API Endpoint                            | STT Cột |
| --- | --------------------- | --------------------------------------- | ------- |
| 1   | `getChiTieuList()`    | `/tuyen-sinh/views/chi-tieu-tuyen-sinh` | View 1  |
| 2   | `createChiTieu()`     | `/tuyen-sinh/chi-tieu`                  | View 1  |
| 3   | `updateChiTieu()`     | `/tuyen-sinh/chi-tieu/{id}`             | View 1  |
| 4   | `deleteChiTieu()`     | `/tuyen-sinh/chi-tieu/{id}`             | View 1  |
| 5   | `getTrungTuyenList()` | `/tuyen-sinh/views/du-lieu-trung-tuyen` | View 2  |
| 6   | `createTrungTuyen()`  | `/tuyen-sinh/trung-tuyen`               | View 2  |
| 7   | `updateTrungTuyen()`  | `/tuyen-sinh/trung-tuyen/{id}`          | View 2  |
| 8   | `deleteTrungTuyen()`  | `/tuyen-sinh/trung-tuyen/{id}`          | View 2  |

### API Danh Mục Chưa Có Frontend Service

| STT | Danh Mục              | API Endpoint                         | Cần thêm reference_service.ts |
| --- | --------------------- | ------------------------------------ | ----------------------------- |
| 1   | Đối tượng đầu vào     | `/danh-muc/doi-tuong-dau-vao`        | ❌ Chưa có                    |
| 2   | Hình thức tuyển sinh  | `/danh-muc/hinh-thuc-tuyen-sinh`     | ❌ Chưa có                    |
| 3   | Đối tượng ưu tiên     | `/danh-muc/doi-tuong-uu-tien`        | ❌ Chưa có                    |
| 4   | Khu vực tuyển sinh    | `/danh-muc/khu-vuc-tuyen-sinh`       | ❌ Chưa có                    |

---

## GHI CHÚ

### Thiếu reference_service.ts

> **⚠️ LƯU Ý**: Frontend Tuyển Sinh **CHƯA CÓ** `reference_service.ts`.
> Cần thêm file này để load danh mục dropdown cho form Add/Edit.

### Type Mapping (đúng kiểu)

| Backend Type    | Frontend Type         | Match |
| --------------- | --------------------- | ----- |
| `str`           | `string`              | ✅    |
| `str \| None`   | `string \| undefined` | ✅    |
| `int`           | `number`              | ✅    |
| `float \| None` | `number \| undefined` | ✅    |

---

## KẾT LUẬN

- **View 1 (ChiTieuTuyenSinh)**: **5/5 cột** đã được Frontend map đầy đủ
- **View 2 (DuLieuTrungTuyen)**: **21/23 cột** đã map đầy đủ, **2 cột** thiếu UI
- **Type mapping** giữa Frontend và Backend đã **ĐÚNG KIỂU**
- **Thiếu**: `reference_service.ts` để load danh mục dropdown

---

## NGUỒN THAM CHIẾU

- **Database**: `HEMIS-DWH-Database/sql_pg/tuyen_sinh/views/V_ChiTieuTuyenSinh.sql`
- **Database**: `HEMIS-DWH-Database/sql_pg/tuyen_sinh/views/V_DuLieuTrungTuyen.sql`
- **Backend**: `HEMIS-DWH-Backend/app/modules/tuyen_sinh/schemas.py`
- **Frontend Service**: `apps/tuyen-sinh/src/modules/tuyen_sinh/services/chi_tieu_service.ts`
- **Frontend Service**: `apps/tuyen-sinh/src/modules/tuyen_sinh/services/trung_tuyen_service.ts`
- **Frontend UI**: `apps/tuyen-sinh/src/modules/tuyen_sinh/components/views/ChiTieuTable.tsx`
- **Frontend UI**: `apps/tuyen-sinh/src/modules/tuyen_sinh/components/views/TrungTuyenTable.tsx`
