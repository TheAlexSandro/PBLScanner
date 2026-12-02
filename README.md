<p align="center">
  <a href="http://pblsmekensa.pages.dev/" target="_blank"><img src="https://storage.letterto.site/assets/logostm.svg?=v2" width="120" align="middle" alt="Logo Stm" /></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://reactnative.dev/" target="_blank"><img src="https://storage.letterto.site/assets/react_native.svg" width="120" align="middle" alt="ReactNative Logo" /></a>
</p>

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
Build untuk production dan development menggunakan layanan cloud (<a href='https://expo.dev/' target='blank_'>expo.dev</a>)
- Jika belum memiliki akun, silahkan membuat akun dulu
- Hubungi Telegram saya agar saya dapat memasukkan Anda ke organisasi

### Clone
Untuk berkontribusi ke dalam proyek ini, silahkan ikuti petunjuk berikut:
- Clone repository ini ke komputer Anda (lokal) dengan cara: <code>git clone https://github.com/pblsmekensa/PBLScanner.git</code>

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
- <img width="710" height="560" alt="image" src="https://github.com/user-attachments/assets/fe44d754-cb75-4562-8476-8facb42a1b2f" />
- Buka menu More Actions
- <img width="292" height="152" alt="image" src="https://github.com/user-attachments/assets/eb582914-dc33-4b29-9c3e-e41f98c70feb" />
- Pilih Virtual Device Manager
- <img width="710" height="560" alt="image" src="https://github.com/user-attachments/assets/6395ec62-dcdc-4bfe-b59e-e73526b800d8" />
- Tekan pada Add a new device
- <img width="710" height="560" alt="image" src="https://github.com/user-attachments/assets/4492efb4-5afa-4b57-97ed-c94b3d2826e4" />
- Lalu pilih jenis perangkat Phone dan model mana saja, saya akan memakai Pixel 7 Pro
- Jika sudah tekan Next
- <img width="688" height="560" alt="image" src="https://github.com/user-attachments/assets/7659e6d6-7d01-4d17-ab0d-8cb7eb970fdb" />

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
- Persiapkan tools <code>adb</code>, jika Anda sudah set up Android Studio dan mencentang bagian Android SDK Platform-Tools maka lewati langkah ini, jika Anda tidak mencentangnya silahkan buka Android Studio lagi
- <img width="273" height="244" alt="image" src="https://github.com/user-attachments/assets/91c01ee4-1c9b-4f7f-aecf-489319742832" />
- Pergi ke Settings
- <img width="688" height="501" alt="image" src="https://github.com/user-attachments/assets/1c0cff0c-a968-4183-8264-e44ea5c5619f" />
- Pergi ke menu Languages & Frameworks > Android SDK > ke menu SDK Tools > dan centang pada Android SDK Platform-Tools lalu tekan Apply
- <img width="440" height="259" alt="image" src="https://github.com/user-attachments/assets/e4df77fa-c366-4290-be5d-6af2ce7abd4a" />
- Tekan OK, estimated download size mungkin akan berbeda beda
- <img width="510" height="344" alt="image" src="https://github.com/user-attachments/assets/7c7b7bba-5a6b-4cea-ac9e-876d102c66c8" />
- Tunggu hingga selesai, jika sudah tekan Finish

### Tutorial Testing
Anda dapat test dengan kabel atau wifi (wireless)

- Test dengan kabel
  - Masuk ke pengaturan tambahan > opsi developer > aktifkan USB debugging
  - Persiapkan kabel USB Type-C/Bukan
  - Sambungkan antara hp dan komputer
  - <img width="270" height="276" alt="image" src="https://github.com/user-attachments/assets/f63524ba-81c6-4efd-a1dc-5636e3cbe713" />
  - Jika diminta, pilih pada penambatan usb 
  - <img width="450" height="276" alt="image" src="https://github.com/user-attachments/assets/7a98c150-01a7-4154-954b-728630de2926" />
  - Tekan Izinkan
  - Cek di terminal dengan perintah <code>adb devices</code>, jika muncul list perangkat maka berhasil
