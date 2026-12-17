# 🛰️ ISS Canlı Telemetri ve 3B Yörünge Takip İstasyonu

Uluslararası Uzay İstasyonu'nun (ISS – NORAD 25544) konumunu, hızını ve yörünge hareketlerini gerçek zamanlı olarak izlemek ve analiz etmek için geliştirilmiş etkileşimli web uygulaması.

### 🚀 [Canlı Uygulamayı Aç (GitHub Pages)](https://mustafatemel33.github.io/iss-takip-musu/)

---

## ✨ Öne Çıkan Özellikler

* **Canlı Telemetri Paneli:** `wheretheiss.at` API üzerinden anlık enlem, boylam, irtifa, yörünge hızı (~27.600 km/sa), aydınlanma durumu (Gündüz/Gölge) ve Konya referans noktasına (37.87°K, 32.48°D) olan uzaklık takibi.
* **Etkileşimli 3B Dünya ve ISS Modeli:** Three.js tabanlı 3B küre üzerinde güneş panelli ISS modeli, Ekvator halkası, canlı uzayan yörünge izi, mobil uyumlu yakınlaştırma (pinch-to-zoom) ve otomatik dönüş kontrolleri.
* **Yörünge Periyodu ve Yer İzi Analizi:** İstasyonun yaklaşık 92,6 dakikalık yörünge periyodunu ve sinüzoidal enlem değişimini gösteren canlı Zaman–Enlem grafiği.
* **Canlı API ve Hızlandırılmış Simülasyon Modu:** Gerçek zamanlı takip ile tam bir yörünge turunu saniyeler içinde gözlemlemeye yarayan simülasyon modu arasında tek tıkla geçiş.
* **CSV Veri Dışa Aktarma:** Toplanan telemetri kayıtlarını tek tıkla `.csv` formatında indirip analiz edebilme.

## 🛠️ Kullanılan Teknolojiler

* **Arayüz ve Mantık:** HTML5, CSS3, JavaScript (ES6+)
* **3B Görselleştirme:** Three.js
* **Veri Kaynağı:** [Where The ISS At? REST API](https://wheretheiss.at/w/developer)

## 📐 Kullanılan Koordinat Dönüşümü

API'den alınan küresel koordinatlar (enlem $\phi$, boylam $\lambda$ ve $r = R_{\text{Dünya}} + \text{irtifa}$), 3B uzayda görselleştirilmek üzere Kartezyen koordinatlara dönüştürülür:

$$x = r \cos(\phi)\cos(\lambda), \quad y = r \cos(\phi)\sin(\lambda), \quad z = r \sin(\phi)$$
