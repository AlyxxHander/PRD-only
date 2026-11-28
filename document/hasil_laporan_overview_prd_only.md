# Laporan Audit Teknis & UX (Technical & UX Overview)
## Calosa Laptop & Gadget Store — Web Catalog & Comparison Experience

**Auditor:** Senior QA Engineer & Software Auditor  
**Tanggal Audit:** 28 November 2026  
**Cakupan Audit:** Analisis statis & *code-path tracing* terhadap seluruh kode sumber aktual pada repositori (`routes/web.php`, `resources/js/`, konfigurasi Vite/Tailwind/TypeScript, skrip pengujian, dan dataset lokal) tanpa melakukan perubahan kode apa pun.  
**Verifikasi Build/Type Check:** `npm.cmd run types:check` (`tsc --noEmit`) **LULUS** (exit code `0`, 0 error).

---

## 1. Ringkasan Arsitektur & Struktur Kode

### 1.1 Daftar File Utama
Aplikasi dibangun menggunakan arsitektur **Laravel + Inertia.js + React (TypeScript `.tsx`) + Tailwind CSS v4 + Vite**. Berkas inti aplikasi Calosa Store meliputi:

| Kategori | Path Berkas | Fungsi Singkat |
| :--- | :--- | :--- |
| **Routing & Entry** | `routes/web.php` | Mendefinisikan 3 rute web: `/` (`CatalogPage`), `/product/{id}` (`ProductDetailPage`), dan `/compare` (`ComparePage`). |
| | `resources/js/app.tsx` | Inisialisasi `createInertiaApp` dengan *persistent layout* default `AppLayout` untuk seluruh halaman, dibungkus `TooltipProvider` dan `Toaster`. |
| **Layout & Styling** | `resources/js/layouts/AppLayout.tsx` | Layout utama *desktop-first* (`max-w-[1440px]`), menyediakan `CompareProvider`, `FilterProvider`, *toast alert*, *sticky header* (logo, `SearchBar` tunggal, navigasi), footer, dan `FloatingCompareTray`. |
| | `resources/css/app.css` | Konfigurasi Tailwind CSS v4 (`@theme` warna `brand-*`, `accent-*`, breakpoint `desktop`/`wide`, token desain) dan utilitas CSS (`custom-scrollbar`, `animate-fadeIn`, `animate-slideUp`, `animate-slideDown`). |
| **Data & Tipe** | `resources/js/types/product.ts` | Definisi tipe TypeScript: `Category`, `BranchLocation`, `Product`, dan `FilterState`. |
| | `resources/js/data/dummyProducts.ts` | Dataset lokal: konstanta `BRANCHES`, `CATEGORIES`, dan array `DUMMY_PRODUCTS`. |
| **State Management** | `resources/js/contexts/FilterContext.tsx` | Mengelola state pencarian/filter dan melakukan penyaringan *realtime* `DUMMY_PRODUCTS` di sisi klien. |
| | `resources/js/contexts/CompareContext.tsx` | Mengelola antrean perbandingan produk (maks. 3 item), persistensi `localStorage`, dan `toastMessage`. |
| **Halaman (Pages)** | `resources/js/pages/CatalogPage.tsx` | Halaman katalog utama dengan tata letak 2 kolom (`FilterSidebar` + `ActiveFilterChips` + Grid `ProductCard` / *empty state*). |
| | `resources/js/pages/ProductDetailPage.tsx` | Halaman detail produk (breadcrumb, `ImageWithFallback`, harga, tombol compare sinkron, garansi, cabang, deskripsi, `SpecTable`, dan penanganan ID tidak ditemukan). |
| | `resources/js/pages/ComparePage.tsx` | Halaman perbandingan (`/compare`) yang merender `EmptyCompareState` atau `CompareTable`. |
| **Komponen Katalog** | `resources/js/components/catalog/SearchBar.tsx` | *Single search bar* di header dengan *debounce* 350ms, indikator loading, tombol *clear*, dan *keyboard handler* (`Enter`, `Escape`). |
| | `resources/js/components/catalog/AutocompleteDropdown.tsx` | Dropdown saran kategori/merek dan pratinjau maksimal 4 produk + CTA "Lihat semua hasil". |
| | `resources/js/components/catalog/FilterSidebar.tsx` | Sidebar *sticky* kiri (`w-[280px]`) berisi filter Kategori, Cabang Toko, Rentang Harga, dan Merek. |
| | `resources/js/components/catalog/PriceRangeFilter.tsx` | Input Harga Minimum dan Maksimum dengan format ribuan Indonesia, *debounce* 400ms, dan tombol "Terapkan Harga". |
| | `resources/js/components/catalog/ActiveFilterChips.tsx` | Menampilkan jumlah hasil (`totalResults`), daftar chip filter aktif yang dapat dihapus satuan, dan tombol "Reset Semua Filter". |
| | `resources/js/components/catalog/ProductCard.tsx` | Kartu produk katalog dengan gambar/placeholder, badge kategori, merek, jumlah cabang, judul maksimal 2 baris, `highlightSpecs`, harga, tombol toggle compare, dan link detail. |
| | `resources/js/components/catalog/ImageWithFallback.tsx` | Komponen gambar yang otomatis menampilkan placeholder *"Gambar belum tersedia"* jika `src === null` atau gagal muat (`onError`). |
| | `resources/js/components/catalog/SpecTable.tsx` | Tabel spesifikasi *key-value* dengan *zebra striping*. |
| **Komponen Compare** | `resources/js/components/compare/FloatingCompareTray.tsx` | Bilah mengambang di bagian bawah layar untuk memantau produk terpilih, menghapus item, mengosongkan daftar, dan navigasi ke `/compare`. |
| | `resources/js/components/compare/EmptyCompareState.tsx` | Tampilan edukatif saat 0 produk dipilih beserta panduan 3 langkah dan CTA ke katalog. |
| | `resources/js/components/compare/CompareTable.tsx` | Tabel perbandingan hingga 3 kolom berdampingan, *slot* kosong interaktif, fallback `— Tidak tersedia`, dan fitur toggle *"Soroti Perbedaan Spesifikasi"*. |
| **QA & Konfigurasi** | `scripts/verify-acceptance-criteria.ts` | Skrip verifikasi otomatis dataset dan logika dasar PRD. |
| | `package.json`, `tsconfig.json`, `vite.config.ts` | Konfigurasi dependensi, skrip (`types:check`, `test:ac`, `build`), compiler TypeScript, dan bundler Vite. |

