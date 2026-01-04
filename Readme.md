# Skrip Video: Deployment Aplikasi Web PHP dari GitHub di Ubuntu Server

## Pembukaan (0:00 - 0:30)

**[On Screen: Title Card]**

"Selamat pagi/siang Bapak/Ibu. Pada kesempatan ini, saya akan mendemonstrasikan proses deployment aplikasi web PHP dari GitHub repository ke Ubuntu Server. Saya menggunakan Apache2 sebagai web server dan MariaDB sebagai database management system. Deployment ini saya lakukan pada fresh installation Ubuntu Server untuk memastikan prosesnya dapat direplikasi dengan baik. Baik, saya akan mulai menjelaskan langkah-langkahnya."

---

## Prerequisites (0:30 - 1:00)

**[On Screen: Tampilkan spesifikasi]**

"Sebelum saya mulai proses deployment, ini adalah spesifikasi dan requirement yang saya persiapkan:
- Ubuntu Server 20.04 LTS fresh installation
- Akses root privileges melalui sudo
- Koneksi internet yang stabil
- Repository GitHub yang sudah berisi source code aplikasi web PHP
- Basic understanding tentang Linux command line

Dengan requirement tersebut, saya akan memulai proses setup."

---

## Step 1: Update Sistem (1:00 - 2:00)

**[On Screen: Tampilkan terminal]**

"Langkah pertama yang saya lakukan adalah melakukan system update. Ini merupakan best practice untuk memastikan semua package repository dalam kondisi terbaru sebelum melakukan instalasi komponen lain."

```bash
sudo apt update
sudo apt upgrade -y
```

"Command `apt update` akan melakukan refresh terhadap package list dari repository, sedangkan `apt upgrade` akan menginstall semua update yang tersedia. Saya menggunakan flag `-y` untuk auto-confirm sehingga proses berjalan tanpa interupsi. Proses ini membutuhkan waktu beberapa menit tergantung kecepatan internet dan jumlah package yang perlu diupdate."

---

## Step 2: Install Apache2 Web Server (2:00 - 3:00)

**[On Screen: Terminal dengan command]**

"Selanjutnya, saya akan menginstall Apache2 sebagai web server."

```bash
sudo apt install apache2 -y
```

"Setelah instalasi selesai, saya akan menjalankan service Apache2 dan mengaktifkannya agar berjalan otomatis saat system boot."

```bash
sudo systemctl start apache2
sudo systemctl enable apache2
```

"Kemudian saya verifikasi bahwa Apache2 sudah berjalan dengan baik:"

```bash
sudo systemctl status apache2
```

**[On Screen: Tampilkan output status]**

"Seperti yang terlihat, service Apache2 sudah dalam status 'active (running)', yang menandakan instalasi berhasil."

---

## Step 3: Install MariaDB (3:00 - 4:00)

**[On Screen: Terminal]**

"Komponen kedua yang saya install adalah MariaDB sebagai database management system."

```bash
sudo apt install mariadb-server mariadb-client -y
```

"Sama seperti Apache, saya start service MariaDB dan enable untuk autostart:"

```bash
sudo systemctl start mariadb
sudo systemctl enable mariadb
```

"Saya verifikasi status service:"

```bash
sudo systemctl status mariadb
```

"MariaDB sudah terinstall dengan baik. Konfigurasi security akan saya lakukan setelah semua komponen terinstall."

---

## Step 4: Install PHP dan Extensions (4:00 - 5:00)

**[On Screen: Terminal]**

"Berikutnya saya install PHP beserta extension-extension yang diperlukan untuk menjalankan aplikasi web."

```bash
sudo apt install php libapache2-mod-php php-mysql php-cli php-curl php-gd php-mbstring php-xml php-zip php-json -y
```

"Package yang saya install meliputi:
- `php`: Core PHP interpreter
- `libapache2-mod-php`: Module untuk integrasi PHP dengan Apache
- `php-mysql`: Extension untuk koneksi ke MariaDB
- Extension lainnya seperti curl, gd, mbstring, xml, dan zip yang umumnya dibutuhkan oleh aplikasi web modern"

"Saya cek versi PHP yang terinstall:"

```bash
php -v
```

**[On Screen: Tampilkan PHP version]**

---

## Step 5: Install Git (5:00 - 5:30)

**[On Screen: Terminal]**

