# Modul-9-Software-architechture-subscriber

## Reflection
> What is amqp?

AMQP (Advanced Message Queuing Protocol) merupakan protokol standar untuk pertukaran pesan secara asinkron yang memungkinkan berbagai layanan berkomunikasi melalui perantara message broker tanpa perlu terhubung secara langsung. Dengan memanfaatkan mekanisme seperti queue, routing, dan sistem publish/subscribe, protokol ini menjamin pengiriman data yang aman dan reliabel, sehingga menjadi pilihan utama dalam membangun arsitektur sistem yang skalabel, tahan terhadap kegagalan, serta mampu menangani pemrosesan data secara real-time.

> What does it mean? guest:guest@localhost:5672 , what is the first guest, and what is the second guest, and what is localhost:5672 is for?

1. guest pertama adalah username yang digunakan untuk autentikasi ke server rabbitmq.
2. guest kedua adalah password yang digunakan untuk autentikasi ke server rabbitmq.
3. localhost:5672 adalah alamat host dan port dimana server RabbitMQ berjalan, dalam kasus ini karena hostnya adalah localhost berarti server berjalan di komputer kita (lokal), sedangkan 5672 adalah port default yang digunakan protokol AMQP untuk komunikasi.

## Simulation slow response
![alt text](./images/slow.png)

Dari gambar tersebut, kita dapat lihat bahwa jumblah queue peak pada 7 messages ketika saya run publisher 3 kali. Hal ini disebebkan karena delay yang kita tambahkan di program subscriber membuat subscriber membutuhkan waktu yang lebih lama untuk memprosess messagesnya dibanding publisher bisa mengirim makannya ada messages pada queue. Sedikit notes, karena ada delay yang cukup lama dari menjalan `cargo run` dan program publisher berjalan, saya harus menambahkan delay menjadi 2 detik dan jumblah message pada queue tidak terlalu tinggi

## Running at least three subscribers"
![alt text](./images/more.png)
![alt text](./images/terminal.png)
dengan menggunakan 3 subscriber, kita dapat melihat bahwa peak jumblah queue lebih rendah (hanya 2) dan menurun lebih cepat. Hal ini disebabkan karena terdapat lebih banyak consumer yang secara bersamaan mengambil pesan dari queue. Pada gambar kedua, kita dapat melihat bahwa RabbitMQ berhasil menyebarkan beban pesan kepada ketiga konsumer secara merata.
