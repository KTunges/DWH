# BÁO CÁO KỸ THUẬT: MAPPING THÔNG TIN CHUNG CÁN BỘ (62 CỘT)

**Mục đích**: Mapping chi tiết giữa Database, Backend API, Frontend Service và Frontend UI. Bao gồm kiểm tra Frontend đã map đầy đủ chưa.

**Ngày cập nhật**: 18/01/2026

---

## THỐNG KÊ

| Thành phần             | Số lượng |
| ---------------------- | -------- |
| Tổng số cột            | 62       |
| Danh mục tham chiếu    | 22       |
| Frontend API Endpoints | 19       |
| Frontend Static Data   | 4        |
| **Thiếu mapping FE**   | **0**    |

---

## BẢNG MAPPING CHI TIẾT (62 CỘT)

| STT | CỘT IMPORT EXCEL                                             | CỘT DATABASE             | TYPE DB         | THAM CHIẾU DM                   | BACKEND FIELD              | TYPE API      | API DANH MỤC                                   | FE STATUS                              | FRONTEND UI (Header)                      |
| --- | ------------------------------------------------------------ | ------------------------ | --------------- | ------------------------------- | -------------------------- | ------------- | ---------------------------------------------- | -------------------------------------- | ----------------------------------------- |
| 1   | STT                                                          | ID                       | SERIAL PK       | -                               | `ID`                       | `int`         | -                                              | ✅                                      | STT                                       |
| 2   | Họ                                                           | Ho                       | VARCHAR(100)    | -                               | `Ho`                       | `str`         | -                                              | ✅                                      | Họ                                        |
| 3   | Tên                                                          | Ten                      | VARCHAR(50)     | -                               | `Ten`                      | `str`         | -                                              | ✅                                      | Tên                                       |
| 4   | Ngày sinh                                                    | NgaySinh                 | DATE            | -                               | `NgaySinh`                 | `str`         | -                                              | ✅                                      | Ngày sinh                                 |
| 5   | Số CCCD/ Hộ chiếu                                            | SoCCCD                   | VARCHAR(20) UQ  | -                               | `SoCCCD`                   | `str`         | -                                              | ✅                                      | Số CCCD/ Hộ chiếu                         |
| 6   | Mã cán bộ                                                    | MaCanBo                  | VARCHAR(50) UQ  | -                               | `MaCanBo`                  | `str \| None` | -                                              | ✅                                      | Mã cán bộ                                 |
| 7   | Quốc tịch                                                    | MaQuocTich               | VARCHAR(10) FK  | DM_QuocTich(Ma)                 | `QuocTich`                 | `str`         | /api/v1/danh-muc/quoc-tich                     | ✅ `getQuocTich()`                      | Quốc tịch                                 |
| 8   | Giới tính                                                    | MaGioiTinh               | VARCHAR(2) FK   | DM_GioiTinh(Ma)                 | `GioiTinh`                 | `str`         | /api/v1/danh-muc/gioi-tinh                     | ✅ `getGioiTinh()`                      | Giới tính                                 |
| 9   | Chức vụ công tác                                             | MaChucVu                 | VARCHAR(10) FK  | DM_ChucVu(Ma)                   | `ChucVuCongTac`            | `str`         | /api/v1/danh-muc/chuc-vu _(API CHƯA CÓ)_       | ✅ `DM_CHUC_VU` (static - bắt buộc)     | Chức vụ công tác                          |
| 10  | Chức danh khoa học                                           | MaChucDanhKhoaHoc        | INT FK          | DM_ChucDanhKhoaHoc(Ma)          | `ChucDanhKhoaHoc`          | `str \| None` | /api/v1/danh-muc/chuc-danh-khoa-hoc            | ✅ `getChucDanhKhoaHoc()`               | Chức danh khoa học                        |
| 11  | Trình độ đào tạo (Cao nhất)                                  | MaTrinhDoDaoTao          | INT FK          | DM_TrinhDoDaoTao(Ma)            | `TrinhDoDaoTao`            | `str`         | /api/v1/danh-muc/trinh-do-dao-tao              | ✅ `getTrinhDoDaoTao()`                 | Trình độ đào tạo (Cao nhất)               |
| 12  | Chuyên môn đào tạo                                           | MaChuyenMonDaoTao        | VARCHAR(20) FK  | DM_NganhDaoTao(Ma)              | `ChuyenMonDaoTao`          | `str \| None` | /api/v1/danh-muc/nganh-dao-tao                 | ✅ `getNganhDaoTao()`                   | Chuyên môn đào tạo                        |
| 13  | Bác sĩ/ Dược sĩ chuyên khoa I                                | BacSiChuyenKhoaI         | BOOLEAN         | -                               | `BacSiChuyenKhoaI`         | `str \| None` | -                                              | ✅                                      | Bác sĩ/ Dược sĩ chuyên khoa I             |
| 14  | Bác sĩ/ Dược sĩ chuyên khoa II                               | BacSiChuyenKhoaII        | BOOLEAN         | -                               | `BacSiChuyenKhoaII`        | `str \| None` | -                                              | ✅                                      | Bác sĩ/ Dược sĩ chuyên khoa II            |
| 15  | Số sổ bảo hiểm xã hội                                        | SoSoBaoHiem              | VARCHAR(50)     | -                               | `SoSoBaoHiem`              | `str \| None` | -                                              | ✅                                      | Số sổ bảo hiểm xã hội                     |
| 16  | Tỉnh/Thành phố nơi cư trú                                    | MaTinhCuTru              | INT FK          | DM_TinhThanhPho(ID)             | `TinhCuTru`                | `str \| None` | /api/v1/danh-muc/tinh-thanh-pho                | ✅ `getTinhThanhPho()`                  | Tỉnh/TP nơi cư trú                        |
| 17  | Xã/phường nơi cư trú                                         | MaXaPhuongCuTru          | INT FK          | DM_XaPhuong(ID)                 | `XaPhuongCuTru`            | `str \| None` | /api/v1/danh-muc/xa-phuong                     | ✅ `getAllXaPhuong()`                   | Xã/phường nơi cư trú                      |
| 18  | Email                                                        | Email                    | VARCHAR(100) UQ | -                               | `Email`                    | `str \| None` | -                                              | ✅                                      | Email                                     |
| 19  | Điện thoại                                                   | DienThoai                | VARCHAR(20)     | -                               | `DienThoai`                | `str \| None` | -                                              | ✅                                      | Điện thoại                                |
| 20  | Dân tộc                                                      | MaDanToc                 | INT FK          | DM_DanToc(Ma)                   | `DanToc`                   | `str`         | /api/v1/danh-muc/dan-toc                       | ✅ `getDanToc()`                        | Dân tộc                                   |
| 21  | Tôn giáo                                                     | MaTonGiao                | VARCHAR(2) FK   | DM_TonGiao(Ma)                  | `TonGiao`                  | `str \| None` | /api/v1/danh-muc/ton-giao                      | ✅ `getTonGiao()`                       | Tôn giáo                                  |
| 22  | Trạng thái làm việc                                          | MaTrangThaiCanBo         | INT FK          | DM_TrangThaiCanBo(Ma)           | `TrangThaiLamViec`         | `str`         | /api/v1/danh-muc/trang-thai-can-bo             | ✅ API + Fallback Static                | Trạng thái làm việc                       |
| 23  | Ngày chuyển trạng thái                                       | NgayChuyenTrangThai      | DATE            | -                               | `NgayChuyenTrangThai`      | `str \| None` | -                                              | ✅                                      | Ngày chuyển trạng thái                    |
| 24  | Số quyết định (Nghỉ hưu/Nghỉ việc/Chuyển đến...)             | SoQDTrangThai            | VARCHAR(100)    | -                               | `SoQDTrangThai`            | `str \| None` | -                                              | ✅                                      | Số quyết định                             |
| 25  | Ngày quyết định (Nghỉ hưu/Nghỉ việc/Chuyển đến...)           | NgayQDTrangThai          | DATE            | -                               | `NgayQDTrangThai`          | `str \| None` | -                                              | ✅                                      | Ngày quyết định                           |
| 26  | Hình thức chuyển đến                                         | HinhThucChuyenDen        | VARCHAR(200)    | -                               | `HinhThucChuyenDen`        | `str \| None` | -                                              | ✅                                      | Hình thức chuyển đến                      |
| 27  | Ngày kết thúc tạm nghỉ                                       | NgayKetThucTamNghi       | DATE            | -                               | `NgayKetThucTamNghi`       | `str \| None` | -                                              | ✅                                      | Ngày kết thúc tạm nghỉ                    |
| 28  | Chức danh nghề nghiệp                                        | MaChucDanhNgheNghiep     | INT FK          | DM_ChucDanhNgheNghiep(Ma)       | `ChucDanhNgheNghiep`       | `str`         | /api/v1/danh-muc/chuc-danh-nghe-nghiep         | ✅ `getChucDanhNgheNghiep()`            | Chức danh nghề nghiệp                     |
| 29  | Chức danh giảng viên                                         | MaChucDanhGiangVien      | INT FK          | DM_ChucDanhGiangVien(Ma)        | `ChucDanhGiangVien`        | `str \| None` | /api/v1/danh-muc/chuc-danh-giang-vien          | ✅ `getChucDanhGiangVien()`             | Chức danh giảng viên                      |
| 30  | Chức danh nghiên cứu khoa học                                | MaChucDanhNghienCuuKH    | VARCHAR(10) FK  | DM_ChucDanhNghienCuuKhoaHoc(Ma) | `ChucDanhNghienCuuKH`      | `str \| None` | /api/v1/danh-muc/chuc-danh-nghien-cuu-khoa-hoc | ✅ `getChucDanhNghienCuuKhoaHoc()`      | Chức danh nghiên cứu khoa học             |
| 31  | Mã ngạch/hạng công chức, viên chức                           | MaNgach                  | VARCHAR(20) FK  | DM_Ngach(Ma)                    | `Ngach`                    | `str \| None` | /api/v1/danh-muc/ngach                         | ✅ `getNgach()`                         | Mã ngạch/hạng công chức, viên chức        |
| 32  | Cơ quan công tác (Thành viên ngoài cơ sở)                    | CoQuanCongTac            | VARCHAR(500)    | -                               | `CoQuanCongTac`            | `str \| None` | -                                              | ✅                                      | Cơ quan công tác (Thành viên ngoài cơ sở) |
| 33  | Ngoại ngữ                                                    | MaNgoaiNgu               | VARCHAR(10) FK  | DM_NgoaiNgu(Ma)                 | `NgoaiNgu`                 | `str \| None` | /api/v1/danh-muc/ngoai-ngu                     | ✅ `getNgoaiNgu()`                      | Ngoại ngữ                                 |
| 34  | Khung năng lực ngoại ngữ                                     | MaKhungNangLucNN         | INT FK          | DM_KhungNangLucNgoaiNgu(Ma)     | `KhungNangLucNgoaiNgu`     | `str \| None` | /api/v1/danh-muc/khung-nang-luc-ngoai-ngu      | ✅ `getKhungNangLucNgoaiNgu()`          | Khung năng lực ngoại ngữ                  |
| 35  | Ngày tuyển dụng                                              | NgayTuyenDung            | DATE            | -                               | `NgayTuyenDung`            | `str`         | -                                              | ✅                                      | Ngày tuyển dụng                           |
| 36  | Trình độ lý luận chính trị                                   | MaTrinhDoLLCT            | VARCHAR(10) FK  | DM_TrinhDoLyLuanChinhTri(Ma)    | `TrinhDoLyLuanChinhTri`    | `str \| None` | /api/v1/danh-muc/trinh-do-ly-luan-chinh-tri    | ✅ `getTrinhDoLyLuanChinhTri()`         | Trình độ lý luận chính trị                |
| 37  | Trình độ quản lý nhà nước                                    | MaTrinhDoQLNN            | VARCHAR(10) FK  | DM_TrinhDoQuanLyNhaNuoc(Ma)     | `TrinhDoQuanLyNhaNuoc`     | `str \| None` | /api/v1/danh-muc/trinh-do-quan-ly-nha-nuoc     | ✅ `getTrinhDoQuanLyNhaNuoc()`          | Trình độ quản lý nhà nước                 |
| 38  | Trình độ tin học                                             | MaTrinhDoTinHoc          | VARCHAR(10) FK  | DM_TrinhDoTinHoc(Ma)            | `TrinhDoTinHoc`            | `str \| None` | /api/v1/danh-muc/trinh-do-tin-hoc              | ✅ `getTrinhDoTinHoc()`                 | Trình độ tin học                          |
| 39  | Chứng chỉ sư phạm giảng viên                                 | ChungChiSuPhamGV         | BOOLEAN         | -                               | `ChungChiSuPhamGV`         | `str \| None` | -                                              | ✅                                      | Chứng chỉ sư phạm giảng viên              |
| 40  | Ngày vào Đảng                                                | NgayVaoDang              | DATE            | -                               | `NgayVaoDang`              | `str \| None` | -                                              | ✅                                      | Ngày vào Đảng                             |
| 41  | Ngày vào Đảng chính thức                                     | NgayVaoDangChinhThuc     | DATE            | -                               | `NgayVaoDangChinhThuc`     | `str \| None` | -                                              | ✅                                      | Ngày vào Đảng chính thức                  |
| 42  | Ngày nhập ngũ                                                | NgayNhapNgu              | DATE            | -                               | `NgayNhapNgu`              | `str \| None` | -                                              | ✅                                      | Ngày nhập ngũ                             |
| 43  | Ngày xuất ngũ                                                | NgayXuatNgu              | DATE            | -                               | `NgayXuatNgu`              | `str \| None` | -                                              | ✅                                      | Ngày xuất ngũ                             |
| 44  | Thương binh hạng                                             | MaHangThuongBinh         | INT FK          | DM_HangThuongBinh(Ma)           | `HangThuongBinh`           | `str \| None` | /api/v1/danh-muc/hang-thuong-binh              | ✅ API + Fallback Static                | Thương binh hạng                          |
| 45  | Gia đình chính sách                                          | MaHoGiaDinhChinhSach     | INT FK          | DM_HoGiaDinhChinhSach(Ma)       | `HoGiaDinhChinhSach`       | `str \| None` | /api/v1/danh-muc/ho-gia-dinh-chinh-sach        | ✅ `DM_HO_GIA_DINH_CHINH_SACH` (static) | Gia đình chính sách                       |
| 46  | Là công chức                                                 | LaCongChuc               | BOOLEAN         | -                               | `LaCongChuc`               | `str \| None` | -                                              | ✅                                      | Là công chức                              |
| 47  | Là viên chức                                                 | LaVienChuc               | BOOLEAN         | -                               | `LaVienChuc`               | `str \| None` | -                                              | ✅                                      | Là viên chức                              |
| 48  | Có dạy môn Mác-Lênin                                         | CoDayMacLenin            | BOOLEAN         | -                               | `CoDayMacLenin`            | `str \| None` | -                                              | ✅                                      | Có dạy môn Mác-Lênin                      |
| 49  | Có dạy môn sư phạm                                           | CoDaySuPham              | BOOLEAN         | -                               | `CoDaySuPham`              | `str \| None` | -                                              | ✅                                      | Có dạy môn sư phạm                        |
| 50  | Số giấy phép lao động (GV nước ngoài)                        | SoGiayPhepLaoDong        | VARCHAR(100)    | -                               | `SoGiayPhepLaoDong`        | `str \| None` | -                                              | ✅                                      | Số giấy phép lao động (GV nước ngoài)     |
| 51  | Từ ngày (GV người nước ngoài)                                | GiayPhepTuNgay           | DATE            | -                               | `GiayPhepTuNgay`           | `str \| None` | -                                              | ✅                                      | Từ ngày (GV nước ngoài)                   |
| 52  | Đến ngày (GV người nước ngoài)                               | GiayPhepDenNgay          | DATE            | -                               | `GiayPhepDenNgay`          | `str \| None` | -                                              | ✅                                      | Đến ngày (GV nước ngoài)                  |
| 53  | Ngành tham gia đào tạo từ xa                                 | NganhThamGiaDTTX         | VARCHAR(200)    | -                               | `NganhThamGiaDTTX`         | `str \| None` | -                                              | ✅                                      | Ngành tham gia đào tạo từ xa              |
| 54  | Thời gian tham gia, hỗ trợ chuyên trách về ĐTTX (ngày/tháng) | ThoiGianHoTroDTTX        | VARCHAR(50)     | -                               | `ThoiGianHoTroDTTX`        | `str \| None` | -                                              | ✅                                      | Thời gian hỗ trợ ĐTTX (ngày/tháng)        |
| 55  | Thời gian tham gia ĐTTX/tuần (số giờ trung bình)             | ThoiGianThamGiaDTTXTuan  | VARCHAR(50)     | -                               | `ThoiGianThamGiaDTTXTuan`  | `str \| None` | -                                              | ✅                                      | Thời gian tham gia ĐTTX/tuần (giờ)        |
| 56  | Thâm niên công tác (Giảng viên thỉnh giảng)                  | ThamNienCongTac          | VARCHAR(50)     | -                               | `ThamNienCongTac`          | `str \| None` | -                                              | ✅                                      | Thâm niên công tác (GV thỉnh giảng)       |
| 57  | Tên doanh nghiệp (Giảng viên thỉnh giảng)                    | TenDoanhNghiepThinhGiang | VARCHAR(500)    | -                               | `TenDoanhNghiepThinhGiang` | `str \| None` | -                                              | ✅                                      | Tên doanh nghiệp (GV thỉnh giảng)         |
| 58  | Địa chỉ quản lý, hỗ trợ ĐTTX                                 | DiaChiHoTroDTTX          | VARCHAR(500)    | -                               | `DiaChiHoTroDTTX`          | `str \| None` | -                                              | ✅                                      | Địa chỉ quản lý, hỗ trợ ĐTTX              |
| 59  | Kinh nghiệm giảng dạy                                        | KinhNghiemGiangDay       | VARCHAR(500)    | -                               | `KinhNghiemGiangDay`       | `str \| None` | -                                              | ✅                                      | Kinh nghiệm giảng dạy                     |
| 60  | GV đáp ứng điều 5 mục 5 thông tư số 03/2022/TT-BGDĐT         | DapUngThongTu03          | BOOLEAN         | -                               | `DapUngThongTu03`          | `str \| None` | -                                              | ✅                                      | GV đáp ứng điều 5 mục 5 TT 03/2022        |
| 61  | Có chỗ làm việc riêng (>= 6m2)                               | CoChoLamViecRieng        | BOOLEAN         | -                               | `CoChoLamViecRieng`        | `str \| None` | -                                              | ✅                                      | Có chỗ làm việc riêng (>= 6m2)            |
| 62  | Tên ngành, chuyên môn ghi trên văn bằng                      | TenNganhVanBang          | VARCHAR(500)    | -                               | `TenNganhVanBang`          | `str`         | -                                              | ✅                                      | Tên ngành, chuyên môn ghi trên văn bằng   |