### 1.2 Katalog Data Dummy
Berdasarkan inspeksi `resources/js/data/dummyProducts.ts` dan `resources/js/types/product.ts`:
- **Jumlah Total Produk:** **12 produk** (`lap-01` s/d `lap-03`, `komp-01` s/d `komp-03`, `aks-01` s/d `aks-03`, `tab-01` s/d `tab-03`).
- **Pembagian Kategori:**
  - Tipe `Category` dan konstanta `CATEGORIES` mendefinisikan **15 kategori**: `Notebook`, `Smartphone`, `Printer`, `Projector`, `Flashdisk`, `Tablet`, `Webcam`, `Smartwatch`, `Accessories`, `Mouse`, `Keyboard`, `Monitor`, `Camera`, `Keyboard Mouse`, dan `Mousepad`.
  - Distribusi aktual dari 12 produk yang ada:
    - `Notebook`: 3 produk (`lap-01`, `lap-02`, `lap-03`)
    - `Accessories`: 4 produk (`komp-01` RAM, `komp-02` SSD, `komp-03` Thermal Paste, `aks-03` Fast Charger)
    - `Mouse`: 1 produk (`aks-01`)
    - `Keyboard`: 1 produk (`aks-02`)
    - `Tablet`: 2 produk (`tab-01`, `tab-03`)
    - `Smartwatch`: 1 produk (`tab-02`)
    - *(9 kategori lainnya belum memiliki produk sampel dan tampil dengan hitungan `(0)` di sidebar).*
- **Simulasi Atribut Kosong (`null`):** **Tersedia** di dataset:
  - `imageUrl: null` pada **2 produk**: `lap-03` (*Acer Swift Go 14 AI Touch*) dan `komp-03` (*Thermal Grizzly Kryonaut Extreme Pasta Termal 2g*).
  - `warranty: null` pada **1 produk**: `komp-03` (*Thermal Grizzly Kryonaut Extreme Pasta Termal 2g*).
  - `description: null` pada **1 produk**: `aks-03` (*Anker PowerPort III 65W Pod GaN Fast Charger*).

