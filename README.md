# 📚 Aplikasi Perpustakaan Mini

**Nama:** Faiz Ananta Khoiri  
**Kelas / Jurusan:** X PPLG — SMKN 21 Jakarta  

---

## 1. Deskripsi Aplikasi

**Perpustakaan Mini** adalah aplikasi berbasis *console/terminal* yang dikembangkan menggunakan bahasa pemrograman **Java**. Aplikasi ini dirancang untuk membantu petugas perpustakaan dalam mengelola inventaris buku serta mencatat transaksi peminjaman dan pengembalian buku menggunakan struktur data **Array** dengan kapasitas maksimal 50 buku.

### Fitur Utama:
1. **Tambah Data Buku:** Menambahkan judul dan penulis buku baru dengan status awal otomatis **`Tersedia`**.
2. **Tampilkan Data Buku:** Menampilkan seluruh daftar buku beserta nomor urut, judul, penulis, dan status ketersediaannya (`Tersedia` atau `Dipinjam`).
3. **Ubah Data Buku:** Memperbarui judul dan/atau penulis buku berdasarkan nomor urut atau judul tanpa mengubah status peminjaman.
4. **Hapus Data Buku:** Menghapus buku berstatus `Tersedia` dari daftar (menolak penghapusan jika buku masih berstatus `Dipinjam`).
5. **Peminjaman Buku:** Mengubah status buku dari `Tersedia` menjadi `Dipinjam`.
6. **Pengembalian Buku:** Mengubah status buku dari `Dipinjam` kembali menjadi `Tersedia`.

---

## 2. Use Case Diagram

![Use Case Diagram Perpustakaan Mini](imagesuse-case.png)

* **Aktor:** Petugas Perpustakaan
* **Use Case Utama:** Menambah Data Buku, Menampilkan Data Buku, Mengubah Data Buku, Menghapus Data Buku, Meminjam Buku, dan Mengembalikan Buku.
* **Relasi `<<include>>`:** `Memvalidasi Input Buku` (pada Tambah & Ubah Data Buku) dan `Mencari Data Buku` (pada Ubah, Hapus, Pinjam, & Kembalikan Buku).
* **Relasi `<<extend>>`:** `Menampilkan Pesan Buku Tidak Ditemukan`, `Menolak Penghapusan Buku Dipinjam`, dan `Menampilkan Pesan Status Tidak Valid`.

---

## 3. Rancangan UI (Mockup Figma)

### 1. Beranda / Daftar Buku
![Beranda / Daftar Buku](UI1.png)
* **Ringkasan Koleksi:** Menampilkan kartu biru berisi statistik total koleksi (24 buku), jumlah buku tersedia (18), dan jumlah buku dipinjam (6).
* **Pencarian & Filter:** Dilengkapi kolom pencarian berdasarkan nomor urut atau judul buku, serta tiga tombol filter cepat (**Semua**, **Tersedia**, dan **Dipinjam**).
* **Daftar Koleksi & Aksi:** Menampilkan kartu buku berisi nomor koleksi (`001`, `002`), judul, penulis, lencana status (*Tersedia* hijau / *Dipinjam* kuning), serta ikon aksi ubah (pensil) dan hapus (tempat sampah).
* **Navigasi & Tambah Data:** Memiliki tombol aksi mengambang (**+**) di pojok kanan bawah untuk membuka form tambah buku, serta navigasi bawah (*Daftar Buku* dan *Sirkulasi*).[cite: 1]

---

### 2. Ubah Data Buku
![Ubah Data Buku](UI2.png)
* **Identitas & Form Input:** Menampilkan badge nomor identitas buku (`BUKU #001`) di atas kolom input yang dapat diedit untuk **Judul Buku** dan **Nama Penulis**.
* **Status Terkunci:** Kolom **Status Buku** dilengkapi ikon gembok dan keterangan *(Tidak dapat diubah di menu ini)* untuk mencegah perubahan status secara manual di luar transaksi peminjaman/pengembalian.
* **Tombol Aksi:** Menyediakan tombol **Batal** dan **Simpan Perubahan** di bagian bawah layar.[cite: 2]

---

