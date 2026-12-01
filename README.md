# Kontribusi
Kode sumber untuk aplikasi android, menggunakan React Native dengan Expo.

## Petunjuk
Sebelum memulai, Anda harus menyiapkan hal berikut:
- Android Studio untuk Windows/MacOS/Linux, unduh di (https://developer.android.com/studio/install?hl=id)
- NodeJS (https://nodejs.org/id/download)
- Unduh eas-cli dengan cara: <code>npm i -g eas-cli@latest</code>
- Pemahaman terhadap React/React Native

Jangan lupa untuk set up android studionya dulu, pastikan bagian Android SDK Platform-Tools tercentang.

### Tentang Expo
Build untuk production dan development menggunakan layanan cloud (expo.dev)
- Jika belum memiliki akun, silahkan membuat akun dulu
- Hubungi Telegram: <a href='https://t.me/kcpix' target='_blank'>@kcpix</a> agar saya dapat memasukkan Anda ke organisasi

### Clone
Untuk berkontribusi ke dalam proyek ini, silahkan ikuti petunjuk berikut:
- Clone repository ini ke komputer Anda (lokal) dengan cara: <code>git clone https://github.com/TheAlexSandro/PBLScanner.git</code>

### Membuat Environment
Anda harus membuat environment dulu agar aplikasi bekerja dengan baik di lokal
- Buka CMD/Terminal
- Buka folder proyek dengan <code>cd [folder path]</code>
- Jalankan <code>npm install</code> di terminal komputer Anda

Buka proyeknya di VSCode dengan cara jalankan <code>code .</code> di terminal

Dan selamat berkontribusi!

## Test
Untuk melakukan test, Anda dapat menggunakan emulator atau menggunakan hp Android Anda.

### Dengan Emulator
Silahkan membuat emulator dulu dengan Android Studio
- Set up Android Studio jika belum hingga muncul tampilan berikut:
<img width="710" height="560" alt="image" src="https://github.com/user-attachments/assets/fe44d754-cb75-4562-8476-8facb42a1b2f" />

- Buka menu More Actions
<img width="292" height="152" alt="image" src="https://github.com/user-attachments/assets/eb582914-dc33-4b29-9c3e-e41f98c70feb" />

- Pilih Virtual Device Manager
<img width="710" height="560" alt="image" src="https://github.com/user-attachments/assets/6395ec62-dcdc-4bfe-b59e-e73526b800d8" />

- Tekan pada Add a new device
<img width="710" height="560" alt="image" src="https://github.com/user-attachments/assets/4492efb4-5afa-4b57-97ed-c94b3d2826e4" />

- Lalu pilih jenis perangkat Phone dan model mana saja, saya akan memakai Pixel 7 Pro
- Jika sudah tekan Next
<img width="688" height="560" alt="image" src="https://github.com/user-attachments/assets/7659e6d6-7d01-4d17-ab0d-8cb7eb970fdb" />

- Pilih sistem image dengan logo bintang
- Dan tekan Finish
- Buka terminal dan kemudian jalankan <code>npx expo start --android</code>
- Tunggu hingga emulator terbuka

### Menggunakan Perangkat Fisik
Saya menggunakan metode ini, berikut caranya:

Anda dapat langsung mengunduh file development di <a href='https://expo.dev/' target='blank_'>expo.dev</a> > masuk ke organisasi <code>pblticketscanner</code> > masuk ke development builds > tekan pada yang paling atas dengan centang hijau > dan install

Atau Anda juga dapat build file development Anda sendiri dengan cara:
- Jalankan <code>eas build --platform android --profile development</code>
- Jangan lupa untuk mengaktifkan server backend dan frontend di local agar bekerja
- Buka organisasi <code>pblticketscanner</code> di <a href='https://expo.dev/' target='blank_'>expo.dev</a> untuk mengunduh file development di sana

<b>Cara menjalankan di hp:</b>
- Buka hp dan pergi ke pengaturan > pergi ke tentang perangkat > klik pada versi > tekan 7x pada nomor kompilasi > masukkan sandi hp jika diminta
- Lalu ke pengaturan tambahan > opsi developer > aktifkan USB debugging

Anda dapat test dengan kabel atau wifi (wireless)

- Test dengan kabel
  - Persiapkan kabel USB Type-C/Bukan
  - Sambungkan antara hp dan komputer
  - <img width="270" height="276" alt="image" src="https://github.com/user-attachments/assets/f63524ba-81c6-4efd-a1dc-5636e3cbe713" />
  - Jika diminta, pilih pada penambatan usb 
  - <img width="450" height="276" alt="image" src="https://github.com/user-attachments/assets/7a98c150-01a7-4154-954b-728630de2926" />

  - Tekan izinkan
- Test dengan wifi (wireless)
  - Komputer dan hp harus disambungkan dengan jaringan wifi yang sama dan tidak boleh menggunakan VPN
  - Persiapkan tools <code>adb</code>, jika Anda sudah set up Android Studio dan mencentang bagian Android SDK Platform-Tools, jika Anda tidak mencentangnya silahkan buka Android Studio lagi
  - <img width="273" height="244" alt="image" src="https://github.com/user-attachments/assets/91c01ee4-1c9b-4f7f-aecf-489319742832" />
  - Pergi ke Settings
  - <img width="688" height="501" alt="image" src="https://github.com/user-attachments/assets/1c0cff0c-a968-4183-8264-e44ea5c5619f" />
  - Pergi ke menu Languages & Frameworks > Android SDK > ke menu SDK Tools > dan centang pada Android SDK Platform-Tools lalu tekan Apply
  - <img width="440" height="259" alt="image" src="https://github.com/user-attachments/assets/e4df77fa-c366-4290-be5d-6af2ce7abd4a" />
  - Tekan OK, estimated download size mungkin akan berbeda beda
  - <img width="510" height="344" alt="image" src="https://github.com/user-attachments/assets/7c7b7bba-5a6b-4cea-ac9e-876d102c66c8" />
  - Tunggu hingga selesai, jika sudah tekan Finish