### 1.3 Manajemen State & Routing
- **Routing:** Menggunakan Laravel + Inertia.js (`routes/web.php`). Pada `resources/js/app.tsx`, opsi `layout` mengembalikan `AppLayout` sebagai *persistent layout* untuk seluruh halaman. Karena `AppLayout` membungkus konten dengan `CompareProvider` dan `FilterProvider`, state filter dan pencarian tetap terjaga selama sesi navigasi Inertia antar halaman tanpa *full reload*.
- **State Pencarian & Filter:** Dikelola secara *client-side* di `FilterContext.tsx` menggunakan `useState` (`filters`) dan `useMemo` (`filteredProducts`) yang menyaring `DUMMY_PRODUCTS`.
- **State Perbandingan:** Dikelola di `CompareContext.tsx` menggunakan `useState` yang disinkronkan dua arah dengan `localStorage` (`STORAGE_KEY = 'calosa_compare_items'`), sehingga daftar perbandingan bertahan meskipun pengguna berpindah halaman atau melakukan *refresh* browser.

---

## 2. Audit Parameter 1 — Kelengkapan Fitur (Feature Completeness)

| No | Fitur | Status | Bukti Implementasi & Catatan Kode |
| :---: | :--- | :---: | :--- |
| 1 | **Pencarian Produk** | **Lengkap** | `SearchBar.tsx` dan `AutocompleteDropdown.tsx` melakukan pencarian *case-insensitive* pada `name`, `brand`, dan `category` dengan *debounce* 350ms, pemicu $\ge 2$ karakter, saran kategori/merek, dan maksimal 4 pratinjau produk (`.slice(0, 4)`). |
| 2 | **Filter Produk** | **Lengkap** | `FilterSidebar.tsx`, `PriceRangeFilter.tsx`, dan `FilterContext.tsx` menyediakan filter multi-pilih Kategori (15 opsi), Cabang (3 opsi), Merek (dinamis dari `DUMMY_PRODUCTS`), serta rentang Harga Minimum–Maksimum. |
| 3 | **Katalog & Detail Produk** | **Lengkap** | `CatalogPage.tsx`, `ProductCard.tsx`, `ProductDetailPage.tsx`, `ImageWithFallback.tsx`, dan `SpecTable.tsx` menampilkan gambar/placeholder, harga format Rupiah, deskripsi, spesifikasi ringkas & tabel spesifikasi lengkap, garansi, dan ketersediaan cabang. |
| 4 | **Perbandingan Produk (Compare)** | **Lengkap** | Pemilihan produk tersedia dari `ProductCard.tsx` dan `ProductDetailPage.tsx`. `CompareContext.tsx` membatasi maksimal 3 produk dengan `toastMessage`. `FloatingCompareTray.tsx` terpasang di `AppLayout.tsx`, dan `ComparePage.tsx` + `CompareTable.tsx` + `EmptyCompareState.tsx` menangani perbandingan berdampingan serta kondisi kosong/parsial. *(Terdapat catatan bug UX minor pada visibilitas DOM `FloatingCompareTray` saat kosong, dijelaskan pada Bagian 3.5).* |
| 5 | **Batasan Scope** | **Lengkap** | Seluruh alur transaksi (*checkout*, keranjang belanja, pembayaran, ongkos kirim) tidak ada. Halaman aktif hanya katalog, detail, dan compare dengan data lokal. **Catatan residu:** File bawaan starter kit (`routes/settings.php`, `resources/js/pages/auth/*`, `resources/js/pages/dashboard.tsx`, dan `database/migrations/*` untuk `users`/`passkeys`/`two_factor`) masih tersimpan di repositori, namun tidak dipanggil pada `routes/web.php` maupun `bootstrap/app.php`. |

---

## 3. Audit Parameter 2 — Kesesuaian UX (UX Alignment)

1. **Navigasi & Search Bar:**
   - Hanya terdapat **1** kotak pencarian (`SearchBar`) di *header* `AppLayout.tsx` (tidak ada duplikasi *search bar*).
   - Navigasi *header* stabil dengan tautan `Katalog Produk` (`/`) dan `Bandingkan` (`/compare` disertai *badge* jumlah item aktif).
   - **Temuan Minor UX:** Di `SearchBar.tsx` (`handleExecuteSearch`), menekan `Enter` atau klik *"Lihat semua hasil"* hanya memperbarui `filters.searchQuery` di `FilterContext` tanpa melakukan navigasi ke `/` apabila pengguna sedang berada di `/product/{id}` atau `/compare`.