### 3. Hapus Data Buku
![Hapus Data Buku](UI3.png)
* **Dialog Konfirmasi:** Muncul dalam bentuk *pop-up modal* di tengah layar dengan ikon tempat sampah dan pertanyaan konfirmasi judul buku yang dipilih (`'Black Clover'`).
* **Peringatan Validasi Status:** Menampilkan kotak peringatan merah (*"Buku Sedang Dipinjam - Gagal! Kembalikan buku terlebih dahulu."*) ketika buku yang ingin dihapus masih berstatus **Dipinjam**.
* **Penguncian Tombol Hapus:** Tombol **Ya, Hapus** dinonaktifkan (berwarna abu-abu) sehingga petugas hanya dapat menekan **Batal** sampai buku dikembalikan.[cite: 3]

---

### 4. Sirkulasi Buku – Halaman Pemrosesan Pinjam
![Sirkulasi Buku – Halaman Pemrosesan Pinjam](UI4.png)
* **Tab Mode Sirkulasi:** Dilengkapi pemilih mode **Peminjaman** dan **Pengembalian** di bagian atas halaman.
* **Pencarian & Detail Buku:** Menampilkan kolom pencarian buku dan kartu **Detail buku** hasil pencarian yang memuat nomor koleksi (`002`), judul, penulis, serta status saat ini.
* **Tombol Eksekusi:** Memiliki tombol utama **Proses Pinjam** di bawah bagian *Tindakan sirkulasi* untuk memproses transaksi peminjaman.[cite: 4]

---

### 5. Sirkulasi Buku – Notifikasi Validasi Belum Pilih Buku (Pinjam)
![Sirkulasi Buku – Notifikasi Validasi Belum Pilih Buku (Pinjam)](UI5.png)
* **Peringatan Validasi Input/Status:** Menampilkan banner notifikasi kesalahan berwarna merah muda di bagian bawah layar (*"Pesan Kesalahan: Pilih Buku Yang Ingin Dipilih"*) ketika petugas menekan tombol **Proses Pinjam** tanpa memilih kartu buku terlebih dahulu.[cite: 5]

---

### 6. Peminjaman – Pemilihan Kartu Buku
![Peminjaman – Pemilihan Kartu Buku](UI6.png)
* **Status Seleksi Kartu:** Kartu **Detail buku** (`002 - Black Clover`) berubah warna menjadi ungu sebagai tanda bahwa item buku tersebut telah dipilih/diklik oleh petugas sebelum menekan tombol **Proses Pinjam**.[cite: 6]

---

### 7. Peminjaman – Validasi Buku Sudah Dipinjam
![Peminjaman – Validasi Buku Sudah Dipinjam](UI7.png)
* **Notifikasi Penolakan Peminjaman:** Ketika petugas menekan tombol **Proses Pinjam** pada buku yang terpilih namun statusnya sudah **Dipinjam**, muncul banner merah muda di bagian bawah layar bertuliskan *"Pesan Kesalahan: Buku sedang dipinjam"* untuk mencegah peminjaman ganda.[cite: 7]

---

### 8. Pengembalian – Tampilan Awal Tab Pengembalian
![Pengembalian – Tampilan Awal Tab Pengembalian](UI8.png)
* **Perpindahan Mode:** Tab atas berpindah dari *Peminjaman* ke **Pengembalian**, dan tombol aksi utama berubah menjadi **Proses Pengembalian**.
* **Kartu Belum Dipilih:** Kartu buku `Black Clover` masih berwarna putih (belum aktif/terpilih) setelah hasil pencarian ditampilkan.[cite: 8]

---

### 9. Pengembalian – Validasi Belum Memilih Buku
![Pengembalian – Validasi Belum Memilih Buku](UI9.png)
* **Notifikasi Wajib Pilih Buku:** Jika petugas langsung menekan **Proses Pengembalian** saat kartu buku masih berwarna putih (belum diklik), sistem menampilkan banner peringatan *"Pesan Kesalahan: Pilih Buku Yang Ingin Dipilih"*.[cite: 9]

---

### 10. Pengembalian – Pemilihan Kartu Buku
![Pengembalian – Pemilihan Kartu Buku](UI10.png)
* **Aktivasi Kartu Buku:** Petugas menekan kartu buku `Black Clover` hingga berubah menjadi ungu sebagai konfirmasi buku yang akan diproses pengembaliannya, lalu siap menekan tombol **Proses Pengembalian**.[cite: 10]

