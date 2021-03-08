Apa itu DNS server? Singkatnya, DNS adalah sebuah sistem yang mengubah URL website ke dalam bentuk IP Address. Tanpa DNS, Anda harus mengetikkan IP Address secara lengkap ketika ingin mengunjungi sebuah website.

Jika Anda penasaran penjelasan lebih lengkapnya, jangan beranjak dari artikel ini ya. Sebab di sini, kami akan jelaskan lengkap pengertian DNS dan fungsinya, bagian-bagian dari DNS, cara kerja DNS, dan cara melakukan setting DNS domain.

fungsi DNS:

1 Meminta informasi IP Address sebuah website berdasarkan nama domain.

2 Meminta informasi URL sebuah website berdasarkan IP Address yang dimasukkan.

3 Mencari server yang tepat untuk mengirimkan email.


Kelebihan DNS
Berikut ini adalah beberapa manfaat penggunaan DNS dalam aktivitas berinternet:

Lebih Mudah untuk Berinternet. Dibanding mengingat deretan angka IP address, tentu akan lebih nyaman untuk mengingat nama website. Hadinya DNS telah berhasil menjembatani komunikasi antara pengguna internet dengan komputer.

Lebih Konsisten dalam Penggunaan. Anda bisa menggunakan nama DNS yang sama meskipun ada perubahan pada IP Address yang digunakan. Dengan demikian, akses pengunjung ke salah satu website tetap bisa dilakuakan meskipun telah terjadi penggantian IP Address.

Lebih Mudah Dikonfigurasi. Saat terjadi kendala pada IP Address yang digunakan, Anda bisa mengganti dengan IP yang berbeda dengan mudah. Cukup dengan melakukan update data pencocokan DNS dan IP Address. Hal ini akan dijelaskan lebih lanjut pada Cara Kerja DNS.

Lebih Aman. Ketika menggunakan sistem DNS, semua aktivitas transfer data online akan melalui server DNS yang terjaga keamanannya. Sistem tersebut akan mencegah upaya peretasan yang coba dilakukan oleh pihak tidak bertanggung jawab. Jadi, website akan menjadi lebih aman.

Berikut adalah cara konfigurasi DNS Server

1. Ketik perintah **apt-getinstall bind9**

![1](https://user-images.githubusercontent.com/78783992/110319745-e5b4e800-8041-11eb-81a4-03bc92195398.png)

2. Jika sudah selesai,lanjut masukkan perintah **nano /etc/hostname** ,jika sudah masukan hostname yang kalian inginkan lalu simpan.

![2](https://user-images.githubusercontent.com/78783992/110319749-e6e61500-8041-11eb-9677-a477942dad68.png)

3. Selanjutnya masukkan perintah **nano /etc/host**,jika sudah seperti gambar dibawah ini lalu simpan

![3](https://user-images.githubusercontent.com/78783992/110319751-e77eab80-8041-11eb-87cf-ea165b2dfe6f.png)

4. Lanjut masukkan perintah **cd /etc/bind**,lalu cek direoktori tersebut dengan perintah **ls**

![4](https://user-images.githubusercontent.com/78783992/110319754-e8174200-8041-11eb-8c3c-9e90986e2bed.png)

5. masukkan perintah **cp.db.127 db.27** & **cp dn.local db.domain** ,untuk mengcopy file,lalu cek kembali setelah dicopy

![5](https://user-images.githubusercontent.com/78783992/110319756-e8174200-8041-11eb-9c81-760187d108a4.png)

6. Selanjutnya masukan perintah **nano named.conf.default.zones**,lalu ikuti seperti gambar dibawah ini

![6](https://user-images.githubusercontent.com/78783992/110319762-e8afd880-8041-11eb-9324-6922db833b52.png)

7. lalu masukan perintah db.27,lalu ikuti seperti gambar dibawah

![7](https://user-images.githubusercontent.com/78783992/110319763-e9486f00-8041-11eb-89ce-0485237498be.png)

8. masukan perintah **db.domain** lakukan hal yang sama

![8](https://user-images.githubusercontent.com/78783992/110319765-e9486f00-8041-11eb-930a-2dfc433c22cf.png)

9. lalu masukkan **nano /etc/resolve.conf** ikuti seperti gambar dibawah

![9](https://user-images.githubusercontent.com/78783992/110319766-e9e10580-8041-11eb-8e50-4d1b3002fa56.png)

10. lakukan restart network dengan perintah **/etc/init.d/networking restart** jika sudah pastikan sama seperti gambar dibawah ini

![10](https://user-images.githubusercontent.com/78783992/110322187-4e519400-8045-11eb-9979-58b4f51f10fa.png)

11. Kemudian cek apakah dns telah listen dengan perintah netstat -tulpen.

![11](https://user-images.githubusercontent.com/78783992/110322190-4eea2a80-8045-11eb-8a75-72cf6ac5c428.png)

12. Install paket dnsutils dengan perintah apt-get install dns-utils

![12](https://user-images.githubusercontent.com/78783992/110322192-4f82c100-8045-11eb-8ecd-463cb9ba73a8.png)
