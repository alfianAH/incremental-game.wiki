# Technical Features

## Unlock Resource

Ketika koin yang dimiliki player sudah cukup atau lebih besar daripada harga resource yang belum dibuka, maka player dapat membuka (unlock) resource tersebut.

### Solution A

Masing-masing resource memiliki script tersendiri. Dalam script tersebut, resource memiliki kepribadiannya masing-masing, misal berapa koin yang dibutuhkan untuk unlock dan upgrade. Resource yang bentuknya button diberikan listener untuk mengecek apakah resource tersebut sudah di unlock atau belum. Jika belum, maka resource perlu di unlock. Dan untuk mengaktifkan resource dibuat sebuah game manager yang melihat ada berapa banyak resource yang ingin dibuat. Lalu melakukan iterasi dalam resource tersebut, dan keluar dari loop (break) ketika resource yang ingin diaktifkan sudah didapatkan.

### Selected Implementation
Implementasi yang digunakan adalah solution A. Karena sampai sekarang belum ada solusi lain.


## Upgrade Resource

Ketika resource sudah di unlock, maka player dapat mengupgrade resource tersebut untuk mendapatkan koin yang lebih banyak.

### Solution A

Masing-masing resource memiliki script tersendiri. Dalam script tersebut, resource memiliki kepribadiannya masing-masing, misal berapa koin yang dibutuhkan untuk unlock dan upgrade. Resource yang bentuknya button diberikan listener untuk mengecek apakah resource tersebut sudah di unlock atau belum. Jika sudah, maka resource sudah bisa di upgrade. Cek kondisi koin apakah sudah cukup untuk melakukan upgrade. Jika sudah cukup, maka upgrade level resource dan kurangi koin yang dimiliki.

### Selected Implementation

Implementasi yang digunakan adalah solution A. Karena sampai sekarang belum ada solusi lain.


## Auto Collect Resource

Auto collect koin dari resource yang dimiliki player. Koin akan bertambah dengan sendirinya per detik sesuai dengan value yang diberikan dari masing-masing resource dan masing-masing level dari resource.

### Solution A

Masing-masing resource memiliki script tersendiri. Dan untuk value auto collect dari masing-masing resource adalah output yang sudah ditentukan dikalikan dengan level resource. Dan pada game manager dilakukan hitungan per detik, dan akan dilakukan auto collect. Auto collect dilakukan dengan iterasi di semua resource yang aktif dan mendapatkan output dari masing-masing resource. Lalu dikalikan dengan persentase auto collect. Dan kemudian hasilnya ditambahkan ke koin.

### Solution B

Masing-masing resource memiliki script tersendiri. Dan untuk value auto collect dari masing-masing resource adalah output yang sudah ditentukan dikalikan dengan level resource. Dan pada game manager dilakukan hitungan per detik, dan akan dilakukan auto collect. Auto collect dilakukan dengan mendapatkan output pada game manager. Output tersebut ditambahkan valuenya ketika player menekan upgrade atau unlock resource. Lalu dikalikan dengan persentase auto collect. Dan kemudian hasilnya ditambahkan ke koin.

### Selected Implementation

Implementasi yang dilakukan adalah solution B. Dikarenakan solution A melakukan looping di dalam Update yang membutuhkan resource yang lebih besar jika resource semakin banyak. Maka dari itu, lebih baik output di dapatkan saat player melakukan unlock atau upgrade karena hanya pada saat itulah value dari output berubah.


## Unlock Resource Achievement

Ketika player berhasil membuka (unlock) resource, maka player akan mendapatkan achievement.

### Solution A

Buat class untuk achievement data. Selanjutnya buat list dari class achievement data. List ini nanti digunakan untuk mencocokkan tipe dan nama achievement yang didapatkan. Ketika sesuai, maka achievement akan ditampilkan. Pemanggilannya sendiri dilakukan ketika player melakukan transaksi saat membuka (unlock) resource.

### Selected Implementation

Implementasi yang digunakan adalah solution A. Karena sampai sekarang belum ada solusi lain.


## Gold Milestone Achievement

Ketika player berhasil mendapatkan emas dengan jumlah yang sudah ditentukan, maka player akan mendapatkan achievement, agar player menjadi penasaran akan achievement yang akan didapatkan ketika menyentuh jumlah koin tertentu.

### Solution A

Buat class untuk achievement data. Selanjutnya buat list dari class achievement data. List ini nanti digunakan untuk mencocokkan tipe dan nama achievement yang didapatkan. Ketika sesuai, maka achievement akan ditampilkan. Pemanggilannya sendiri dilakukan di Update pada game manager.

### Selected Implementation

Implementasi yang digunakan adalah solution A. Karena sampai sekarang belum ada solusi lain.


## Save Data to Cloud and Local

Save data seperti data banyak koin dan level resource di Cloud Storage dan Local Storage. Data ini juga nanti akan digunakan untuk meload data ke local device. Ketika data yang ada di local storage dihapus, maka data bisa dipulihkan dengan mengambil data dari cloud.

### Solution A

Buat class UserProgressData yang menampung variabel-variabel yang akan di save, misalnya banyak koin, level resource. Setelah itu, ubah class tersebut menjadi JSON. Lalu dapatkan storage cloud. Data JSON tersebut yang nantinya akan disimpan di storage cloud yang didapatkan tadi. Data JSON juga akan disimpan di local storage dengan menggunakan PlayerPrefs.

### Selected Implementation

Implementasi yang digunakan adalah solution A. Karena sampai sekarang belum ada solusi lain.

 
## Load Data from Cloud

Load data dari storage cloud.

### Solution A

Pertama-tama, dapatkan cloud storage-nya terlebih dahulu. Kemudian dapatkan datanya dalam bentuk JSON. Lalu konversi data JSON tersebut ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka load scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage.

### Selected Implementation

Implementasi yang digunakan adalah solution A. Karena sampai sekarang belum ada solusi lain.


## Load Data from Local

Load data dari storage local.

### Solution A

Pertama-tama, cek key data di PlayerPrefs. Jika didapatkan key data, maka load data tersebut menggunakan PlayerPrefs. Data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class UserProgressData. Jika tidak didapatkan key datanya, maka perlu dibuatkan key baru dan load permainan baru.

### Selected Implementation

Implementasi yang digunakan adalah solution A. Karena sampai sekarang belum ada solusi lain.