"Untuk dapat melakukan clone repository dari GitHub, saya perlu menginstall Git version control system."

```bash
sudo apt install git -y
```

"Verifikasi instalasi Git:"

```bash
git --version
```

**[On Screen: Tampilkan Git version]**

---

## Step 6: Setup UFW Firewall (5:30 - 7:00)

**[On Screen: Terminal]**

"Setelah semua komponen utama terinstall, saya akan mengkonfigurasi firewall menggunakan UFW (Uncomplicated Firewall) sebagai langkah security hardening."

"Pertama, saya allow koneksi SSH untuk memastikan akses remote tidak terputus:"

```bash
sudo ufw allow OpenSSH
```

"Kemudian saya allow traffic untuk web server (HTTP dan HTTPS):"

```bash
sudo ufw allow 'Apache Full'
```

"Profile 'Apache Full' akan membuka port 80 untuk HTTP dan port 443 untuk HTTPS. Alternatifnya bisa dengan cara:"

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

"Sekarang saya enable UFW:"

```bash
sudo ufw enable
```

**[On Screen: Tampilkan warning prompt]**

"Sistem akan memberikan warning, saya konfirmasi dengan mengetik 'y'. Kemudian saya cek status firewall:"

```bash
sudo ufw status
```

**[On Screen: Tampilkan status output]**

"Seperti yang terlihat, port 22 (SSH), 80 (HTTP), dan 443 (HTTPS) sudah dalam status ALLOW. Firewall configuration sudah selesai."

---

## Step 7: Konfigurasi MariaDB Security (7:00 - 8:30)

**[On Screen: Terminal]**

"Sekarang saya akan menjalankan security configuration untuk MariaDB menggunakan built-in script."

```bash
sudo mysql_secure_installation
```

**[On Screen: Tampilkan setiap prompt]**

"Script ini akan menanyakan beberapa pertanyaan untuk security hardening:

1. **Enter current password for root**: Saya tekan ENTER karena belum ada password yang di-set
2. **Switch to unix_socket authentication**: Saya pilih **N**
3. **Change the root password**: Saya pilih **Y** dan membuat strong password
4. **Remove anonymous users**: Saya pilih **Y** untuk menghapus anonymous user
5. **Disallow root login remotely**: Saya pilih **Y** untuk disable remote root login
6. **Remove test database**: Saya pilih **Y** untuk menghapus test database
7. **Reload privilege tables**: Saya pilih **Y** untuk reload privileges"

"Password root MariaDB yang saya buat ini akan saya catat untuk digunakan nanti saat membuat database."

---

## Step 8: Konfigurasi PHP di Apache (8:30 - 9:30)

**[On Screen: Terminal]**

"Saya perlu melakukan konfigurasi agar Apache memprioritaskan file PHP dibanding file HTML dalam directory index."

```bash
sudo nano /etc/apache2/mods-enabled/dir.conf
```

**[On Screen: Tampilkan isi file]**

"Saya edit file ini dengan memindahkan `index.php` ke posisi pertama setelah directive `DirectoryIndex`:"

```apache
<IfModule mod_dir.c>
    DirectoryIndex index.php index.html index.cgi index.pl index.xhtml index.htm
</IfModule>
```

"Saya save dengan `CTRL + X`, kemudian `Y`, dan `ENTER`."

"Untuk apply perubahan ini, saya restart Apache service:"

```bash
sudo systemctl restart apache2
```

---

## Step 9: Verifikasi Apache Installation (9:30 - 10:00)

**[On Screen: Browser]**

"Saya akan melakukan verifikasi bahwa Apache sudah berfungsi dengan baik. Pertama, saya cek IP address server:"

```bash
hostname -I
```

**[On Screen: Tampilkan IP output]**

"Kemudian saya akses IP address tersebut melalui web browser."

**[On Screen: Tampilkan Apache default page]**

"Seperti yang terlihat, Apache default page sudah muncul dengan baik, yang berarti web server sudah berfungsi."

---

## Step 10: Clone Repository dari GitHub (10:00 - 11:00)

**[On Screen: Terminal]**

"Sekarang saya akan melakukan clone project aplikasi dari GitHub repository. Saya navigate ke web root directory Apache:"

```bash
cd /var/www/html
```

"Saya hapus default index file dari Apache:"

```bash
sudo rm index.html
```

