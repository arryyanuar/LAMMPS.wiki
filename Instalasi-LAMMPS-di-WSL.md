## Dokumen Instalasi LAMMPS-KOKKOS (GPU Accelerated)

**Tanggal Konfigurasi:** 23 Mei 2026

**Sistem Operasi:** Windows Subsystem for Linux (WSL) - Ubuntu 24.04 LTS

**Perangkat Keras:** AMD Ryzen 7 & NVIDIA GeForce RTX 5060 Ti (Arsitektur `sm_120`)

**Versi LAMMPS:** 22 Jul 2025 (Update 4)

### 1. Spesifikasi Modul (Packages)

Paket akselerasi standar (`PKG_GPU`) digantikan dengan modul *supercomputing* **KOKKOS** untuk melewati limitasi *compiler* pada arsitektur GPU generasi terbaru.
Modul riset yang diaktifkan:

* `MOLECULE` & `RIGID` (Dinamika molekuler dasar)
* `KSPACE` (Interaksi elektrostatis jarak jauh / Ewald)
* `EXTRA-MOLECULE` (Kompatibilitas *force field* GROMACS)
* `KOKKOS` (Manajemen memori dinamis & JIT Compiler untuk arsitektur CUDA)

---

### 2. Pengunduhan Sumber Kode (Git Clone)

Mengunduh kode sumber resmi langsung dari repositori GitHub LAMMPS dan mengunci versi (*checkout*) ke rilis stabil yang tervalidasi (Update 4 - 22 Juli 2025).

```bash
# Pindah ke direktori utama pengguna
cd ~

# Mengunduh repositori LAMMPS
git clone https://github.com/lammps/lammps.git

# Masuk ke folder LAMMPS dan kunci ke versi spesifik
cd lammps
git checkout stable_22Jul2025_update4

```

---

### 3. Tahap Pembersihan (Sanitasi Sistem)

Memastikan tidak ada sisa instalasi lama di sistem operasi yang berpotensi memicu masalah "Aplikasi Kembar" (Ghost Executable), lalu menyiapkan ruang kompilasi baru.

```bash
# Menghapus instalasi lama yang gagal
rm -f ~/.local/bin/lmp
hash -r

# Menyiapkan folder kompilasi bersih
cd ~/lammps
rm -rf build
mkdir build
cd build

```

---

### 4. Tahap Konfigurasi (CMake)

Membangun instruksi KOKKOS berbasis arsitektur *Ampere 8.6*, yang bertindak sebagai fondasi "Mesin Penerjemah Universal" (JIT/PTX) bagi *Driver* NVIDIA seri-50.

```bash
cmake ../cmake \
  -DPKG_MOLECULE=ON \
  -DPKG_KSPACE=ON \
  -DPKG_RIGID=ON \
  -DPKG_EXTRA-MOLECULE=ON \
  -DPKG_KOKKOS=ON \
  -DKokkos_ENABLE_CUDA=ON \
  -DKokkos_ARCH_AMPERE86=ON \
  -DCMAKE_C_COMPILER=gcc-12 \
  -DCMAKE_CXX_COMPILER=g++-12

```

*Verifikasi Kesuksesan CMake: Pastikan muncul teks `-- Kokkos Devices: CUDA;CUDA_LAMBDA;SERIAL` di akhir log terminal.*

---

### 5. Tahap Kompilasi dan Instalasi Utama

Menggunakan seluruh inti ( *cores* ) prosesor PC untuk mempercepat perakitan, kemudian menyuntikkannya secara permanen ke direktori sistem utama Linux.

```bash
# Merakit menggunakan seluruh thread CPU yang tersedia
make -j$(nproc)

# Instalasi ke sistem utama (Akan meminta password Ubuntu)
sudo cmake --install . --prefix /usr/local

# Validasi jalur aplikasi
which lmp
# Output sistem wajib menunjukkan: /usr/local/bin/lmp

```

---

### 6. Standar Operasional Eksekusi Simulasi

Pemanggilan LAMMPS-KOKKOS membutuhkan deklarasi pengalokasian GPU dan optimasi parameter memori.

**Eksekusi Standar (Langsung di Terminal):**

```bash
lmp -k on g 1 -sf kk -pk kokkos newton on neigh half -in nama_file_input.in

```

**Eksekusi Jarak Jauh / SSH (Anti-Putus):**
Menggunakan `nohup` agar simulasi tetap hidup meski koneksi SSH terputus, dan melempar *output* layar ke dalam sebuah *file* log.

```bash
nohup lmp -k on g 1 -sf kk -pk kokkos newton on neigh half -in nama_file_input.in > pantau_simulasi.log 2>&1 &

# Cara melihat proses yang sedang berjalan:
tail -f pantau_simulasi.log

```

**Penjelasan Parameter KOKKOS:**

* `-k on g 1` : Mengaktifkan KOKKOS dan memerintahkannya mengambil alih 1 unit GPU.
* `-sf kk` : Mengganti semua perhitungan gaya standar dengan mesin KOKKOS.
* `-pk kokkos newton on neigh half` : Mode pembagian matriks memori efisien khas KOKKOS.

---

### 7. Log Verifikasi Performa

Simulasi *benchmark* 32.000 atom berhasil ditarik penuh oleh CUDA Cores, ditandai dengan kemunculan log: `pair build: half/bin/newton/kk/device`. Kapasitas pemrosesan menembus **40.656 Juta Atom-Step per detik**.

---
