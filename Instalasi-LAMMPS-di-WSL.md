## Dokumen Instalasi LAMMPS-KOKKOS (GPU Accelerated)

**Tanggal Konfigurasi:** 23 Mei 2026

**Sistem Operasi:** Windows Subsystem for Linux (WSL) - Ubuntu 24.04 LTS

**Perangkat Keras:** AMD Ryzen 7 & NVIDIA GeForce RTX 5060 Ti (Arsitektur `sm_120`)

**Versi LAMMPS:** 22 Jul 2025 (Update 4)

### 1. Spesifikasi Modul (Packages)

Karena kartu grafis RTX 5060 Ti menggunakan arsitektur generasi terbaru yang melampaui kompiler CUDA bawaan Linux, paket akselerasi standar (`PKG_GPU`) digantikan dengan modul *supercomputing* **KOKKOS**.
Modul yang diaktifkan untuk riset *drug design* dan material:

* `MOLECULE` & `RIGID` (Dinamika molekuler dasar)
* `KSPACE` (Interaksi elektrostatis jarak jauh / Ewald)
* `EXTRA-MOLECULE` (Kompatibilitas *force field* GROMACS)
* `KOKKOS` (Manajemen memori dinamis & JIT Compiler untuk CUDA)

---

### 2. Tahap Pembersihan (Sanitasi Sistem)

Memastikan tidak ada sisa instalasi lama (Ghost Executable) yang menyebabkan konflik sistem.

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

### 3. Tahap Konfigurasi (CMake)

Tahap ini memerintahkan LAMMPS untuk mengikatkan diri ke ekosistem NVIDIA menggunakan KOKKOS dengan instruksi dasar *Ampere 8.6*, yang nantinya akan diterjemahkan secara *real-time* ke arsitektur seri-50.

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

*Verifikasi Kesuksesan CMake: Akan muncul pesan `-- Kokkos Devices: CUDA;CUDA_LAMBDA;SERIAL` dan `-- Kokkos Architecture: AMPERE86`.*

---

### 4. Tahap Kompilasi dan Instalasi Utama

Mengerahkan seluruh inti ( *cores* ) prosesor Ryzen untuk mempercepat perakitan, lalu mengunci aplikasi ke jalur utama (`/usr/local/bin`) agar terdeteksi secara universal.

```bash
# Kompilasi dengan seluruh thread CPU
make -j$(nproc)

# Instalasi ke direktori utama Linux (butuh password root)
sudo cmake --install . --prefix /usr/local

# Memastikan jalur aplikasi sudah benar
which lmp
# Output harus menunjuk ke: /usr/local/bin/lmp

```

---

### 5. Standar Operasional Menjalankan Simulasi

Karena LAMMPS kini ditenagai oleh KOKKOS, format perintah pemanggilan (*running*) sedikit berbeda dari versi konvensional.

**Perintah Menjalankan (Single GPU):**

```bash
# Jika dijalankan langsung di terminal
lmp -k on g 1 -sf kk -pk kokkos newton on neigh half -in nama_file_input.in

# Jika ditinggal berjalan di latar belakang tanpa takut SSH terputus
nohup lmp -k on g 1 -sf kk -pk kokkos newton on neigh half -in nama_file_input.in > log_pantau.txt 2>&1 &

```

**Penjelasan Parameter:**

* `-k on g 1` : Mengaktifkan mesin KOKKOS dan mengalokasikan 1 GPU penuh.
* `-sf kk` : Menyuntikkan gaya KOKKOS (Kokkos *suffix*) ke seluruh interaksi atom.
* `-pk kokkos newton on neigh half` : Optimasi memori khas KOKKOS agar VRAM GPU bekerja maksimal.

---

### 6. Log Verifikasi Performa

Simulasi *benchmark* 32.000 atom berhasil diselesaikan dalam hitungan detik. Indikator bahwa perhitungan 100% dialihkan ke dalam *CUDA Cores* GPU RTX 5060 Ti dapat dilihat pada metrik berikut:

* `pair build: half/bin/newton/kk/device`
* `Total wall time: 0:00:10` (dengan performa 40.656 Juta Atom-Step per detik)