2. **Perilaku Filter:**
   - Checkbox Kategori, Cabang, dan Merek bekerja secara **realtime** seketika saat dicentang/dihapus (`toggleCategory`, `toggleBranch`, `toggleBrand`).
   - Input harga memperbarui hasil secara otomatis dengan *debounce* 400ms (`PriceRangeFilter.tsx`), serta menyediakan tombol opsional *"Terapkan Harga"* jika ingin langsung menerapkan.
   - `ActiveFilterChips.tsx` menampilkan total hasil (`totalResults produk ditemukan`), deretan *chip/tag* filter aktif dengan tombol hapus (`X`) satuan, dan tombol *"Reset Semua Filter"* (juga tersedia tombol *"Reset"* di header `FilterSidebar.tsx`).

3. **Kejelasan Label Kontrol:**
   - Opsi filter cabang di `dummyProducts.ts` dan `FilterSidebar.tsx` menggunakan nama cabang yang jelas dan lengkap: `Calosa Laptop & Gadget Store Gajayana`, `Calosa Laptop & Gadget Store Panjaitan`, dan `Calosa Laptop & Gadget Store Dharmahusada`.
   - `PriceRangeFilter.tsx` membedakan input secara eksplisit menggunakan `<label htmlFor="min-price">Harga Minimum</label>` dan `<label htmlFor="max-price">Harga Maksimum</label>`.

4. **Kejujuran Informasi & Hierarki:**
   - `ProductCard.tsx` menjaga keseragaman kartu dengan `line-clamp-2 min-h-[2.5rem]` pada judul, badge kategori di pojok gambar, status cabang (`X Cabang`), `highlightSpecs`, dan harga berformat Rupiah kontras tinggi (`text-base font-extrabold text-brand-600`).
   - `ProductDetailPage.tsx` memisahkan info utama dan tabel spesifikasi *zebra-striping* (`SpecTable.tsx`).
   - Penanganan `null` bersifat jujur dan eksplisit:
     - `imageUrl: null` $\rightarrow$ placeholder `ImageOff` + teks *"Gambar belum tersedia"* (`ImageWithFallback.tsx`).
     - `warranty: null` $\rightarrow$ ikon `ShieldAlert` + teks *"Informasi garansi belum dicantumkan"* (`ProductDetailPage.tsx`) atau *"Informasi belum dicantumkan"* (`CompareTable.tsx`).
     - `description: null` $\rightarrow$ teks *"Deskripsi produk belum tersedia."* (`ProductDetailPage.tsx`).

5. **Alur Perbandingan & Empty State:**
   - Saat `/compare` dibuka dengan 0 produk, `EmptyCompareState.tsx` menampilkan pesan *"Belum Ada Produk yang Dipilih untuk Dibandingkan"*, panduan 3 langkah, dan tombol CTA *"Pilih Produk di Katalog Sekarang"*.
   - Saat 1 atau 2 produk terpilih, `CompareTable.tsx` menampilkan slot kosong interaktif bertuliskan *"+ Tambah Produk Pembanding"* pada kolom sisa, dan menyediakan toggle *"Soroti Perbedaan Spesifikasi"* saat $\ge 2$ produk dibandingkan.
   - **Temuan Bug UX (`FloatingCompareTray.tsx`):** Pada baris 15–18, pengecekan `if (compareList.length === 0) return null;` tidak digunakan; sebagai gantinya komponen tetap dirender dengan kelas `animate-slideDown` (`opacity: 0; transform: translateY(20px)`). Karena tidak memiliki `pointer-events-none` atau `hidden`, elemen tray yang tidak terlihat tersebut tetap berada di posisi `fixed bottom-6` dan berpotensi mencegat klik pada elemen di bawahnya saat daftar perbandingan kosong.

---

## 4. Audit Parameter 3 — Konsistensi Desain (Design Consistency)

