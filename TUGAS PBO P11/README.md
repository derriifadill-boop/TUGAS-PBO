# Refactoring Sistem Validasi Registrasi Mahasiswa
## Pelanggaran dalam Desain Awal (`ValidatorManager`)
### 1. Single Responsibility Principle (SRP) — Dilanggar  
Class `ValidatorManager` menangani:
- Validasi total SKS  
- Validasi prasyarat mata kuliah  
- Logika error handling & print  
→ **3 tanggung jawab dalam 1 class** → susah di-maintain & di-test.

### 2. Open/Closed Principle (OCP) — Dilanggar  
Untuk tambah validasi (misal: *jadwal bentrok*), harus:
- Masuk ke method `validate()`,
- Tambah `if/elif` baru,
- Ubah kode yang sudah stabil → **riskan bug & melanggar OCP**.

### 3. Dependency Inversion Principle (DIP) — Dilanggar  
- `ValidatorManager` bergantung pada **logika konkret** (hardcoded rules).  
- Tidak ada abstraksi → tidak bisa gampang diganti/di-mock untuk testing.

## Solusi Refactoring
- Buat abstraksi `IValidationRule`.  
- Tiap aturan jadi class terpisah (`SksLimitRule`, `PrerequisiteRule`, `JadwalBentrokRule`).  
- Gunakan `RegistrationService` sebagai koordinator (SRP).  
- Inject rule via constructor (DIP).  
- Tambah rule baru **tanpa ubah service** → **OCP terbukti**.