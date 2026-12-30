<p align="center"><strong>Türkçe</strong> &nbsp;·&nbsp; <a href="https://github.com/salih12s/salih12s/blob/main/README.en.md">English</a></p>

<h1 align="center">Hüseyin Salih Saydam</h1>

<p align="center">
  <strong>Bilgisayar Mühendisi</strong> &nbsp;·&nbsp; Robotik ve Full-Stack Yazılım Geliştirme
</p>

<p align="center">
  <a href="https://salihsydm.com/"><strong>Robotik portföyüm</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/huseyin-salih-saydam/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/salih12s?tab=repositories"><strong>Tüm depolar</strong></a>
</p>

<p align="center">
  <a href="https://github.com/salih12s/SSLift"><img width="32%" src="https://salihsydm.com/images/scenes/sslift.webp" alt="SSLift · Otonom palet taşıma robotu"></a>
  <a href="https://github.com/salih12s/SSDrive"><img width="32%" src="https://salihsydm.com/images/scenes/ssdrive.webp" alt="SSDrive · Otonom mobil robot"></a>
  <a href="https://salihsydm.com/#ssarm"><img width="32%" src="https://salihsydm.com/images/scenes/ssarm.webp" alt="SSArm · Altı eksenli robot kolu"></a>
</p>

<h2 align="center">Hakkımda</h2>

Bilgisayar mühendisiyim. Robotik sistemler tasarlıyor, işletmeler için yazılım sistemleri ve web uygulamaları geliştiriyorum.

**Robotiğe** ilgimin temelinde, yazdığım kodun fiziksel dünyada harekete dönüşmesi var. Mobil robotlardan robot kollarına ve insansız hava araçlarına kadar farklı tasarımlar üzerinde çalışıyor, mekanik tasarımla kontrol yazılımını simülasyonda birlikte test ediyorum. **Yapay zekâdaki gelişmeler** bu ilgimi daha da artırdı. Özellikle robotların çevrelerini algılamak ve değişen koşullara uyum sağlamak için yapay zekâdan nasıl yararlanabileceğini araştırıyorum.

**Yazılım geliştirme** alanında Ekim 2025’ten beri freelance çalışıyorum. İşletmelerin ihtiyaçlarına göre sistem mimarisini tasarlıyor, veritabanından kullanıcı arayüzüne kadar tüm uygulamayı geliştiriyorum. Yayına alma ve bakım süreçlerini de üstleniyorum.

<h2 align="center">SS Serisi &nbsp;·&nbsp; Depo Robotları</h2>

<p align="center">Üç proje de tasarım ve simülasyon aşamasında. Fiziksel prototip testleri henüz yapılmadı.</p>

<table>
<tr>
<td width="38%" align="center" valign="middle"><a href="https://github.com/salih12s/SSLift"><img src="https://raw.githubusercontent.com/salih12s/SSLift/main/docs/kosu.webp" width="330" alt="SSLift paleti buluyor, kaldırıyor ve hedefe bırakıyor"></a></td>
<td>

### [SSLift](https://github.com/salih12s/SSLift) · Otonom palet taşıma

Robot paleti derinlik kamerasıyla buluyor. Çatallar paletle hizalanmadığında geri çıkıp yeniden hizalanıyor. MuJoCo’da 100 rastgele taşıma görevini tamamladı. Ortalama bırakma hatası **11 mm** oldu.

