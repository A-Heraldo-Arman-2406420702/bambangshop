# BambangShop Publisher App - Heraldo Arman
Tutorial and Example for Advanced Programming 2026 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases and methods to access the databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a basic functionality that makes BambangShop work: ability to create, read, and delete `Product`s.
This repository already contains a functioning `Product` model, repository, service, and controllers that you can try right away.

As this is an Observer Design Pattern tutorial repository, you need to implement another feature: `Notification`.
This feature will notify creation, promotion, and deletion of a product, to external subscribers that are interested of a certain product type.
The subscribers are another Rocket instances, so the notification will be sent using HTTP POST request to each subscriber's `receive notification` address.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Publisher" folder.
This Postman collection also contains endpoints that you need to implement later on (the `Notification` feature).

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    APP_INSTANCE_ROOT_URL="http://localhost:8000"
    ```
    Here are the details of each environment variable:
    | variable              | type   | description                                                |
    |-----------------------|--------|------------------------------------------------------------|
    | APP_INSTANCE_ROOT_URL | string | URL address where this publisher instance can be accessed. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)

## Mandatory Checklists (Publisher)
-   [ ] Clone https://gitlab.com/ichlaffterlalu/bambangshop to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [ ] Commit: `Create Subscriber model struct.`
    -   [ ] Commit: `Create Notification model struct.`
    -   [ ] Commit: `Create Subscriber database and Subscriber repository struct skeleton.`
    -   [ ] Commit: `Implement add function in Subscriber repository.`
    -   [ ] Commit: `Implement list_all function in Subscriber repository.`
    -   [ ] Commit: `Implement delete function in Subscriber repository.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-1" questions in this README.
-   **STAGE 2: Implement services and controllers**
    -   [ ] Commit: `Create Notification service struct skeleton.`
    -   [ ] Commit: `Implement subscribe function in Notification service.`
    -   [ ] Commit: `Implement subscribe function in Notification controller.`
    -   [ ] Commit: `Implement unsubscribe function in Notification service.`
    -   [ ] Commit: `Implement unsubscribe function in Notification controller.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-2" questions in this README.
-   **STAGE 3: Implement notification mechanism**
    -   [ ] Commit: `Implement update method in Subscriber model to send notification HTTP requests.`
    -   [ ] Commit: `Implement notify function in Notification service to notify each Subscriber.`
    -   [ ] Commit: `Implement publish function in Program service and Program controller.`
    -   [ ] Commit: `Edit Product service methods to call notify after create/delete.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-3" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Publisher) Reflections

#### Reflection Publisher-1
1. **Interface/Trait vs Single Model:** Dalam kasus BambangShop ini, *single Model struct* `Subscriber` sudah cukup karena semua *subscriber* (penerima notifikasi) memiliki perilaku dan struktur data yang sama persis (hanya butuh URL dan nama). Kita tidak butuh *interface* kecuali jika kita memiliki tipe *subscriber* yang berbeda-beda cara penanganannya.
2. **DashMap vs Vec:** Menggunakan `DashMap` (struktur *dictionary/map*) jauh lebih baik karena URL *subscriber* harus unik. Dengan *map*, pencarian dan penghapusan data (saat *unsubscribe*) bisa dilakukan dalam waktu konstan O(1). Jika memakai `Vec` (*list*), program harus melakukan iterasi pencarian O(N) yang lebih lambat.
3. **DashMap vs Singleton:** Kita tetap membutuhkan `DashMap` (atau `RwLock`/`Mutex`). *Singleton pattern* hanya menjamin bahwa *instance* database cuma ada satu di seluruh aplikasi, tetapi ia **tidak menjamin** keamanan saat diakses oleh banyak *thread* secara bersamaan. `DashMap` memberikan jaminan *thread-safe* tersebut.

#### Reflection Publisher-2
1. **Pemisahan Service dan Repository:** Pemisahan ini menerapkan prinsip *Separation of Concerns* dan *Single Responsibility Principle*. `Model` fokus pada bentuk data, `Repository` fokus pada urusan *database/storage* (simpan/hapus), dan `Service` fokus pada logika bisnis. Ini membuat kode lebih rapi, mudah diuji (*testable*), dan mudah dimodifikasi (*maintainable*).
2. **Jika hanya pakai Model:** Kode akan menjadi sangat kotor dan membengkak (*God Object*). Interaksi antar model (seperti Product yang harus tahu cara mengirim Notification ke Subscriber) akan membuat kode menjadi sangat bergantung satu sama lain (*tightly coupled*), sehingga sulit untuk melacak *bug* atau menambah fitur baru.
3. **Penggunaan Postman:** Postman sangat membantu karena kita bisa langsung melakukan *testing endpoint* API (seperti GET, POST, DELETE) beserta *payload* JSON-nya tanpa harus repot membuat aplikasi *frontend* terlebih dahulu. Kita juga bisa menyimpan riwayat *request* (sebagai *Collection*) untuk pengujian berulang.

#### Reflection Publisher-3
1. **Push vs Pull:** Dalam tutorial ini, kita menggunakan variasi **Push model**, di mana aplikasi utama (Publisher) secara aktif "mendorong" atau mengirimkan data notifikasi ke masing-masing *subscriber* lewat HTTP POST.
2. **Kelebihan/Kekurangan variasi lain (Pull model):**
   * *Kelebihan Pull:* Beban *server* Publisher lebih ringan karena tidak perlu repot mengirim pesan ke ribuan *subscriber*.
   * *Kekurangan Pull:* *Subscriber* harus terus-menerus mengecek (melakukan *polling*) ke Publisher untuk melihat apakah ada *update* baru. Ini sangat memboroskan CPU dan *bandwidth* jaringan, serta membuat notifikasi tidak *real-time*.
3. **Jika tidak menggunakan multi-threading:** Proses pengiriman notifikasi akan berjalan secara sinkron (berurutan). Jika ada 1000 *subscriber*, aplikasi harus menunggu pesan terkirim ke *subscriber* pertama hingga selesai, lalu lanjut ke yang kedua, dan seterusnya. Ini akan membuat *request* (seperti pembuatan produk) menjadi *loading* sangat lama atau *timeout*.