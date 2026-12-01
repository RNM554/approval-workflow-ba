# Relational Database Architecture

- **RDBMS:** Microsoft SQL Server

## Core Entities & Relationships

### 1. Organization, User & Access Management
- **PhongBan** (Departments):
  - **PK:** `MaPhongBan` (`INT`)
  - **Attributes:** `TenPhongBan` (`NVARCHAR(255)`), `TrangThai` (`BIT`)
  - **FK:** `MaPhongBanCha` (`INT`, self-referencing `PhongBan.MaPhongBan` for hierarchical organization tree)
- **ChucDanh** (Job Titles):
  - **PK:** `MaChucDanh` (`INT`)
  - **Attributes:** `TenChucDanh` (`NVARCHAR(255)`)
- **VaiTro** (Roles):
  - **PK:** `MaVaiTro` (`INT`)
  - **Attributes:** `TenVaiTro` (`NVARCHAR(255)`)
- **NguoiDung** (Users):
  - **PK:** `MaNguoiDung` (`INT`)
  - **Attributes:** `TenDangNhap` (`NVARCHAR(255)`), `HoTen` (`NVARCHAR(255)`), `Email` (`NVARCHAR(255)`), `MatKhau` (`NVARCHAR(255)`), `TrangThai` (`BIT`)
  - **FK:** `MaPhongBan` (`INT` -> `PhongBan.MaPhongBan`), `MaChucDanh` (`INT` -> `ChucDanh.MaChucDanh`), `MaNguoiQuanLy` (`INT`, self-referencing `NguoiDung.MaNguoiDung`)
- **NguoiDungVaiTro** (User - Role Junction):
  - **Composite PK / FK:** `MaNguoiDung` (`INT` -> `NguoiDung.MaNguoiDung`), `MaVaiTro` (`INT` -> `VaiTro.MaVaiTro`)
  - **Relationship:** Many-to-Many mapping between `NguoiDung` and `VaiTro`.

### 2. Workflow Configuration
- **LoaiDeNghi** (Request Types):
  - **PK:** `MaLoai` (`INT`)
  - **Attributes:** `TenLoai` (`NVARCHAR(255)`), `MaKyThuat` (`NVARCHAR(50)`), `TrangThaiSuDung` (`BIT`)
- **QuyTrinhPheDuyet** (Approval Workflows):
  - **PK:** `MaQuyTrinh` (`INT`)
  - **Attributes:** `TenQuyTrinh` (`NVARCHAR(255)`), `PhienBan` (`INT`), `TrangThaiApDung` (`BIT`)
  - **FK:** `MaLoai` (`INT` -> `LoaiDeNghi.MaLoai`)
- **BuocQuyTrinh** (Workflow Steps):
  - **PK:** `MaBuoc` (`INT`)
  - **Attributes:** `TenBuoc` (`NVARCHAR(255)`), `ThuTuBuoc` (`INT`), `ThoiHanXuLyGio` (`INT`), `DieuKienApDung` (`NVARCHAR(255)`)
  - **FK:** `MaQuyTrinh` (`INT` -> `QuyTrinhPheDuyet.MaQuyTrinh`), `MaNguoiDung` (`INT` -> `NguoiDung.MaNguoiDung`)

### 3. Request Processing (Transactional Data)
- **HoSoDeNghi** (Requests):
  - **PK:** `MaHoSo` (`INT`)
  - **Attributes:** `SoHoSo` (`NVARCHAR(255)`), `TrangThai` (`NVARCHAR(50)`), `NoiDung` (`NVARCHAR(MAX)`), `NgayBatDau` (`DATE`), `NgayKetThuc` (`DATE`), `DiaDiem` (`NVARCHAR(255)`), `KinhPhi` (`FLOAT`), `NgayTao` (`DATETIME2(7)`)
  - **FK:** `MaLoai` (`INT` -> `LoaiDeNghi.MaLoai`), `MaQuyTrinh` (`INT` -> `QuyTrinhPheDuyet.MaQuyTrinh`), `MaBuoc` (`INT` -> `BuocQuyTrinh.MaBuoc`), `MaNguoiDung` (`INT` -> `NguoiDung.MaNguoiDung`)
