# PatiBul
Kayıp Hayvan Bulma ve Eşleştirme Platformu
🐾 PatiBul – Kayıp Hayvan Bulma ve Eşleştirme Platformu

ektedir📌 Proje Hakkında

PatiBul, kaybolan ve bulunan hayvanların bilgilerini kayıt altına almak ve bu kayıtlar arasında benzer özelliklere göre eşleştirme yapmak amacıyla geliştirilmiş Python tabanlı bir masaüstü uygulamasıdır.

Projenin temel amacı, kayıp hayvanların bulunmasına yardımcı olmak ve hayvanlara ait bilgilerin düzenli bir şekilde saklanmasını sağlamaktır.

🎯 Projenin Amaçları

Kayıp hayvanların bilgilerini sisteme kaydetmek

Bulunan hayvanların bilgilerini kayıt altına almak

Hayvanlara ait fotoğrafları saklamak

Kayıtlı hayvanları listelemek

Hayvanların özelliklerine göre eşleşme adayları oluşturmak

Verilerin uygulama kapatıldığında kaybolmamasını sağlamak

⚙️ Kullanılan Teknolojiler

Python 3: Uygulamanın temel programlama dili

Tkinter: Masaüstü kullanıcı arayüzü

JSON: Hayvan kayıtlarının kalıcı olarak saklanması

VS Code: Kod geliştirme ortamı

Git ve GitHub: Proje dosyalarının sürüm kontrolü ve paylaşımı

🖥️ Uygulama Nasıl Çalışır?

PatiBul uygulaması çalıştırıldığında ana ekran açılır. Kullanıcı bu ekran üzerinden kayıp hayvan bildirimi veya bulunan hayvan bildirimi oluşturabilir.

Kullanıcı hayvana ait bilgileri girer ve varsa fotoğrafını seçer. Girilen bilgiler kayıt işlemiyle sistemde saklanır.

Uygulama kayıtlı hayvanları listeleyebilir ve hayvanların özelliklerini karşılaştırarak eşleşme adaylarını belirleyebilir.

🐕 Uygulamanın Özellikleri

1. Kayıp Hayvan Bildirimi

Kullanıcı kaybolan hayvanın bilgilerini girerek sisteme kayıt oluşturabilir.

2. Bulunan Hayvan Bildirimi

Bulunan hayvanın özellikleri sisteme kaydedilebilir.

3. Fotoğraf Seçme

Hayvanın görsel bilgisi bilgisayardan seçilerek sisteme eklenebilir.

4. Hayvanları Listeleme

Sisteme kaydedilmiş hayvan bilgileri görüntülenebilir.

5. Otomatik Eşleştirme

Hayvanların tür, ırk, renk ve konum bilgileri karşılaştırılır. Belirlenen puanlama sistemi sonucunda eşleşme adayları oluşturulur.

6. Kalıcı Veri Saklama

Hayvan kayıtları JSON dosyasında saklanır. Böylece uygulama kapatılıp yeniden açıldığında kayıtlar korunur.

🧠 Eşleştirme Algoritması

Sistem hayvanların özelliklerini karşılaştırarak puanlama yapar.

Özellik

Puan

Tür

40

Irk

20

Renk

25

Konum

15

Toplam puanı 60 veya üzerinde olan kayıtlar eşleşme adayı olarak değerlendirilir.

Bu sürümde eşleştirme kural tabanlıdır. Fotoğraflar saklanır ancak yapay zekâ ile analiz edilmez.

📁 Proje Dosya Yapısı

PatiBul/
├── main.py
├── src/
│   ├── __init__.py
│   ├── interface.py
│   ├── models.py
│   └── storage.py
├── data/
├── images/
└── README.md

▶️ Uygulamayı Çalıştırma

Projeyi bilgisayarınıza indirdikten sonra proje klasörünü VS Code ile açın.

Terminal üzerinden aşağıdaki komutu çalıştırın:

python main.py

Uygulamanın açılmasıyla birlikte PatiBul masaüstü arayüzü kullanıma hazır hale gelir.

🚀 Gelecekte Geliştirilebilecek Özellikler

Yapay zekâ destekli fotoğraf eşleştirme

Harita üzerinde konum gösterme

İnternet üzerinden ortak kayıt sistemi

Kullanıcı hesapları ve bildirim sistemi

Mobil uygulama desteği

👩‍💻 Proje Ekibi

Bu proje Programlama 1 dersi kapsamında geliştirilmiştir.

Geliştiriciler: [Ekip üyelerinin isimleri]

Ders: Programlama 1

GitHub: [Repo bağlantısı]

📌 Sonuç

PatiBul, kayıp ve bulunan hayvanların bilgilerinin düzenli şekilde saklanmasını ve benzer özelliklere sahip kayıtların eşleştirilmesini sağlayan bir masaüstü uygulamasıdır. Proje, hayvanların bulunmasına yardımcı olacak dijital bir sistem oluşturmayı hedeflem.
