# Menyiapkan Software Yang Diperlukan

Untuk memulai membuat buku angkatan diperlukan beberapa software yang harus terpasang pada komputer anda, sebagai berikut:

* [Git](https://git-scm.com)
* [Github Desktop](https://desktop.github.com)
* [Visual Studio Code](https://code.visualstudio.com)

Pastikan juga anda memiliki akun Github, anda dapat melakukan registrasi pada [github.com](https://github.com).

**Git** adalah adalah *Version Control System* yang digunakan untuk melacak perubahan pada kode sumber dan mengkoordinasi pekerjaan bersama dalam proyek pengembangan perangkat lunak.

**Github Desktop** adalah sebuah perangkat lunak yang disediakan oleh Github untuk mempermudah pengguna untuk melakukan integrasi antara Git dan Github dan melakukan beberapa pengaturan.

**Visual Studio Code** adalah *Code Editor* yang terintegrasi dengan Git untuk mempermudah pengembangan perangkat lunak.

## Menyiapkan Git

Untuk menginstall Git anda perlu mendownloadnya melalui [git-scm.com](https://git-scm.com).

<img src="https://i.ibb.co/SBBzxCm/01-git-download.png" alt="01-git-download" width="540" />

Kemudian lakukan instalasi dan biarkan semua pengaturan pada kondisi default.

<img src="https://i.ibb.co/NLFpv6M/02-git-instalation.png" alt="02-git-instalation" width="540" />

## Menyiapkan Github Desktop 

Setelah Git berhasil terinstall di komputer anda, anda dapat menginstall Github Desktop yang telah didownload pada [desktop.github.com](https://desktop.github.com).

<img src="https://i.ibb.co/zP3qCBN/03-git-desktop-download.png" alt="03-git-desktop-download" width="540" />

Anda dapat membuka Github Desktop dan masuk ke menu `File -> Options` untuk melakukan beberapa konfigurasi.

<img src="https://i.ibb.co/8xvvyps/04-github-desktop-options.png" alt="04-github-desktop-options" width="540" />

Kemudian anda dapat melakukan integrasi dengan akun Github yang telah dibuat pada menu `Accounts`, kemudian klik tombol `Sign In` dan anda akan diarahkan ke browser dan diminta untuk melakukan autentikasi pada akun Github anda.

<div>
    <img src="https://i.ibb.co/gJ8nrZH/05-github-desktop-account-not-logged-in.png" alt="05-github-desktop-account-not-logged-in" width="540" />
    <img src="https://i.ibb.co/1qFSgkm/06-github-desktop-account-logged-in.png" alt="06-github-desktop-account-logged-in" width="540" />
</div>

Setelah melakukan integrasi dengan akun Github, kemudian masuk ke menu `Git` dan isi kolom nama dan email sesuai dengan akun Github yang terdaftar.

<img src="https://i.ibb.co/0q9r0Jx/07-github-desktop-git-option.png" alt="07-github-desktop-git-option" width="540" />

## Menyiapkan Visual Studio Code

Lakukan instalasi Visual Studio Code yang telah didownload pada [code.visualstudio.com](https://code.visualstudio.com).

<img src="https://i.ibb.co/TY2rVqg/08-vscode-download.png" alt="08-vscode-download" width="540" />

Lakukan instalasi dan biarkan semua pengaturan pada kondisi default.

<img src="https://i.ibb.co/pbw3m6M/09-vscode-installation.png" alt="09-vscode-installation" width="540" />

# Membuat Buku Angkatan

## Membuat Repository Buku Angkatan

Buatlah sebuah folder dengan nama `buku-angkatan`, kemudian masukan folder tersebut ke dalam Visual Studio Code dendan menekan tombol `Open Folder` pada menu `Explorer`.

<img src="https://i.ibb.co/5xjNNy1/10-vscode-open-folder.png" alt="10-vscode-open-folder" width="540" />

Setelah folder terbuka, anda dapat masuk ke menu `Source Control` pada sidebar untuk membuat sebuah repository baru berdasarkan folder yang telah dibuat dengan menekan tombol `Initialize Repository`. **Repository** adalah folder untuk penyimpanan proyek untuk melacak semua perubahan dalam kode sumber.

<img src="https://i.ibb.co/b1vzBQf/11-vscode-init-repo.png" alt="11-vscode-init-repo" width="540" />

## Memasukkan Data Anggota

Pada menu `Explorer`, mulailah dengan membuat sebuah folder sebuah dengan penamanaan sesuai NIM masing-masing anggota dan masukkan gambar dengan format `{nim}_foto.png`. Kemudian buatlah file untuk menulis biodata dengan format `README.md`, disini anda dapat menulis biodata dengan menggunakan sintaks Markdown. **Markdown** adalah bahasa markup yang digunakan untuk menulis teks dengan format yang lebih kompleks dengan menambahkan elemen seperti heading, list, link, dan lainnya. Untuk melihat dan mempelajari sintaks Markdown lebih lanjut dapat dilihat pada [markdownguide.org/cheat-sheet](https://markdownguide.org/cheat-sheet). Untuk mendapatkan gambar-gambar yang diperlukan anda dapat mendownloadnya melalui [Google Drive](https://drive.google.com/drive/folders/1wHvHhNya24xD3A_w0F-Y3mxPgPXeTNb7?usp=sharing).


<img src="https://i.ibb.co/df7Jcxz/12-vscode-insert-data.png" alt="12-vscode-insert-data" width="540" />


Setiap perubahan data anggota dapat direkam dengan melakukan perintah Commit pada Git. **Commit** adalah perintah untuk merekam perubahan ke dalam repository dan menyisipkan pesan untuk menjelaskan perubahan yang terjadi. Pada Visual Studio Code, Commit dapat dilakukan dengan masuk ke menu `Source Control`. Git akan melacak setiap perubahan pada file, kita dapat memilih file mana saja yang ingin direkam pada sebuah commit dan memberikan pesan yang menjelaskan perubahan yang terjadi pada kolom yang disediakan. Berikan pesan pada commit yang dibuat dengan format `Memasukkan data anggota {nim}`, kemudian tekan tombol `Commit`.

<img src="https://i.ibb.co/fM5sBw7/13-vscode-commit-data.png" alt="13-vscode-commit-data" width="540" />

Ulangi langkah-langkah diatas hingga semua data anggota sudah terekam pada repository. Kemudian buatlah `README.md` pada folder utama untuk membuat daftar anggota dan lakukan commit dengan pesan `Membuat daftar anggota`.

<img src="https://i.ibb.co/tQ06RSL/14-vscode-make-list.png" alt="14-vscode-make-list" width="540" />

## Melakukan Publikasi ke Github

Repository yang dibuat pada dasarnya disimpan secara lokal di komputer anda, anda dapat menggunggahnya ke dalam Github melalui menu `Source Control`, kemudian tekan tombol `Publish Branch`. Jika anda pertama kali melakukan publikasi, maka Visual Studio Code akan mengauntentikasi akun Github anda melalui browser. Nama repository secara default akan mengikuti nama folder, kemudian pilih opsi `public repository` agar repository yang anda unggah dapat dilihat secara publik. Kemudian anda 

<div>
    <img src="https://i.ibb.co/vsxVhcC/15-vscode-publish-progress.png" alt="15-vscode-publish-progress" width="540" />
    <img src="https://i.ibb.co/gzx157M/16-vscode-publish-success.png" alt="16-vscode-publish-success" width="540" />
</div>

Kemudian anda dapat melihat repository anda melalui situs Github melalui link yang sudah disediakan yang biasanya memiliki format `https://github.com/{username}/{repository-name}`.

<img src="https://i.ibb.co/wyHb8qT/17-github-website.png" alt="17-github-website" width="540" />


## Melihat dan Melakukan Perubahan

Anda dapat menambahkan repository anda ke Github Desktop untuk mendapat beberapa fitur dengan menekan tombol `Add an Existing Repository from your hard drive`, lalu pilih folder tempat repository anda disimpan

<div>
    <img src="https://i.ibb.co/F8VW8KR/18-github-desktop-open.png" alt="18-github-desktop-open" width="540" />
    <img src="https://i.ibb.co/mFWygX7/19-github-desktop-choose-folder.png" alt="19-github-desktop-choose-folder" width="540" />
</div>

Saat repository anda sudah terbuka melalui Github Desktop anda dapat melihat riwayat dari commit yang telah dibuat melalui menu `history`.

<img src="https://i.ibb.co/QngWzTT/20-github-desktop-history.png" alt="20-github-desktop-history" width="540" />

Jika terdapat data-data yang salah ketika melakukan pengisian data, anda dapat mengubahnya melalui Visual Studio Code dan melakukan commit dengan pesan `Mengubah data anggota {nim}`. Saat repository anda sudah terhubung dengan Github, setiap commit yang dilakukan perlu anda sinkronisasi dengan menekan tombol `Sync Changes`.

<div>
    <img src="https://i.ibb.co/HPb3Xyp/21-vscode-change-data.png" alt="21-vscode-change-data" width="540" />
    <img src="https://i.ibb.co/c1mbW3D/22-vscode-change-sync.png" alt="22-vscode-change-sync" width="540" />
</div>