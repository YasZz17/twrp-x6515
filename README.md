# TWRP 3.7.1 untuk Infinix Smart 7 (X6515) — by YasZz

**Tidak resmi. Risiko ditanggung sendiri.** Hanya diuji di satu unit.

## Sebelum flash
- Khusus **X6515** dengan bootloader sudah unlock.
- Kernel dari firmware Android 12 (patch 2024-12). Versi lain belum diuji.
- Backup boot asli slot aktif (`boot_a` atau `boot_b`).

## Pasang
Cek slot aktif, lalu flash ke slot itu (contoh slot a):

    fastboot getvar current-slot
    fastboot flash boot_a twrp-YasZz.img
    fastboot reboot recovery

Masuk TWRP: matikan HP, tahan Volume Atas + Power.
Root hilang setelah flash. Patch `twrp-YasZz.img` dengan Magisk jika perlu root.

## Kembali ke semula
Flash lagi boot asli Anda ke slot yang sama.

## Belum berfungsi
- Dekripsi data
- USB OTG
- Sentuh hanya diuji pada panel Omnivision

## Penyimpanan terbaca 0MB
Penyebab: data terenkripsi dan TWRP ini belum bisa mendekripsi.

**Cara ini menghapus semua data dan mematikan enkripsi**, sehingga data lebih mudah dibaca orang yang memegang HP Anda. Backup dulu. Ada risiko bootloop. Diuji pada SparkOS 13.8, belum pada XOS stock.

Di TWRP > Advanced > Terminal:

    mkdir -p /tmp/v
    mount -o rw /dev/block/mapper/vendor$(getprop ro.boot.slot_suffix) /tmp/v && echo RW_OK

Jika tidak muncul `RW_OK`, **berhenti**. Jika muncul:

    cd /tmp/v/etc
    cp fstab.mt6761 bak.fstab.mt6761
    sed 's/,fileencryption=[^,]*//; s/,keydirectory=[^,]*//' bak.fstab.mt6761 > /tmp/f
    cat /tmp/f > fstab.mt6761
    grep -cE "fileencryption|keydirectory" fstab.mt6761

Hasil harus `0`. Lalu:

    cd /
    sync
    umount /tmp/v

Kemudian **Wipe > Format Data** > ketik `yes` > **Reboot System**.

Jika bootloop: masuk TWRP, mount `vendor` lagi, kembalikan cadangan, lalu Format Data:

    cat /tmp/v/etc/bak.fstab.mt6761 > /tmp/v/etc/fstab.mt6761
