# Hüseyin Salih Saydam

**Bilgisayar Mühendisi · Robotik ve full-stack yazılım geliştirme**

[Robotik portföyüm](https://salihsydm.com/) · [LinkedIn](https://www.linkedin.com/in/huseyin-salih-saydam/) · [Tüm depolar](https://github.com/salih12s?tab=repositories)

## Hakkımda

Tarsus Üniversitesi Bilgisayar Mühendisliği mezunuyum. Depo robotları üzerine çalışıyorum. Ayrıca motosiklet bayileri ve teknik servisler için web uygulamaları geliştiriyorum.

**Robotikte** en çok ilgimi çeken konu, bir robotun sensörlerden gelen bilgiyle nasıl karar verdiği. Örneğin SSLift palete eğri yaklaştığında çatalın konumuna ve yaklaşma açısına bakarak ilerlemeye ya da geri çekilip yeniden hizalanmaya karar veriyor. Farklı yüklerin ve zemin koşullarının bu manevrayı nasıl etkilediğini simülasyonda inceliyorum.

**Yazılım tarafında** Ekim 2025’ten beri freelance çalışıyorum. Servis uygulamalarında motosiklet için iş emri açılmasından kullanılan parçaların stoktan düşülmesine kadar tüm süreci ele alıyorum. Veritabanını, API’yi ve kullanıcı arayüzünü bu iş akışına göre geliştiriyorum. Uygulamayı canlıya aldıktan sonra bakımını üstleniyor, kullanıcıların geri bildirimlerine göre iyileştiriyorum.

## SS serisi · Depo robotları

Üç proje de tasarım ve simülasyon aşamasında. Aşağıdaki ölçümler simülasyon kayıtlarından geliyor. Fiziksel prototip testleri henüz yapılmadı.

<table>
<tr>
<td width="38%"><a href="https://github.com/salih12s/SSLift"><img src="https://raw.githubusercontent.com/salih12s/SSLift/main/docs/kosu.webp" width="330" alt="SSLift paleti buluyor, kaldırıyor ve hedefe bırakıyor"></a></td>
<td>

### [SSLift](https://github.com/salih12s/SSLift) · Otonom palet taşıma

Robot paleti derinlik kamerasıyla buluyor. Çatallar paletle hizalanmadığında geri çıkıp yeniden hizalanıyor. MuJoCo’da 100 rastgele taşıma görevini tamamladı. Ortalama bırakma hatası **11 mm** oldu.

[Hizalama kodu](https://github.com/salih12s/SSLift/blob/main/robot/sim/gorev.py#L134-L157) · [Testler ve sınırlar](https://github.com/salih12s/SSLift/blob/main/robot/faz5.md) · [3B sunum](https://salihsydm.com/#sslift)

</td>
</tr>
<tr>
<td><a href="https://github.com/salih12s/SSDrive"><img src="https://raw.githubusercontent.com/salih12s/SSDrive/main/docs/onizleme.webp" width="330" alt="SSDrive depoda yük taşırken yoluna çıkan engeli dolaşıyor"></a></td>
<td>

### [SSDrive](https://github.com/salih12s/SSDrive) · Otonom mobil robot

ROS 2 ile çalışan robot, SLAM ile depoyu haritalıyor ve Nav2 ile yoluna sonradan çıkan engeli dolaşıyor. Gazebo’daki boş ve **100 kg yüklü** sürüşlerde hedefteki konum hatası en fazla 12 cm oldu.

[Tasarım ve testler](https://github.com/salih12s/SSDrive/blob/main/engineering/revg/README.md) · [Navigasyon testi](https://github.com/salih12s/SSDrive/blob/main/tools/navigation/run_headless.sh) · [3B sunum](https://salihsydm.com/#ssdrive)

</td>
</tr>
<tr>
<td><a href="https://salihsydm.com/#ssarm"><img src="https://salihsydm.com/images/scenes/ssarm.webp" width="330" alt="SSArm altı eksenli robot kolu ve kasa aktarma istasyonu"></a></td>
<td>

### [SSArm](https://salihsydm.com/#ssarm) · Altı eksenli robot kolu

Makaralı hattan aldığı kasayı SSDrive’ın üzerine yerleştiriyor. Tutucu, kasanın güçlendirilmiş kenarını dört noktadan destekliyor. Bu tasarımda hedef **15 kg** brüt kasa yükü.

[3B model ve görev videosu](https://salihsydm.com/#ssarm)

</td>
</tr>
</table>

## Endüstriyel otomasyon

| Simülasyon | İncelenen süreç | Kayıt |
| --- | --- | --- |
| [SSFactory](https://github.com/salih12s/SSFactory) | İki reçeteli içecek hattında Siemens S7-1500’den gelen üretim verilerini MQTT üzerinden alıp SQLite’a kaydetme | [Üretim kaydını oynat](https://salih12s.github.io/SSFactory/) |
| [SSRoboticCell](https://github.com/salih12s/SSRoboticCell) | ABB IRB 1200 ile CNC besleme ve kalite sinyaline göre ayrılan 30 parçayı PLC sayaçlarıyla doğrulama | [Parti kaydı](https://github.com/salih12s/SSRoboticCell/blob/main/evidence/batch.csv) |
| [SSPortal](https://github.com/salih12s/SSPortal-Industrial-Automation) | Siemens S7-1200 ve WinCC ile konveyördeki ürünleri ağırlığa göre ayırma | [Test sonuçları](https://github.com/salih12s/SSPortal-Industrial-Automation/blob/main/Documentation/TestResults.md) |

## İşletmeler için geliştirdiğim yazılımlar

Servis ekipleri bu uygulamalarla iş emirlerini, stok hareketlerini ve satışları takip ediyor. Arayüzlerde React ve TypeScript, sunucuda Node.js ve SQL kullanıyorum.

- **[Kaynar Motor](https://github.com/salih12s/KaynarMotor)** · QR kodla servis geçmişi, parça stoku ve ikinci el satışları. [Canlı site](https://kaynarmotor.com.tr)
- **[Demirkan Motorlu Araçlar](https://github.com/salih12s/DemirkanMotorluAraclar)** · Servis, satış ve cari hesap yönetimiyle bağlantılı ürün vitrini. [Canlı site](https://demirkanmotorluaraclar.com)
- **[Bayi Teknik Servis](https://github.com/salih12s/BayiTeknikServisYonetimi)** · Cihaz kabulü, atölye ve saha ekipleri arasında anlık durum güncellemeleri, PDF ve Excel raporları.

<sub>Ticari projelerin dokümantasyonunda temsili müşteri verileri kullanıyorum.</sub>

<details>
<summary><strong>Diğer yazılım projeleri ve kullandığım teknolojiler</strong></summary>

[SSCommerce](https://github.com/salih12s/SSCommerce) · [RotaApp](https://github.com/salih12s/RotaApp)

| Alan | Projelerimde kullandığım teknolojiler |
| --- | --- |
| Endüstriyel otomasyon | Siemens S7-1200, S7-1500, TIA Portal, SCL, LAD, PLCSIM, WinCC, MQTT |
| Robotik | ABB RobotStudio, RAPID, ROS 2, Nav2, SLAM Toolbox, Gazebo, Isaac Sim, MuJoCo |
| Gömülü sistemler | STM32, C/C++, UART, PID, encoder, ros2_control |
| Yazılım geliştirme | C#, ASP.NET Core, JavaScript, TypeScript, Python, React, Node.js, REST API |
| Veritabanı | PostgreSQL, MySQL, MariaDB, EF Core, Prisma |
| Geliştirme araçları | Git, GitHub, Linux, Docker, Cloudflare, Hostinger |

</details>

## Deneyim ve eğitim

- **Freelance Full-Stack Yazılım Geliştirici** — Ekim 2025 – Günümüz
- **Volta Motor** — BT Stajyeri
- **Codlean Teknoloji** — Frontend Geliştirici Stajyeri
- **Tarsus Üniversitesi** — Bilgisayar Mühendisliği

Robotik yazılım, otomasyon ve full-stack geliştirme alanlarında yeni fırsatlara açığım. [LinkedIn üzerinden iletişime geçebilirsiniz.](https://www.linkedin.com/in/huseyin-salih-saydam/)