- **BuocXuLyHoSo** (Request Processing Steps / Approval Actions):
  - **PK:** `MaBuocXuLy` (`INT`)
  - **Attributes:** `ThoiDiemNhan` (`DATETIME2(7)`), `HanXuLy` (`DATETIME2(7)`), `ThoiDiemHoanTat` (`DATETIME2(7)`), `KetQua` (`NVARCHAR(50)`), `YKien` (`NVARCHAR(MAX)`), `ThoiGianXuLyGio` (`FLOAT`), `QuaHan` (`BIT`)
  - **FK:** `MaHoSo` (`INT` -> `HoSoDeNghi.MaHoSo`), `MaBuoc` (`INT` -> `BuocQuyTrinh.MaBuoc`), `MaNguoiDung` (`INT` -> `NguoiDung.MaNguoiDung`)
- **LichSuXuLy** (Audit Trail / Processing History):
  - **PK:** `MaDong` (`INT`)
  - **Attributes:** `NoiDung` (`NVARCHAR(MAX)`), `ThoiDiem` (`DATETIME2(7)`)
  - **FK:** `MaHoSo` (`INT` -> `HoSoDeNghi.MaHoSo`), `MaNguoiDung` (`INT` -> `NguoiDung.MaNguoiDung`)
- **TepDinhKem** (Attachments):
  - **PK:** `MaTep` (`INT`)
  - **Attributes:** `TenTep` (`NVARCHAR(255)`), `LoaiTep` (`NVARCHAR(100)`), `KichThuoc` (`INT`), `DuLieuTep` (`VARBINARY(MAX)`), `NgayTaiLen` (`DATETIME2(7)`)
  - **Note:** File binary content is stored directly in SQL Server using `VARBINARY(MAX)`.
- **DeNghiDinhKem** (Request - Attachment Junction):
  - **Composite PK / FK:** `MaHoSo` (`INT` -> `HoSoDeNghi.MaHoSo`), `MaTep` (`INT` -> `TepDinhKem.MaTep`)
  - **Relationship:** Many-to-Many mapping between `HoSoDeNghi` and `TepDinhKem`.

## Key Relationship Summary
- `PhongBan` -> `PhongBan` (1:N tự tham chiếu qua `MaPhongBanCha`)
- `PhongBan` -> `NguoiDung` (1:N qua `MaPhongBan`)
- `ChucDanh` -> `NguoiDung` (1:N qua `MaChucDanh`)
- `NguoiDung` -> `NguoiDung` (1:N tự tham chiếu qua `MaNguoiQuanLy`)
- `NguoiDung` <-> `VaiTro` (N:N thông qua `NguoiDungVaiTro`)
- `LoaiDeNghi` -> `QuyTrinhPheDuyet` (1:N qua `MaLoai`)
- `QuyTrinhPheDuyet` -> `BuocQuyTrinh` (1:N qua `MaQuyTrinh`)
- `NguoiDung` -> `BuocQuyTrinh` (1:N qua `MaNguoiDung`)
- `LoaiDeNghi` -> `HoSoDeNghi` (1:N qua `MaLoai`)
- `QuyTrinhPheDuyet` -> `HoSoDeNghi` (1:N qua `MaQuyTrinh`)
- `BuocQuyTrinh` -> `HoSoDeNghi` (1:N qua `MaBuoc`)
- `NguoiDung` -> `HoSoDeNghi` (1:N qua `MaNguoiDung`)
- `HoSoDeNghi` -> `BuocXuLyHoSo` (1:N qua `MaHoSo`)
- `BuocQuyTrinh` -> `BuocXuLyHoSo` (1:N qua `MaBuoc`)
- `NguoiDung` -> `BuocXuLyHoSo` (1:N qua `MaNguoiDung`)
- `HoSoDeNghi` -> `LichSuXuLy` (1:N qua `MaHoSo`)
- `NguoiDung` -> `LichSuXuLy` (1:N qua `MaNguoiDung`)
- `HoSoDeNghi` <-> `TepDinhKem` (N:N thông qua `DeNghiDinhKem`)