- Test dengan wifi (wireless)
  - Masuk ke pengaturan tambahan > opsi developer > aktifkan wireless debugging
  - Komputer dan hp harus disambungkan dengan jaringan wifi yang sama dan tidak boleh menggunakan VPN
  - <img width="450" height="276" alt="image" src="https://github.com/user-attachments/assets/9b2c80fd-35de-4611-8693-488bdf9beea0" />
  - Tekan Izinkan
  - Masuk ke menu wireless debuggingnya dan tekan pada sambungkan perangkat dengan kode penyambung
  - <img width="450" height="276" alt="image" src="https://github.com/user-attachments/assets/cc9d20cd-45de-4f2f-b489-fc805c4d4721" />
  - Buka terminal dan ketik <code>adb pair IP_ADDRESS:PORT</code>, misal: <code>adb pair 20.20.1.238:44887</code>
  - <img width="307" height="55" alt="image" src="https://github.com/user-attachments/assets/af3c05e9-d2ff-4ea5-ab88-8e2a53a46b4d" />
  - Anda akan ditanya kodenya dan masukkan kode yang diberikan dari hp
  - <img width="403" height="71" alt="image" src="https://github.com/user-attachments/assets/a6e2394f-8aaf-496a-b4ce-24188d022457" />
  - Cek di terminal dengan perintah <code>adb devices</code>, jika muncul list perangkat maka berhasil
 
<b>Jika perangkat sudah tersambung melalui kabel/wireless silahkan jalankan perintah berikut:</b>
- <code>adb reverse tcp:3000 tcp:3000</code>, tekan enter
- <code>adb reverse tcp:8081 tcp:8081</code>, tekan enter

Selesai!

### Cara menjalankan development server
Cara ini diperlukan hanya jika Anda menggunakan file aplikasi development build baik di hp maupun di emulator

Sebelum memulai pastikan file aplikasi versi development build sudah terinstall di hp/emulator Anda, jika sudah lanjut ke:
- Buka terminal dan jalankan <code>npx expo start --dev-client --lan</code>
- Akan muncul:
- <img width="772" height="208" alt="image" src="https://github.com/user-attachments/assets/b1f0e9e7-f08d-480f-948c-5d9d32058cd1" />
- Lalu buka terminal baru dan jalankan <code>adb shell am start -a android.intent.action.VIEW -d "METRO_URI"</code>, METRO_URI diambil dari terminal dengan awalan <code>Metro: </code>. Contoh: <code>adb shell am start -a android.intent.action.VIEW -d "exp+pblticketscanner://__expo_url=http%3A%2F%2F20.20.1.244%3A8081"</code>
- Aplikasi di hp Anda akan terbuka sendiri

Selesai!

## Update
Sebelum memulai coding, ada baiknya untuk memperbarui data di lokal dengan cara:
- Buka terminal dengan direktori folder proyek
- Jalankan <code>git checkout master</code>
- Lalu <code>git pull origin master</code>

## Pull Request
Sudah selesai codingnya? waktunya pull request!
- Sebelum pull request, silahkan ke file app.json > lalu naikkan versinya, misal jika sekarang versi 1.1.1 maka selanjutnya versi 1.1.2 (jangan pernah lupa!)
- Buat branch Anda sendiri dengan cara <code>git checkout -b [nama-branch]</code>
- Jalankan <code>git add .</code>
- Lalu <code>git commit -m [pesan commit]</code>, gunakan commit message yang clear
- Push ke github dengan cara <code>git push -u [nama-branch]</code>
- Jika sudah, silahkan buat PR (Pull Request) di github dan akan direview

## Deployment
Deployment akan saya lakukan sendiri setelah review disetujui

## Kontak
<a href="https://telegram.me/kcpix" target="_blank"><img src="https://storage.letterto.site/assets/telegram-svgrepo-com.svg" width="50" align="middle" alt="Telegram Logo" /></a>

## Thanks
Terimakasih telah ikut membantu berkontribusi dalam proyek ini, mari kita membuat proyek tetap hidup dan mudah bagi semua orang.