[Hizalama kodu](https://github.com/salih12s/SSLift/blob/main/robot/sim/gorev.py#L134-L157) · [Testler ve sınırlar](https://github.com/salih12s/SSLift/blob/main/robot/faz5.md) · [3B sunum](https://salihsydm.com/#sslift)

</td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://github.com/salih12s/SSDrive"><img src="https://raw.githubusercontent.com/salih12s/SSDrive/main/docs/onizleme.webp" width="330" alt="SSDrive depoda yük taşırken yoluna çıkan engeli dolaşıyor"></a></td>
<td>

### [SSDrive](https://github.com/salih12s/SSDrive) · Otonom mobil robot

ROS 2 ile çalışan robot, SLAM ile depoyu haritalıyor ve Nav2 ile yoluna sonradan çıkan engeli dolaşıyor. Gazebo’daki boş ve **100 kg yüklü** sürüşlerde hedefteki konum hatası en fazla 12 cm oldu.

[Tasarım ve testler](https://github.com/salih12s/SSDrive/blob/main/engineering/revg/README.md) · [Navigasyon testi](https://github.com/salih12s/SSDrive/blob/main/tools/navigation/run_headless.sh) · [3B sunum](https://salihsydm.com/#ssdrive)

</td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://salihsydm.com/#ssarm"><img src="https://salihsydm.com/images/chapters/ssarm-1.webp" width="330" alt="SSArm kasa tutucusunun kavrama aşaması"></a></td>
<td>

### [SSArm](https://salihsydm.com/#ssarm) · Altı eksenli robot kolu

Makaralı hattan aldığı kasayı SSDrive’ın üzerine yerleştiriyor. Tutucu, kasanın güçlendirilmiş kenarını dört noktadan destekliyor. Bu tasarımda hedef **15 kg** brüt kasa yükü.

[3B model ve görev videosu](https://salihsydm.com/#ssarm)

</td>
</tr>
</table>

<h2 align="center">Endüstriyel Otomasyon</h2>

<table>
<tr>
<td width="38%" align="center" valign="middle"><a href="https://salih12s.github.io/SSFactory/"><img src="https://raw.githubusercontent.com/salih12s/SSFactory/main/assets/plan.svg" width="330" alt="SSFactory · İçecek üretim hattı"></a></td>
<td>

### [SSFactory](https://github.com/salih12s/SSFactory) · İçecek üretim hattı

İki reçeteli hat simülasyonunda Siemens S7-1500’den gelen veriler MQTT üzerinden SQLite’a aktarılıyor. İki iş emrinin **124 ölçümünü** tarayıcıda adım adım izleyebilirsin.

[Üretim kaydını oynat](https://salih12s.github.io/SSFactory/) · [Kabul testi](https://github.com/salih12s/SSFactory/blob/main/KABUL.md)

</td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://github.com/salih12s/SSRoboticCell"><img src="https://raw.githubusercontent.com/salih12s/SSRoboticCell/main/media/station.jpg" width="330" alt="SSRoboticCell · Robotlu CNC besleme"></a></td>
<td>

### [SSRoboticCell](https://github.com/salih12s/SSRoboticCell) · Robotlu CNC besleme

ABB IRB 1200, CNC’ye parça yüklüyor ve işlenen parçaları kalite sinyaline göre ayırıyor. Simülasyonda PLC sayaçları **30 parçalık** parti kaydıyla karşılaştırılıyor.

[Parti kaydı](https://github.com/salih12s/SSRoboticCell/blob/main/evidence/batch.csv) · [Robot kodu](https://github.com/salih12s/SSRoboticCell/blob/main/rapid/PickPlaceControl.modx)

</td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://github.com/salih12s/SSPortal-Industrial-Automation"><img src="https://raw.githubusercontent.com/salih12s/SSPortal-Industrial-Automation/main/Screenshots/01_Main_Runtime.png" width="330" alt="SSPortal · Ağırlığa göre ayırma"></a></td>
<td>

### [SSPortal](https://github.com/salih12s/SSPortal-Industrial-Automation) · Ağırlığa göre ayırma

Siemens S7-1200, simülasyonda ağırlığı sınırların dışında kalan ürünleri konveyörden ayırıyor. Operatör **WinCC** ekranından kabul aralığını ayarlayıp sayaçları ve alarmları izliyor.

[Test sonuçları](https://github.com/salih12s/SSPortal-Industrial-Automation/blob/main/Documentation/TestResults.md) · [Sistem mimarisi](https://github.com/salih12s/SSPortal-Industrial-Automation/blob/main/Documentation/SystemArchitecture.md)

</td>
</tr>
</table>

<h2 align="center">İşletmeler için Geliştirdiğim Yazılımlar</h2>

<p align="center">Servis, stok ve satış yönetimi için geliştirdiğim uygulamalar<br><sub>React &nbsp;·&nbsp; TypeScript &nbsp;·&nbsp; Node.js &nbsp;·&nbsp; SQL</sub></p>

<table>
<tr>
<td width="38%" align="center" valign="middle"><a href="https://github.com/salih12s/KaynarMotor"><img src="https://raw.githubusercontent.com/salih12s/KaynarMotor/main/docs/demo/02-servis.gif" width="330" alt="Kaynar Motor’da iş emri açılması ve QR kodla servis geçmişinin görüntülenmesi"></a></td>
<td>

### [Kaynar Motor](https://github.com/salih12s/KaynarMotor) · Bayi ve servis yönetimi

Servis ekibi iş emirlerini, yedek parça stoklarını ve ikinci el motosiklet satışlarını tek panelden yönetiyor. Müşteriler, plakaya özel **QR kodu** okutarak motosikletlerinin servis geçmişine ulaşabiliyor.

[Kaynak kod](https://github.com/salih12s/KaynarMotor) · [Servis demosu](https://github.com/salih12s/KaynarMotor/blob/main/docs/demo/02-servis.gif) · [Canlı site](https://kaynarmotor.com.tr)

</td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://github.com/salih12s/DemirkanMotorluAraclar"><img src="https://raw.githubusercontent.com/salih12s/DemirkanMotorluAraclar/main/docs/demo/01-stok-vitrin-senkronu.gif" width="330" alt="Demirkan Motorlu Araçlar’da aksesuar satışının stok ve dijital vitrine yansıması"></a></td>
<td>

### [Demirkan Motorlu Araçlar](https://github.com/salih12s/DemirkanMotorluAraclar) · Satış ve dijital vitrin

Bayi bir aksesuar satışı kaydettiğinde **stok ve dijital vitrin** birlikte güncelleniyor. Servis ekibi aynı panelde iş emirlerini, müşteri hesaplarını ve tahsilatları takip ediyor.

[Kaynak kod](https://github.com/salih12s/DemirkanMotorluAraclar) · [Stok demosu](https://github.com/salih12s/DemirkanMotorluAraclar/blob/main/docs/demo/01-stok-vitrin-senkronu.gif) · [Canlı site](https://demirkanmotorluaraclar.com)

</td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://github.com/salih12s/BayiTeknikServisYonetimi"><img src="https://raw.githubusercontent.com/salih12s/BayiTeknikServisYonetimi/main/docs/screenshots/workshop-tracking.png" width="330" alt="Bayi Teknik Servis uygulamasının atölye takip ekranı"></a></td>
<td>

### [Bayi Teknik Servis](https://github.com/salih12s/BayiTeknikServisYonetimi) · Atölye ve saha takibi

Servis ve atölye ekipleri, cihazın kabulünden teslimine kadar durum değişikliklerini **anlık olarak** görüyor. Saha ekipleri kayıtlara fotoğraf ekleyebiliyor. Yöneticiler PDF ve Excel raporları alabiliyor.

[Kaynak kod](https://github.com/salih12s/BayiTeknikServisYonetimi) · [Ekran görüntüleri](https://github.com/salih12s/BayiTeknikServisYonetimi/tree/main/docs/screenshots) · [Sistem mimarisi](https://github.com/salih12s/BayiTeknikServisYonetimi#sistem-mimarisi)

</td>
</tr>
</table>

<p align="center"><sub>Demolarda ve ekran görüntülerinde temsili müşteri verileri kullanılmıştır.</sub></p>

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

<h2 align="center">Deneyim ve Eğitim</h2>

- **Freelance Full-Stack Yazılım Geliştirici** — Ekim 2025 – Günümüz
- **Volta Motor** — BT Stajyeri
- **Codlean Teknoloji** — Frontend Geliştirici Stajyeri
- **Tarsus Üniversitesi** — Bilgisayar Mühendisliği

<p align="center">
  Robotik yazılım, otomasyon ve full-stack geliştirme alanlarında yeni fırsatlara açığım.<br>
  <a href="https://www.linkedin.com/in/huseyin-salih-saydam/"><strong>LinkedIn üzerinden iletişime geçebilirsiniz.</strong></a>
</p>