"Kemudian saya clone repository. Dalam demonstrasi ini, saya menggunakan repository saya sendiri:"

```bash
sudo git clone https://github.com/username/project-saya.git
```

**[On Screen: Tampilkan proses clone]**

"Proses cloning sedang berjalan. Setelah selesai, saya masuk ke directory project:"

```bash
cd project-saya
```

"Saya list isi directory untuk memastikan semua file sudah ter-clone dengan lengkap:"

```bash
ls -la
```

**[On Screen: Tampilkan file list]**

---

## Step 11: Set File Permissions (11:00 - 12:00)

**[On Screen: Terminal]**

"Step penting berikutnya adalah mengatur ownership dan permissions untuk memastikan Apache dapat mengakses file-file aplikasi dengan proper."

"Saya set ownership ke user `www-data`, yang merupakan default user untuk Apache:"

```bash
sudo chown -R www-data:www-data /var/www/html/project-saya
```

"Kemudian saya set permissions dengan nilai 755:"

```bash
sudo chmod -R 755 /var/www/html/project-saya
```

"Permission 755 memberikan owner full access (read, write, execute), sedangkan group dan others hanya read dan execute. Ini merupakan permission yang aman dan appropriate untuk web application files."

---

## Step 12: Membuat Database (12:00 - 13:30)

**[On Screen: Terminal]**

"Sekarang saya akan membuat database untuk aplikasi. Saya login ke MariaDB menggunakan root account:"

```bash
sudo mysql -u root -p
```

"Saya masukkan password root yang sudah saya set sebelumnya."

**[On Screen: Tampilkan MySQL prompt]**

"Di dalam MySQL prompt, saya execute beberapa SQL command untuk membuat database dan user:"

```sql
CREATE DATABASE webphp_db;
CREATE USER 'webphp_user'@'localhost' IDENTIFIED BY 'P@ssw0rd123';
GRANT ALL PRIVILEGES ON webphp_db.* TO 'webphp_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

**[On Screen: Tampilkan setiap command]**

"Yang saya lakukan adalah:
- Membuat database dengan nama `webphp_db`
- Membuat user `webphp_user` dengan password yang secure
- Grant full privileges pada database tersebut kepada user yang baru dibuat
- Flush privileges untuk apply perubahan
- Exit dari MySQL prompt

Credentials ini akan saya gunakan untuk konfigurasi koneksi database di aplikasi."

---

## Step 13: Import Database Schema (13:30 - 14:30)

**[On Screen: Terminal]**

"Aplikasi saya memiliki SQL file yang berisi database schema. Saya perlu import file ini ke database yang baru dibuat. Pertama, saya cek keberadaan SQL file:"

```bash
ls -l *.sql
```

**[On Screen: Tampilkan file SQL]**

"File `database.sql` sudah ada. Sekarang saya import file ini:"

```bash
mysql -u webphp_user -p webphp_db < database.sql
```

"Saya masukkan password untuk user `webphp_user`."

**[On Screen: Tampilkan proses import]**

"Import berhasil tanpa error. Saya bisa verifikasi dengan login ke database dan melihat tables yang sudah dibuat:"

```bash
mysql -u webphp_user -p webphp_db -e "SHOW TABLES;"
```

**[On Screen: Tampilkan table list]**

"Semua tables sudah berhasil dibuat sesuai dengan schema."

---

## Step 14: Konfigurasi Database Connection (14:30 - 15:30)

**[On Screen: Terminal]**

"Sekarang saya perlu mengkonfigurasi aplikasi agar dapat connect ke database. Saya cek struktur project untuk menemukan file konfigurasi:"

```bash
ls -la | grep config
```

**[On Screen: Tampilkan hasil]**

"Terdapat file `config.php` yang merupakan file konfigurasi database. Saya edit file ini:"

```bash
sudo nano config.php
```

**[On Screen: Tampilkan isi file]**

"Saya update database credentials sesuai dengan yang sudah saya buat:"

```php
<?php
define('DB_HOST', 'localhost');
define('DB_USER', 'webphp_user');
define('DB_PASS', 'P@ssw0rd123');
define('DB_NAME', 'webphp_db');
?>
```

"Struktur configuration file bisa berbeda tergantung framework atau struktur aplikasi, namun pada dasarnya hanya perlu menyesuaikan host, user, password, dan database name."

"Saya save perubahan dengan `CTRL + X`, `Y`, dan `ENTER`."

---

## Step 15: Konfigurasi Virtual Host (15:30 - 17:00)

**[On Screen: Terminal]**

"Untuk better organization dan flexibility, saya akan membuat Apache Virtual Host configuration untuk aplikasi ini."

```bash
sudo nano /etc/apache2/sites-available/webphp.conf
```

**[On Screen: Tampilkan konfigurasi]**

"Saya masukkan konfigurasi Virtual Host sebagai berikut:"

```apache
<VirtualHost *:80>
    ServerAdmin admin@localhost
    DocumentRoot /var/www/html/project-saya
    ServerName localhost

    <Directory /var/www/html/project-saya>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/webphp_error.log
    CustomLog ${APACHE_LOG_DIR}/webphp_access.log combined
