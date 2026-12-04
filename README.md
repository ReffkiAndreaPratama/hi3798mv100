# Hi3798MV100 (Huawei EC6108V9 IPTV) - Kompilasi Linux & Flashing

Panduan ini menjelaskan cara mengkompilasi kernel Linux, memflash u-boot, dan menginstall Ubuntu 16.04 rootfs untuk STB Huawei EC6108V9 (chip HiSilicon Hi3798MV100).

---

## Lingkungan Dasar

| Komponen | Keterangan |
|----------|------------|
| Target | STB Huawei EC6108V9 IPTV (HiSilicon Hi3798MV100, 2GB RAM, 8GB eMMC) |
| Lingkungan Kompilasi | Ubuntu 16.04 32-bit VM |
| Kernel Linux HiSilicon | HiSTBLinux untuk hi3798mv100 mv200 |
| SDK | HiSTBLinuxV100R005C00SPC041B020 |

---

## Persiapan Lingkungan

```bash
# Clone repository
git clone https://github.com/glinuz/hi3798mv100
cd HiSTBLinuxV100R005C00SPC041B020  # $SDK_path

# Install tools kompilasi (gunakan script SDK atau install manual)
sh server_install.sh

# ATAU install manual
apt-get install gcc make gettext bison flex bc zlib1g-dev libncurses5-dev lzma

# Copy konfigurasi default
cp configs/hi3798mv100/hi3798mdmo1g_hi3798mv100_cfg.mak ./cfg.mak

# Set environment variable SDK
source ./env.sh

# Edit konfigurasi jika perlu
make menuconfig

# Mulai kompilasi
make build -j4 2>&1 | tee -a buildlog.txt
```

---

## Hasil Kompilasi

Setelah kompilasi berhasil, di folder `out/hi3798mv100` akan tersedia:

| File | Keterangan |
|------|------------|
| `fastboot-burn.bin` | File bootloader u-boot |
| `bootargs.bin` | Konfigurasi parameter boot u-boot |
| `hi_kernel.bin` | Kernel Linux |

---

## Flash ke eMMC dengan HiTool

### Koneksi TTL
- Lihat diagram di file `hi3798mv100-ec6109.jpg`
- Konfigurasi HiTool lihat file `hitool-burn.png`

### Partisi eMMC

| Partisi | Ukuran |
|---------|--------|
| uboot | 1MB |
| bootargs | 1MB |
| kernel | 8MB |
| rootfs | 128MB |

Konfigurasi partisi ada di file `emmc_partitions.xml`

### Mengubah Ukuran Partisi

Jika ingin mengubah ukuran partisi, sesuaikan file berikut:
1. `configs/hi3798mv100/prebuilts/bootargs.txt`
2. `emmc_partitions.xml`

Kemudian generate ulang `bootargs.bin`:

```bash
mkbootargs -s 1M -r bootargs.txt -o bootargs.bin
```

### Konfigurasi bootargs

```
bootcmd=mmc read 0 0x1FFFFC0 0x1000 0x4000;bootm 0x1FFFFC0
bootargs=console=ttyAMA0,115200 root=/dev/mmcblk0p4 rootfstype=ext4 rootwait blkdevparts=mmcblk0:1M(fastboot),1M(bootargs),8M(kernel),128M(rootfs),-(system)
```

### Penjelasan bootcmd

Perintah bootcmd membaca kernel dari eMMC:
- Membaca dari mmc blok 0
- Offset: 2MB (0x1000 = 4096 blok × 512 bytes)
- Ukuran: 8MB (0x4000 = 16384 blok × 512 bytes)
- Load ke memori alamat 0x1FFFFC0
- Boot dari alamat tersebut

### Console Serial untuk Debugging

```
console=ttyAMA0,115200
```

---

## Contoh Output Boot

```
Bootrom start
Boot from eMMC
Starting fastboot ...

System startup
DDR Size: 1GB
CPU: Hi3798Mv100
MMC/SD Card: 7456MB (8GB eMMC)

Starting kernel ...
```

---

## Kompilasi Lanjutan

### Custom Kernel Linux

File konfigurasi kernel:
```
source/kernel/linux-3.18.y/arch/arm/configs/hi3798mv100_defconfig
```

Alur kerja:

```bash
cd source/kernel/linux-3.18.y/

# Load konfigurasi default
make ARCH=arm hi3798mv100_defconfig

# Edit konfigurasi kernel (optional)
make ARCH=arm menuconfig

# Simpan konfigurasi baru
make ARCH=arm savedefconfig

# Copy konfigurasi ke lokasi yang benar
cp defconfig arch/arm/configs/hi3798mv100_defconfig

# Bersihkan hasil kompilasi sebelumnya
make distclean

# Kompilasi ulang kernel
cd $SDK_path
make linux
```

### Parameter Kernel Penting

Pastikan opsi berikut diaktifkan di konfigurasi kernel:
- `devtmpfs` - Filesystem /dev
- `open by fhandle syscalls`
- `cgroup` - Control groups

### Modifikasi u-boot

File konfigurasi u-boot:
```
source/boot/fastboot/include/configs/godbox.h
```

---

## Yang Dibutuhkan

1. **Kabel USB-TTL (UART)** - Untuk koneksi serial ke STB
2. **HiTool** - Software untuk flash ke eMMC (Windows)
3. **Ubuntu 16.04 VM** - Untuk kompilasi kernel (jika ingin custom)

---

## Peringatan

- Proses ini akan menghapus firmware asli STB
- Pastikan backup firmware jika diperlukan
- Resiko brick ada jika proses flash gagal
- Gunakan kabel TTL dengan benar (TX-RX terbalik, GND ke GND)

---

## Referensi

- [GitHub - glinuz/hi3798mv100](https://github.com/glinuz/hi3798mv100)
- HiSTBLinux SDK dari Hisilicon

---

## Lisensi

Silakan gunakan dan modifikasi sesuai kebutuhan. Gunakan dengan resiko sendiri.
