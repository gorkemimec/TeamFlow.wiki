# 📘 Proje Wiki: TeamFlow (İnsan Odaklı Yönetim Paneli)

## 1. Giriş ve Vizyon
**TeamFlow**, geleneksel proje yönetim araçlarının (Asana, Jira vb.) aksine "Proje Merkezli" değil, **"İnsan Merkezli"** (Person-Centric) bir yaklaşımı benimser.

* **Felsefe:** Araç işin önüne geçmemeli, süreci akıcı hale getirmeli.
* **Temel Farkı:** Görevler projelere değil, kişilere atanır ve görselleştirilir. "Hangi proje ne durumda?" sorusundan önce **"Kim ne yapıyor ve kimin iş yükü ne durumda?"** sorusuna yanıt verir.
* **Hedef Kitle:** Yaratıcı ajanslar, klinikler (Örn: IME Clinic) ve dinamik operasyon yöneten ekipler.

---

## 2. Temel Modüller ve Özellikler

### 🏰 Modül 1: Kişi Kartları (Personel Profilleri)
Sistemin kalbidir. Her ekip üyesi için dijital bir kimlik ve çalışma alanıdır.

* **Görünüm:** Statik bir profil sayfasından ziyade, interaktif bir pano.
* **Veri Alanları:**
    * **Sabit:** Avatar, İsim, Unvan (Örn: "Ahmet - Full Stack Dev"), Ana Rol Tanımı.
    * **Yarı-Dinamik (Yönetici/Kişi):** Yetkinlik Etiketleri (Tags: React, SEO, Bitrix24), Çeyreklik/Aylık Hedefler (OKRs).
    * **Dinamik (Gizli):** Kişisel not defteri ve kişisel "to-do" listesi (Yöneticiden bağımsız).

### 🚀 Modül 2: Yönetici Kokpiti (Team Kanban)
Yöneticinin tüm ekibi kuş bakışı gördüğü, klasik "To-Do / Doing / Done" sütunları yerine **"Kişi Sütunları"**nın kullanıldığı ekrandır.

* **Sütun Yapısı:**
    1.  **Gelen Kutusu (Backlog):** Sahipsiz, atanmayı bekleyen işler.
    2.  **Ahmet (Dev):** Ahmet'e atanmış işler.
    3.  **Zeynep (Creative):** Zeynep'e atanmış işler.
    4.  **Tamamlananlar:** Biten işlerin arşivi.
* **İş Akışı (Drag & Drop):**
    * Yönetici "Gelen Kutusu"na görev ekler.
    * Kartı tutup "Ahmet" sütununa sürükler -> Görev Ahmet'e atanır.
    * Kartın durumu (Rengi), kişi göreve başladığında otomatik değişir.
* **Görsel İş Yükü:** Sütun uzunlukları, kimin üzerinde çok iş olduğunu görsel olarak anında belli eder.

### 👤 Modül 3: Kullanıcı Deneyimi (Çalışan Arayüzü)
Yöneticinin aksine, çalışan (Örn: Zeynep) sisteme girdiğinde odağının dağılmasını engelleyen sadeleştirilmiş bir arayüz görür.

* **"Benim Masam" Görünümü:**
    * Dashboard açıldığında diğer ekip arkadaşlarının sütunları yarı-saydam veya daraltılmış (collapsed) görünür.
    * **Kendi sütunu** ekranın merkezinde ve geniştir. Bu sayede *"Diğerleri ne yapıyor?"* gürültüsünden arınır.
* **Sıralama Mantığı:**
    1.  En Üstte: **Günün Odağı** (Pinlenmiş maddeler).
    2.  Ortada: **Acil İşler**.
    3.  Altta: **Gelecek İşler**.
* **Görev Kartı Detayı:**
    * Kartın üzerine tıklandığında detay penceresi açılır. Sürükle-bırak yapmadan tek tuşla "Başla" veya "Tamamla" diyebilir.
