****CodeIgniter4****
CodeIgniter (CI) adalah framework untuk membangun aplikasi web menggunakan PHP. Tujuan
framework CI yaitu agar pengembangan proyek aplikasi lebih cepat daripada menulis kode dari
awal, dengan cara menyediakan serangkaian pustaka (library) biasa dibutuhkan, serta antarmuka
yang sederhana dan struktur logis untuk mengakses pustaka. CI memungkinkan pengembang
fokus pada proyek dengan meminimalkan penulisan kode yang diperlukan.

**Kebutuhan**
Web server dengan PHP versi 7.2 ke atas dan MYSQL 5.1 ke atas jika menggunakan basisdata.
Instalasi **fremwork-4.0.3** dan **stisla-master**, kemuadian file ini di extract dan foldernya diletakkan di xampp/htdoc
![1](https://user-images.githubusercontent.com/62321231/86514349-b66d1d80-bdc6-11ea-8623-d23e86319203.png)

Ganti nama folder **framework-4.0.3** sesuai yang anda inginkan misalnya, **form-ci**
![2](https://user-images.githubusercontent.com/62321231/86514351-b836e100-bdc6-11ea-9bc0-a2754d8f4b98.png)

Kemudian masukkan **isi** stisla-master ke **public**
![3](https://user-images.githubusercontent.com/62321231/86514352-b8cf7780-bdc6-11ea-9a36-be07752d7cbf.png)

Buat folder baru di dalam folder **public** dengan nama **template**, letakkan isi stisla tadi di folder template ini
![4](https://user-images.githubusercontent.com/62321231/86514353-ba00a480-bdc6-11ea-85dd-7e7c80e085b4.png)

Membuat aplikasi
![5](https://user-images.githubusercontent.com/62321231/86514354-ba993b00-bdc6-11ea-81a6-5439055f6a66.png)

Buat file **hello.php**
![6](https://user-images.githubusercontent.com/62321231/86514355-bb31d180-bdc6-11ea-8a2a-cd36a28d45ec.png)

Buat file **Hello_view**
![7](https://user-images.githubusercontent.com/62321231/86514356-bbca6800-bdc6-11ea-8b89-e5149a04d0c7.png)

![8](https://user-images.githubusercontent.com/62321231/86514357-bcfb9500-bdc6-11ea-854c-253505777a0b.png)

Untuk menjalankan di browser tuliskan : http://localhos/form-ci/
Jangan lupa jalankan xampp agar dapat terhubung dengan localhost
![9](https://user-images.githubusercontent.com/62321231/86514358-be2cc200-bdc6-11ea-9084-cf042883577b.png)

Buat database (id, firstname, astname, email, password, date_created, date_update)
![10](https://user-images.githubusercontent.com/62321231/86514360-bec55880-bdc6-11ea-8679-0f322d3fa87c.png)

![11](https://user-images.githubusercontent.com/62321231/86514361-bf5def00-bdc6-11ea-96f9-8476cb19b318.png)

![12](https://user-images.githubusercontent.com/62321231/86514362-bf5def00-bdc6-11ea-8507-a5b8b9b56da4.png)

![13](https://user-images.githubusercontent.com/62321231/86514363-bff68580-bdc6-11ea-83ac-4188032cbecb.png)

Masukkan root di **username** dan masukkan form-ci di **datebase**
![14](https://user-images.githubusercontent.com/62321231/86514364-c08f1c00-bdc6-11ea-992c-540d05970063.png)

Rename **env**
![15](https://user-images.githubusercontent.com/62321231/86514365-c127b280-bdc6-11ea-9a90-b85fef8a775a.png)

Tambahkan titik didepannya
![16](https://user-images.githubusercontent.com/62321231/86514367-c1c04900-bdc6-11ea-9fff-4d4823a54b32.png)

Jadi seperti ini
![17](https://user-images.githubusercontent.com/62321231/86514368-c1c04900-bdc6-11ea-8f71-d37e15a98773.png)

Buat folder baru di **Views**
![18](https://user-images.githubusercontent.com/62321231/86514369-c258df80-bdc6-11ea-8f75-b8633d825cb7.png)

Beri nama **templates**
![19](https://user-images.githubusercontent.com/62321231/86514370-c2f17600-bdc6-11ea-831a-063f462711f0.png)

Buat 4 file baru di **templates**
![20](https://user-images.githubusercontent.com/62321231/86514371-c38a0c80-bdc6-11ea-8b24-86ef1feb9798.png)

Beri nama **header.php**
![21](https://user-images.githubusercontent.com/62321231/86514372-c422a300-bdc6-11ea-92a4-7e3496f9e4ee.png)

Beri nama **footer.php**
![22](https://user-images.githubusercontent.com/62321231/86514373-c422a300-bdc6-11ea-943d-11078c55be11.png)

Beri nama **wrapper.php**
![23](https://user-images.githubusercontent.com/62321231/86514374-c4bb3980-bdc6-11ea-9fc9-d2bf0841e9d1.png)

Dan beri nama **content.php**
![24](https://user-images.githubusercontent.com/62321231/86514375-c553d000-bdc6-11ea-819c-7ddcf337ef5a.png)

Buat 2 file baru di folder **views**
![25](https://user-images.githubusercontent.com/62321231/86514376-c5ec6680-bdc6-11ea-96e1-6acd8bd3a61d.png)

Buat **login.php**
![26](https://user-images.githubusercontent.com/62321231/86514378-c684fd00-bdc6-11ea-8209-1470a59d20af.png)

Dan **register.php**
![27](https://user-images.githubusercontent.com/62321231/86514380-c71d9380-bdc6-11ea-9fc1-deb51dfc5fd6.png)

Copy semua codingan di **auth-login.html**
![28](https://user-images.githubusercontent.com/62321231/86514381-c71d9380-bdc6-11ea-8729-7e389296f99c.png)

Kemudian paste di **login.php**
![29](https://user-images.githubusercontent.com/62321231/86514382-c7b62a00-bdc6-11ea-9e6b-36daf8e077bd.png)

Ctrl+x
![30](https://user-images.githubusercontent.com/62321231/86514383-c84ec080-bdc6-11ea-8402-37407ebbb92a.png)

Paste di **header.php**
![31](https://user-images.githubusercontent.com/62321231/86514384-c8e75700-bdc6-11ea-89d5-296877cac49a.png)

Ctrl+x
![32](https://user-images.githubusercontent.com/62321231/86514386-c97fed80-bdc6-11ea-9d03-40f2a5b0bcef.png)

Paste di **footer.php**
![33](https://user-images.githubusercontent.com/62321231/86514387-ca188400-bdc6-11ea-9e77-5daf9c8be919.png)

Buat file baru di **Controllers**, beri nama **User.php**
![34](https://user-images.githubusercontent.com/62321231/86514388-cab11a80-bdc6-11ea-8eba-e8a63483fd9c.png)

![35](https://user-images.githubusercontent.com/62321231/86514389-cab11a80-bdc6-11ea-9c8c-464bbdbf70c7.png)

Masukkan (templates/header, templates/content, templates/footer)
![36](https://user-images.githubusercontent.com/62321231/86514390-cb49b100-bdc6-11ea-8eb9-b8ad801d4792.png)

![37](https://user-images.githubusercontent.com/62321231/86514391-cbe24780-bdc6-11ea-83dd-7dd2a11dcd39.png)

![38](https://user-images.githubusercontent.com/62321231/86514394-cc7ade00-bdc6-11ea-9302-80f61cd8543a.png)

Login-Stisla
![39](https://user-images.githubusercontent.com/62321231/86514395-cd137480-bdc6-11ea-8777-b8995adeb6c6.png)

![40](https://user-images.githubusercontent.com/62321231/86514396-cdac0b00-bdc6-11ea-9017-c9575b5156b6.png)

Login-Stisla nya berubah jadi Form Login
![41](https://user-images.githubusercontent.com/62321231/86514397-ce44a180-bdc6-11ea-9a8e-7d46882c2493.png)

![42](https://user-images.githubusercontent.com/62321231/86514398-cedd3800-bdc6-11ea-948e-000d3c715171.png)

![43](https://user-images.githubusercontent.com/62321231/86514399-cf75ce80-bdc6-11ea-9e4b-760e668385ba.png)

![44](https://user-images.githubusercontent.com/62321231/86514400-cf75ce80-bdc6-11ea-8367-3f91dfa2c2d2.png)

![45](https://user-images.githubusercontent.com/62321231/86514401-d00e6500-bdc6-11ea-9fb8-7f497269864f.png)

![46](https://user-images.githubusercontent.com/62321231/86514402-d0a6fb80-bdc6-11ea-9332-b536e901fb54.png)

![47](https://user-images.githubusercontent.com/62321231/86514403-d13f9200-bdc6-11ea-9326-18379cb50714.png)

![48](https://user-images.githubusercontent.com/62321231/86514404-d1d82880-bdc6-11ea-97b0-1ae39e9ee84f.png)

![49](https://user-images.githubusercontent.com/62321231/86514405-d270bf00-bdc6-11ea-9109-7b7c22a96fea.png)

![50](https://user-images.githubusercontent.com/62321231/86514407-d270bf00-bdc6-11ea-84ad-b36d73dc1a86.png)

![51](https://user-images.githubusercontent.com/62321231/86514409-d3095580-bdc6-11ea-8894-a1923fd9161c.png)

![52](https://user-images.githubusercontent.com/62321231/86514410-d3a1ec00-bdc6-11ea-967e-debe0bb0cf4a.png)

![53](https://user-images.githubusercontent.com/62321231/86514411-d43a8280-bdc6-11ea-97b7-2835d592a80b.png)

![54](https://user-images.githubusercontent.com/62321231/86514412-d4d31900-bdc6-11ea-8f89-bb6103da604f.png)

![55](https://user-images.githubusercontent.com/62321231/86514413-d56baf80-bdc6-11ea-8dad-2f6fc6fb55f8.png)

![56](https://user-images.githubusercontent.com/62321231/86514414-d56baf80-bdc6-11ea-8d67-f7c45ad361fb.png)

Buat file baru di **Models**, beri nama **M_User.php**
![57](https://user-images.githubusercontent.com/62321231/86514416-d6044600-bdc6-11ea-9f4c-ba78b0c126fd.png)

![58](https://user-images.githubusercontent.com/62321231/86514417-d69cdc80-bdc6-11ea-8064-1c020b2b3f0b.png)

![59](https://user-images.githubusercontent.com/62321231/86514419-d7357300-bdc6-11ea-95f0-2073dde98c87.png)

![60](https://user-images.githubusercontent.com/62321231/86514420-d7ce0980-bdc6-11ea-8d51-727bdde486dc.png)

![61](https://user-images.githubusercontent.com/62321231/86514421-d866a000-bdc6-11ea-8e4f-420104ca06f0.png)

![62](https://user-images.githubusercontent.com/62321231/86514422-d866a000-bdc6-11ea-8415-4842ce2f7f53.png)

![63](https://user-images.githubusercontent.com/62321231/86514423-d8ff3680-bdc6-11ea-99db-4227c795bf0a.png)

![64](https://user-images.githubusercontent.com/62321231/86514424-d997cd00-bdc6-11ea-8645-f822f36743b5.png)

![65](https://user-images.githubusercontent.com/62321231/86514427-da306380-bdc6-11ea-82c8-7abee1951d98.png)

![66](https://user-images.githubusercontent.com/62321231/86790929-cfbbd700-c01d-11ea-9518-2318b8ff56e0.png)

Saat login
![67](https://user-images.githubusercontent.com/62321231/86790938-d1859a80-c01d-11ea-92b6-c58843b5fb42.png)