1. **Orientasi Tata Letak:**
   - Kontainer utama di `AppLayout.tsx` menggunakan `max-w-[1440px] w-full mx-auto px-6` (*desktop-first*).
   - `CatalogPage.tsx`: 2 kolom (`FilterSidebar` `w-[280px] flex-shrink-0 sticky top-28` + grid katalog `grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`). *Catatan adaptasi layar kecil:* `flex gap-8 items-start` tidak menggunakan `flex-col lg:flex-row`, sehingga pada viewport $< 768\text{px}$ sidebar `280px` tetap bersebelahan dan menyempitkan kolom kartu.
   - `ProductDetailPage.tsx`: `grid-cols-1 lg:grid-cols-12 gap-8` (5 kolom area gambar + 7 kolom info & aksi), diikuti blok spesifikasi penuh di bawahnya.
   - `CompareTable.tsx`: `table-fixed` dengan 4 kolom merata (`w-1/4`: 1 kolom label + 3 kolom produk/slot). *Catatan adaptasi:* Kontainer tabel menggunakan `overflow-hidden` tanpa `overflow-x-auto`, sehingga berpotensi terpotong pada layar di bawah breakpoint desktop.

2. **Konsistensi Visual & Token:**
   - Token warna utama (`--color-brand-50/100/500/600/700`) dan aksen (`--color-accent-500/600`) didefinisikan di `@theme` pada `resources/css/app.css`, dipadukan dengan skala netral `slate-*` dan warna semantik `emerald-*` (aktif/tersedia), `amber-*` (peringatan/perbedaan), dan `rose-*` (hapus/reset).
   - *Border radius* konsisten (`rounded-2xl`/`rounded-3xl` untuk kontainer/kartu, `rounded-xl` untuk tombol & kontrol, `rounded-full` untuk badge & chip).
   - **Catatan Minor CSS:** Pada `resources/css/app.css` blok `@theme`, `--font-sans` dideklarasikan dua kali (baris 12 `Figtree`, kemudian ditimpa di baris 29 oleh `Instrument Sans`).

3. **Standar Komponen:**
   - Kartu, badge, input, tombol aksi, dan *empty state* konsisten menggunakan gaya Tailwind yang seragam.
   - **Inkonsistensi Minor:**
     - Label tombol compare pada `ProductCard.tsx` menggunakan `"Terpilih ✓"` / `"Bandingkan"`, sedangkan pada `ProductDetailPage.tsx` menggunakan `"Terpilih dalam Perbandingan"` / `"Tambah ke Perbandingan"` (tanpa simbol `✓` atau `+`).
     - Pada `CompareTable.tsx` baris 243, kelas `flex items-center justify-between` diterapkan langsung pada elemen `<td>` di dalam tabel `table-fixed`, yang dapat mengganggu keselarasan *table-cell* pada beberapa browser (sebaiknya dibungkus `<div>` di dalam `<td>`).

---

## 5. Audit Parameter 4 — Keberhasilan Pengujian & Edge Cases (QA Verification)

