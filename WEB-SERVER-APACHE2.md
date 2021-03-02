1. Pertama tama buka debian kalian lalu login seperti biasa,lalu masukan perintah _**apt-get install apache2**_

![instal apache2](https://user-images.githubusercontent.com/78783992/109613056-3a002980-7b63-11eb-8dc7-1f943f126f77.png)

2. Masukan perintah _**cd /var/www**_ untuk memasuki direktori tersebut,terus masukan perintah _**ls -lah**_ untuk mengecek isi direktori tersebut

![2](https://user-images.githubusercontent.com/78783992/109613281-83e90f80-7b63-11eb-9bbb-f82e2e73f090.png)

3. Lalu masukkan perintah mkdir -p (nama file) untuk membuat folder atau direktori baru

![3](https://user-images.githubusercontent.com/78783992/109613732-2903e800-7b64-11eb-84c6-3f866cba48be.png)

4. Masukan perintah chmod -R 755 (nama file) seperti gambar dibawah

![4](https://user-images.githubusercontent.com/78783992/109613734-299c7e80-7b64-11eb-90f0-97752c8c210e.png)

5. Lalu pindah ke direktori yang sudah kita buat tadi dengan perintah cd (nama file),setelah itu masukan perintah touch nama file.txt ,untuk membuat file baru dengan format txt/zip maupun html

![5](https://user-images.githubusercontent.com/78783992/109613735-299c7e80-7b64-11eb-8e59-2f8618b08e3b.png)

6. Ketik nano (nama file yang kalian buat tadi) 

![6](https://user-images.githubusercontent.com/78783992/109613738-2a351500-7b64-11eb-8d1e-32ff4f253d22.png)

7. Kemudian masukan kalimat terserah kalian dalam file tersebut,jika sudah simpan/save file tersebut

![7](https://user-images.githubusercontent.com/78783992/109613739-2acdab80-7b64-11eb-8c34-d90292910583.png)

8. Selanjutnya pindah direktori dengan perintah cd /etc/apache2,lalu cd sites-available,jika sudah ketik ls -lah untuk melihat isi direktori tersebut

![8](https://user-images.githubusercontent.com/78783992/109613741-2acdab80-7b64-11eb-855a-d799436636f0.png)

9.Kemudian copy file 000-default.conf dengan nama yang berbeda,disini saya akan meng-copy nya dengan nama contoh.conf. Ketikkan perintah cp 000-default.conf contoh.conf untuk meng-copy nya.Jika sudah buka file yang telah dicopy dengan perintah nano contoh.conf

![9](https://user-images.githubusercontent.com/78783992/109613743-2b664200-7b64-11eb-96e6-1b8541605a0b.png)

10. pada bagian document root tambahkan nama direktori yang telah kita buat tadi,contoh seperti gambar dibawah ini,jika sudah lalu kita simpan/save

![10](https://user-images.githubusercontent.com/78783992/109613746-2bfed880-7b64-11eb-959a-8b6361c32684.png)

11. Masukan perintah a2ensite (namafile.conf) untuk mengaktifkan

![11](https://user-images.githubusercontent.com/78783992/109615601-b0eaf180-7b66-11eb-8d98-4114ebc03560.png)

12. kemudian kita pindah ke direktori /var/www dengan perintah cd /var/www,lalu masukan perintah mv (namafile) -t html,lalu cek (ls -lah)

![12](https://user-images.githubusercontent.com/78783992/109615602-b0eaf180-7b66-11eb-9222-9a86f714cea6.png)

13. Masuk ke direktori html dengan perintah cd html kemudian ketik ls -lah untuk mengecek direktori yang sudah kita pindahkan

![13](https://user-images.githubusercontent.com/78783992/109615604-b1838800-7b66-11eb-8902-d5cd747b2eb8.png)

14. masukan perintah systemctl restart apache2 untuk merestart apache2nya

![14](https://user-images.githubusercontent.com/78783992/109615598-afb9c480-7b66-11eb-80f3-405c70837783.png)