</VirtualHost>
```

"Konfigurasi ini mencakup:
- `DocumentRoot` yang menunjuk ke directory aplikasi
- Directory directive dengan permission yang appropriate
- Error log dan access log yang terpisah untuk monitoring"

"Saya save file ini, kemudian enable site configuration:"

```bash
sudo a2ensite webphp.conf
```

"Saya juga enable module rewrite yang sering dibutuhkan oleh aplikasi web modern:"

```bash
sudo a2enmod rewrite
```

"Disable default site configuration:"

```bash
sudo a2dissite 000-default.conf
```

"Sebelum restart, saya test konfigurasi Apache untuk memastikan tidak ada syntax error:"

```bash
sudo apache2ctl configtest
```

**[On Screen: Tampilkan output]**

"Output menunjukkan 'Syntax OK', saya proceed dengan restart Apache:"

```bash
sudo systemctl restart apache2
```

---

## Step 16: Test PHP Functionality (17:00 - 18:00)

**[On Screen: Terminal]**

"Sebelum test aplikasi, saya akan memverifikasi bahwa PHP berfungsi dengan baik dengan Apache. Saya buat test file:"

```bash
sudo nano /var/www/html/info.php
```

"Saya masukkan PHP code untuk menampilkan informasi PHP:"

```php
<?php
phpinfo();
?>
```

"Save dan exit. Kemudian saya akses file ini melalui browser:"

```
http://[ip-server]/info.php
```

**[On Screen: Tampilkan halaman phpinfo]**

"Seperti yang terlihat, halaman phpinfo() menampilkan detail konfigurasi PHP lengkap, yang mengkonfirmasi bahwa PHP sudah terintegrasi dengan baik dengan Apache."

"Setelah verifikasi selesai, saya hapus file ini karena tidak boleh exposed di production environment:"

```bash
sudo rm /var/www/html/info.php
```

---

## Step 17: Verifikasi Aplikasi (18:00 - 19:00)

**[On Screen: Browser]**

"Sekarang saya akan melakukan testing terhadap aplikasi yang sudah di-deploy. Saya akses aplikasi melalui browser:"

```
http://[ip-server]/
```

**[On Screen: Tampilkan aplikasi berhasil load]**

"Seperti yang dapat Bapak/Ibu lihat, aplikasi sudah berhasil di-deploy dan berjalan dengan baik tanpa error. Home page aplikasi muncul dengan proper, yang menandakan bahwa:
- Apache berhasil serve file PHP
- Database connection berfungsi dengan baik
- Semua configuration sudah correct"

---

## Step 18: Testing Database Connectivity (19:00 - 19:30)

**[On Screen: Browser/Aplikasi]**

"Saya akan test beberapa fitur aplikasi untuk memastikan database connectivity berfungsi dengan baik."

**[On Screen: Tampilkan test CRUD operations]**

"Seperti yang terlihat, operasi Create, Read, Update, dan Delete terhadap database berfungsi dengan normal. Ini mengkonfirmasi bahwa konfigurasi database dan permissions sudah setup dengan benar."

---

## Troubleshooting Common Issues (19:30 - 20:30)

**[On Screen: Terminal]**

"Saya akan menjelaskan beberapa potential issues yang mungkin terjadi dan cara mengatasinya:

**1. Error 403 Forbidden:**
Biasanya disebabkan oleh permission issue. Solusinya:
```bash
sudo chmod -R 755 /var/www/html/project-saya
sudo chown -R