---

## KIỂM TRA FRONTEND MAPPING

### Endpoints Đã Map (19 API + 4 Static = 23)

| STT | Frontend Function                    | API Endpoint                              | STT Cột |
| --- | ------------------------------------ | ----------------------------------------- | ------- |
| 1   | `getGioiTinh()`                      | `/danh-muc/gioi-tinh`                     | 8       |
| 2   | `getDanToc()`                        | `/danh-muc/dan-toc`                       | 20      |
| 3   | `getQuocTich()`                      | `/danh-muc/quoc-tich`                     | 7       |
| 4   | `getTonGiao()`                       | `/danh-muc/ton-giao`                      | 21      |
| 5   | `getLoaiKhuyetTat()`                 | `/danh-muc/loai-khuyet-tat`               | N/A     |
| 6   | `getTinhThanhPho()`                  | `/danh-muc/tinh-thanh-pho`                | 16      |
| 7   | `getAllXaPhuong()`                   | `/danh-muc/xa-phuong`                     | 17      |
| 8   | `getLoaiHopDong()`                   | `/danh-muc/loai-hop-dong`                 | N/A     |
| 9   | `getLoaiKyLuat()`                    | `/danh-muc/loai-ky-luat-can-bo`           | N/A     |
| 10  | `getChucDanhNgheNghiep()`            | `/danh-muc/chuc-danh-nghe-nghiep`         | 28      |
| 11  | `getTrinhDoDaoTao()`                 | `/danh-muc/trinh-do-dao-tao`              | 11      |
| 12  | `getNgach()`                         | `/danh-muc/ngach`                         | 31      |
| 13  | `getNgoaiNgu()`                      | `/danh-muc/ngoai-ngu`                     | 33      |
| 14  | `getChucDanhKhoaHoc()`               | `/danh-muc/chuc-danh-khoa-hoc`            | 10      |
| 15  | `getChucDanhGiangVien()`             | `/danh-muc/chuc-danh-giang-vien`          | 29      |
| 16  | `getTrinhDoLyLuanChinhTri()`         | `/danh-muc/trinh-do-ly-luan-chinh-tri`    | 36      |
| 17  | `getTrinhDoQuanLyNhaNuoc()`          | `/danh-muc/trinh-do-quan-ly-nha-nuoc`     | 37      |
| 18  | `getTrinhDoTinHoc()`                 | `/danh-muc/trinh-do-tin-hoc`              | 38      |
| 19  | `getNganhDaoTao()`                   | `/danh-muc/nganh-dao-tao`                 | 12      |
| 20  | `getChucDanhNghienCuuKhoaHoc()`      | `/danh-muc/chuc-danh-nghien-cuu-khoa-hoc` | 30      |
| 21  | `getKhungNangLucNgoaiNgu()`          | `/danh-muc/khung-nang-luc-ngoai-ngu`      | 34      |
| 22  | `DM_CHUC_VU` (static)                | /api/v1/danh-muc/chuc-vu _(CHƯA CÓ)_      | 9       |
| 23  | `DM_TRANG_THAI_CAN_BO` (static)      | -                                         | 22      |
| 24  | `DM_HANG_THUONG_BINH` (static)       | -                                         | 44      |
| 25  | `DM_HO_GIA_DINH_CHINH_SACH` (static) | -                                         | 45      |