---

### 11. Pengembalian – Dialog Konfirmasi Pengembalian
![Pengembalian – Dialog Konfirmasi Pengembalian](UI11.png)
* **Pop-up Konfirmasi Akhir:** Setelah menekan **Proses Pengembalian** pada buku yang valid, muncul *modal dialog* **Ajukan Pengembalian Buku** dengan pertanyaan *"Apakah Anda yakin ingin Mengembalikan 'Black Clover'?"* serta pilihan tombol **Kembalikan** (hijau) untuk menyelesaikan transaksi dan mengubah status buku kembali menjadi *Tersedia*, atau **Batal** untuk membatalkan proses.[cite: 11]

* https://www.figma.com/proto/5gPEUWVZbZR8tQKPqzqHdo/Untitled?node-id=15-2&p=f&t=OYihgPC9Q0U5jRXF-1&scaling=contain&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A3
Berikut adalah Link dari Figma saya

## 4. Source Code (`PerpustakaanMini.java`)

```java
import java.util.Scanner;

public class PerpustakaanMini {
    static final int MAX_BUKU = 50;
    static String[] judulBuku = new String[MAX_BUKU];
    static String[] penulisBuku = new String[MAX_BUKU];
    static String[] statusBuku = new String[MAX_BUKU];
    static int jumlahBuku = 0;
    static Scanner scanner = new Scanner(System.in);

    public static void main(String[] args) {
        int pilihan = 0;
        do {
            tampilkanMenu();
            if (scanner.hasNextInt()) {
                pilihan = scanner.nextInt();
                scanner.nextLine();
                switch (pilihan) {
                    case 1:
                        tambahBuku();
                        break;
                    case 2:
                        tampilkanDaftarBuku();
                        break;
                    case 3:
                        ubahBuku();
                        break;
                    case 4:
                        hapusBuku();
                        break;
                    case 5:
                        pinjamBuku();
                        break;
                    case 6:
                        kembalikanBuku();
                        break;
                    case 7:
                        System.out.println("Terima kasih telah menggunakan aplikasi Perpustakaan Mini.");
                        break;
                    default:
                        System.out.println("Pilihan tidak valid. Silakan pilih angka 1-7.");
                }
            } else {
                System.out.println("Input harus berupa angka!");
                scanner.nextLine();
            }
            System.out.println();
        } while (pilihan != 7);
    }

    public static void tampilkanMenu() {
        System.out.println("=== APLIKASI PERPUSTAKAAN MINI ===");
        System.out.println("1. Tambah Data Buku");
        System.out.println("2. Tampilkan Data Buku");
        System.out.println("3. Ubah Data Buku");
        System.out.println("4. Hapus Data Buku");
        System.out.println("5. Peminjaman Buku");
        System.out.println("6. Pengembalian Buku");
        System.out.println("7. Keluar");
        System.out.print("Pilih menu (1-7): ");
    }

    public static void tambahBuku() {
        if (jumlahBuku >= MAX_BUKU) {
            System.out.println("Kapasitas perpustakaan penuh! Tidak dapat menambah buku lagi.");
            return;
        }
        System.out.println("--- TAMBAH DATA BUKU ---");
        System.out.print("Masukkan Judul Buku : ");
        String judul = scanner.nextLine().trim();
        System.out.print("Masukkan Nama Penulis: ");
        String penulis = scanner.nextLine().trim();

        if (judul.isEmpty() || penulis.isEmpty()) {
            System.out.println("Judul dan penulis tidak boleh kosong!");
            return;
        }

        judulBuku[jumlahBuku] = judul;
        penulisBuku[jumlahBuku] = penulis;
        statusBuku[jumlahBuku] = "Tersedia";
        jumlahBuku++;
        System.out.println("Buku berhasil ditambahkan dengan status Tersedia.");
    }

    public static void tampilkanDaftarBuku() {
        System.out.println("--- DAFTAR BUKU PERPUSTAKAAN ---");
        if (jumlahBuku == 0) {
            System.out.println("Belum ada data buku yang tersimpan.");
            return;
        }
        for (int i = 0; i < jumlahBuku; i++) {
            System.out.println((i + 1) + ". Judul   : " + judulBuku[i]);
            System.out.println("   Penulis : " + penulisBuku[i]);
            System.out.println("   Status  : " + statusBuku[i]);
        }
    }

    public static int cariIndeksBuku() {
        if (jumlahBuku == 0) {
            System.out.println("Daftar buku masih kosong.");
            return -1;
        }
        System.out.print("Masukkan Nomor Urut atau Judul Buku: ");
        String input = scanner.nextLine().trim();

        boolean isAngka = true;
        if (input.isEmpty()) {
            isAngka = false;
        } else {
            for (int i = 0; i < input.length(); i++) {
                if (!Character.isDigit(input.charAt(i))) {
                    isAngka = false;
                    break;
                }
            }
        }

        if (isAngka) {
            int nomor = Integer.parseInt(input);
            if (nomor >= 1 && nomor <= jumlahBuku) {
                return nomor - 1;
            }
        } else {
            for (int i = 0; i < jumlahBuku; i++) {
                if (judulBuku[i].equalsIgnoreCase(input)) {
                    return i;
                }
            }
        }

        System.out.println("Buku dengan judul atau nomor tersebut tidak ditemukan!");
        return -1;
    }

    public static void ubahBuku() {
        System.out.println("--- UBAH DATA BUKU ---");
        int indeks = cariIndeksBuku();
        if (indeks == -1) {
            return;
        }

        System.out.println("Data Buku Saat Ini:");
        System.out.println("Judul   : " + judulBuku[indeks]);
        System.out.println("Penulis : " + penulisBuku[indeks]);

        System.out.print("Masukkan Judul Baru (kosongkan jika tidak diubah)  : ");
        String judulBaru = scanner.nextLine().trim();
        System.out.print("Masukkan Penulis Baru (kosongkan jika tidak diubah): ");
        String penulisBaru = scanner.nextLine().trim();

        if (!judulBaru.isEmpty()) {
            judulBuku[indeks] = judulBaru;
        }
        if (!penulisBaru.isEmpty()) {
            penulisBuku[indeks] = penulisBaru;
        }

        System.out.println("Data buku berhasil diperbarui.");
    }

    public static void hapusBuku() {
        System.out.println("--- HAPUS DATA BUKU ---");
        int indeks = cariIndeksBuku();
        if (indeks == -1) {
            return;
        }

        if (statusBuku[indeks].equals("Dipinjam")) {
            System.out.println("Peringatan: Buku '" + judulBuku[indeks] + "' sedang berstatus Dipinjam dan tidak dapat dihapus!");
            return;
        }

        String judulTerhapus = judulBuku[indeks];
        for (int i = indeks; i < jumlahBuku - 1; i++) {
            judulBuku[i] = judulBuku[i + 1];
            penulisBuku[i] = penulisBuku[i + 1];
            statusBuku[i] = statusBuku[i + 1];
        }

        judulBuku[jumlahBuku - 1] = null;
        penulisBuku[jumlahBuku - 1] = null;
        statusBuku[jumlahBuku - 1] = null;
        jumlahBuku--;

        System.out.println("Buku '" + judulTerhapus + "' berhasil dihapus dari daftar.");
    }

    public static void pinjamBuku() {
        System.out.println("--- PEMINJAMAN BUKU ---");
        int indeks = cariIndeksBuku();
        if (indeks == -1) {
            return;
        }

        if (statusBuku[indeks].equals("Tersedia")) {
            statusBuku[indeks] = "Dipinjam";
            System.out.println("Buku '" + judulBuku[indeks] + "' berhasil dipinjam.");
        } else {
            System.out.println("Maaf, buku '" + judulBuku[indeks] + "' sedang dipinjam dan tidak dapat dipinjam saat ini.");
        }
    }

    public static void kembalikanBuku() {
        System.out.println("--- PENGEMBALIAN BUKU ---");
        int indeks = cariIndeksBuku();
        if (indeks == -1) {
            return;
        }

        if (statusBuku[indeks].equals("Dipinjam")) {
            statusBuku[indeks] = "Tersedia";
            System.out.println("Buku '" + judulBuku[indeks] + "' berhasil dikembalikan. Status kini Tersedia.");
        } else {
            System.out.println("Buku '" + judulBuku[indeks] + "' tidak sedang dipinjam (Status: Tersedia).");
        }
    }
}
```

**![Output Coding](imagesoutput.png)**