* **Kişisel Gizli Alan (Private Zone):**
    * Yöneticinin görmediği, şifreli/gizli not alanı. Çalışan burayı kendi ajandası gibi kullanır.

### 🎯 Modül 4: Günün Odağı (Focus of the Day)
Stand-up toplantılarını dijitalleştiren özellik.

* **Mekanizma:** Kullanıcı sabah sisteme ilk girdiğinde bir pop-up veya modal ile karşılaşır: *"Bugün odaklanacağın en önemli 3 şey nedir?"*
* **Entegrasyon:** Bu 3 madde, Yönetici Dashboard'unda kişinin sütununun en tepesinde "Pin"lenmiş (sabitlenmiş) olarak görünür.

---

## 3. Teknik Mimari (Önerilen Stack)

Bu projenin "sıkıcı olmaması" ve "akıcı" olması için arayüz teknolojisi çok kritiktir.

### Frontend (Önyüz)
* **Framework:** **React.js** (veya Next.js). Hızlı ve interaktif bir yapı için şart.
* **State Management:** **Zustand** veya **Redux Toolkit** (Sütunlar arası veri akışı için).
* **Drag & Drop:** **dnd-kit** veya **react-beautiful-dnd**. (Kartları sürükleme hissiyatı "pürüzsüz" olmalı).
* **UI Library:** **Tailwind CSS** + **Shadcn/UI**. (Modern, temiz ve özelleştirilebilir bileşenler için).

### Backend (Arka Plan)
* **Dil/Framework:** **Node.js** (Express veya NestJS).
* **Veritabanı:** **PostgreSQL**. İlişkisel veriler (Kullanıcı <-> Görev) için en sağlam yapı.
* **Real-time:** **Socket.io**. Yönetici bir kartı Ahmet'e atadığında, Ahmet'in ekranına sayfa yenilenmeden o kartın düşmesi için.

---

## 4. Veritabanı Şeması (Taslak)

Veritabanı yapısını basitçe kurgulayalım:

**`users` (Kullanıcılar)**
* `id`, `name`, `avatar_url`, `role`, `bio`

**`tasks` (Görevler)**
* `id`, `title`, `description`, `status` (pending, in-progress, done)
* `assigned_to_user_id` (Hangi sütunda durduğunu belirler - Null ise Gelen Kutusundadır)
* `priority` (Sıralama indeksi)
* `tags` (JSON array: ["Web", "Acil"])

**`daily_focus` (Günün Odağı)**
* `id`, `user_id`, `date`, `focus_items` (JSON: ["API yazılacak", "Toplantı yapılacak"])

**`personal_notes` (Kişisel Notlar)**
* `id`, `user_id`, `content`, `is_private` (True)

---

## 5. UI/UX Prensipleri ("Sıkıcı Olmayan" Tasarım)

1.  **Mikro-Etkileşimler:** Kartı sürüklerken hafifçe dönmesi, bırakıldığında "tık" sesi veya görsel bir efekt çıkması.
2.  **Renk Kodları:** Görev durumlarının (Bekliyor, Yapılıyor) kartın kenar rengiyle belirtilmesi, tüm kartın rengini değiştirmemesi (göz yormamak için).
3.  **Hızlı Ekleme:** Görev eklemek için yeni sayfa açılmamalı, direkt sütun altında bir "inline input" olmalı.

---

## 6. Geliştirme Yol Haritası (MVP)

1.  **Hafta 1:** Veritabanı kurulumu, Auth (Giriş) işlemleri ve Kişi Kartı (Profil) sayfası.
2.  **Hafta 2:** Dashboard iskeleti ve "Drag & Drop" altyapısının kurulması.
3.  **Hafta 3:** Backend bağlantısı ve Socket.io ile canlı veri akışı.
4.  **Hafta 4:** "Günün Odağı" özelliği, Kişisel Notlar modülü ve Kullanıcı odaklı arayüz iyileştirmeleri.