| No | Skenario & Kriteria | Status | Penjelasan Penelusuran Logika Kode (*Code-Path Tracing*) |
| :---: | :--- | :---: | :--- |
| 1 | **AC-01 (Akurasi Pencarian)** | **LULUS** | `FilterContext.tsx` (baris 111–119) dan `SearchBar.tsx` (baris 50–60) memfilter `DUMMY_PRODUCTS` berdasarkan kecocokan *substring* `name`, `brand`, atau `category` secara *case-insensitive*. `AutocompleteDropdown.tsx` (baris 33) membatasi pratinjau maksimal 4 item. *Catatan:* Penekanan `Enter` saat berada di rute non-katalog belum otomatis me-redirect ke `/`. |
| 2 | **AC-02 (Isolasi Kategori)** | **LULUS** | `FilterContext.tsx` (baris 122–127) menggunakan pencocokan eksak `filters.selectedCategories.includes(product.category)`, sehingga produk antar kategori tidak pernah tercampur. **Catatan Skrip QA:** `scripts/verify-acceptance-criteria.ts` masih memeriksa `CATEGORIES.length === 4` dan `category === 'Laptop'` (tidak sinkron dengan perubahan ke 15 kategori di `dummyProducts.ts`), serta `tsx` belum terpasang di `package.json` sehingga `npm.cmd run test:ac` gagal berjalan secara *offline* tanpa unduhan `npx`. |
| 3 | **AC-03 & AC-04 (Filter Cabang & Harga)** | **LULUS** | `FilterSidebar.tsx` (baris 147–173) menampilkan label cabang lengkap dan langsung memicu `toggleBranch` tanpa tombol *apply*. `PriceRangeFilter.tsx` (baris 62–106) memiliki `<label>` eksplisit `"Harga Minimum"` dan `"Harga Maksimum"` yang bekerja *realtime* via *debounce* 400ms. |
| 4 | **AC-05 (Indikator Filter Aktif)** | **LULUS** | `ActiveFilterChips.tsx` menampilkan chip untuk `searchQuery`, kategori, cabang, merek, dan rentang harga saat `activeFilterCount > 0`, lengkap dengan tombol hapus per chip dan `"Reset Semua Filter"`. |
| 5 | **AC-06 (Penanganan Data Kosong)** | **LULUS** | `ImageWithFallback.tsx` (baris 20–35) menangani `src === null` atau `onError` tanpa *broken image*. `ProductDetailPage.tsx` (baris 169–221) dan `CompareTable.tsx` (baris 181–186) menampilkan pesan fallback eksplisit untuk `warranty: null` dan `description: null` tanpa *runtime error*. |
| 6 | **AC-07 s.d. AC-10 (Compare & Empty State)** | **LULUS** | `ProductCard.tsx` dan `ProductDetailPage.tsx` keduanya terhubung ke `useCompare()`. `CompareContext.tsx` (baris 49–52) menolak item ke-4 dan mengisi `toastMessage`. `CompareTable.tsx` menampilkan hingga 3 kolom berdampingan, slot parsial `"+ Tambah Produk Pembanding"`, serta `— Tidak tersedia` untuk spesifikasi beda kategori. `EmptyCompareState.tsx` menangani kondisi 0 produk dengan panduan dan CTA ke `/`. *Catatan minor:* `isDifferent(key)` pada `CompareTable.tsx` hanya menyoroti perbedaan di `fullSpecs` (belum menyoroti baris Harga/Garansi/Cabang), dan `toastMessage` di `AppLayout.tsx` tidak memiliki *auto-dismiss* timer. |
| 7a | **Edge Case: Hasil Pencarian/Filter 0 Produk** | **LULUS** | `CatalogPage.tsx` (baris 41–59) dan `AutocompleteDropdown.tsx` (baris 36–50) menampilkan *empty state* informatif beserta tombol `"Reset Semua Filter"` pada halaman katalog. |
| 7b | **Edge Case: Harga Minimum > Harga Maksimum** | **TIDAK DITANGANI** | Pada `PriceRangeFilter.tsx` dan `FilterContext.tsx` (baris 146–151), tidak ada validasi jika `minPrice > maxPrice`. Katalog hanya mengembalikan 0 produk tanpa pesan peringatan bahwa rentang harga terbalik. |
| 7c | **Edge Case: URL Detail Produk Tidak Ditemukan** | **LULUS** | `ProductDetailPage.tsx` (baris 38–59) memeriksa `if (!product)` dan merender kartu pesan *"Produk Tidak Ditemukan"* beserta tombol tautan *"Kembali ke Katalog"*. |

---

## 6. Rekomendasi Tindak Lanjut (Prioritas QA)
1. **Perbaikan Visibilitas `FloatingCompareTray.tsx`:** Kembalikan guard `if (compareList.length === 0) return null;` (atau tambahkan `pointer-events-none invisible`) agar tray tersembunyi tidak memblokir klik di bagian bawah layar saat kosong.
2. **Sinkronisasi `scripts/verify-acceptance-criteria.ts` & `package.json`:** Perbarui assertion kategori di skrip verifikasi agar sesuai dengan 15 kategori `dummyProducts.ts` dan tambahkan `tsx` ke `devDependencies` agar `npm run test:ac` dapat berjalan langsung.
3. **Navigasi Pencarian Lintas Halaman:** Pada `SearchBar.tsx`, arahkan pengguna ke `/` (`router.visit('/')`) ketika menekan `Enter` atau klik *"Lihat semua hasil"* dari halaman `/product/{id}` atau `/compare`.
4. **Validasi Rentang Harga & Tabel Compare:** Tambahkan peringatan ringan jika `Harga Minimum > Harga Maksimum`, perbaiki penggunaan `flex` langsung pada `<td>` di `CompareTable.tsx`, dan seragamkan label tombol compare antara `ProductCard.tsx` dan `ProductDetailPage.tsx`.