---

## GHI CHÚ

### API Danh Mục Chức Vụ

> **⚠️ LƯU Ý**: API `/api/v1/danh-muc/chuc-vu` **CHƯA CÓ** trên Backend.
> Frontend đang sử dụng static data `DM_CHUC_VU` để fallback.

### Type Mapping (đúng kiểu)

| Backend Type  | Frontend Type         | Match |
| ------------- | --------------------- | ----- |
| `str`         | `string`              | ✅    |
| `str \| None` | `string \| undefined` | ✅    |
| `int`         | `number`              | ✅    |

---

## KẾT LUẬN

- **62/62 cột** đã được Frontend map đầy đủ
- **Cột Frontend UI** đã được thêm để tracking tên hiển thị trong UI
- **1 API thiếu**: `/api/v1/danh-muc/chuc-vu` - Frontend đang dùng static data
- **Type mapping** giữa Frontend và Backend đã **ĐÚNG KIỂU**

---

## NGUỒN THAM CHIẾU

- **Database**: `HEMIS-DWH-Database/sql_pg/can_bo/tables/CanBo.sql`
- **Backend**: `Data_warehouse_API_Ty/app/modules/can_bo/schemas.py`
- **Frontend Service**: `HEMIS-DWH-Frontend/apps/can-bo/src/modules/can_bo/services/reference_service.ts`
- **Frontend UI**: `HEMIS-DWH-Frontend/apps/can-bo/src/modules/can_bo/components/views/ThongTinCanBoTable.tsx`
