# WorkTrack DE – v1.0

## GitHub Pages kurulumu
1. GitHub'da `worktrack-de` adlı ayrı bir public repository oluştur. ZIP'i aç; içindeki dosyaları repo köküne yükle (klasörün kendisini değil). Kişisel yedeklerini asla yükleme.
2. Settings > Pages > Deploy from a branch > main / (root) > Save. GitHub'ın verdiği HTTPS adresini aç.
3. İsteğe bağlı: DNS sağlayıcında `work` isimli CNAME kaydını GitHub hesabının `<kullaniciadi>.github.io` adresine yönlendir. Mevcut ozypov.com kayıtlarına dokunma. Pages > Custom domain alanına `work.ozypov.com` gir; HTTPS doğrulandıktan sonra Enforce HTTPS seç. https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
4. iPhone Safari'de adresi aç > Paylaş > Ana Ekrana Ekle. İlk açılışı internet varken yap. Çevrimdışı çalışmayı uçak modunda test et.
5. Ayarlar'dan adını, işvereni, haftalık hedefi ve dahil mesaiyi gir. Varsayılan 40/10. PDF için Raporlar > PDF / Yazdır; iPhone yazdırma önizlemesini açıp paylaşarak Dosyalar'a kaydet. CSV Excel ile açılabilir.

## Veri
Bu sürüm yerel tarayıcı depolaması kullanır; kullanıcı girişi, Supabase, otomatik senkronizasyon ve şifreli bulut yedeği yoktur. Aynı adresin farklı cihaz veya tarayıcılarında veri ayrı olabilir. JSON yedeğini düzenli indir, güvenli sakla; geri yükleme mevcut veriyi değiştirir. Değişiklik geçmişi yereldir ve değiştirilemez delil niteliğinde değildir. Cihaz ve tarayıcı güvenliğine bağlıdır. Kronometre başlangıç zamanından hesaplanır; ekran kapalıyken arka plan süreci gerekmez. Saat değişikliği süreyi etkileyebilir. GitHub'da yalnızca kaynak kodu tut.

## Hesaplama sınırları
ArbZG genel kuralları: https://www.gesetze-im-internet.de/arbzg/ . 8 saat üzeri denkleştirme ihtiyacı, 10 saat üzeri, kayıtlı mola toplamı, olası dinlenme eksikleri, pazar/tatil telafi son tarihi ve gece aralığı raporlanır. 24 hafta/6 ay denkleştirme, yılda 15 pazar, kesintisiz mola düzeni ve yasal istisnalar otomatik kesinleştirilmez. Telafi gününün geçerliliği ve 24+11 saat dinlenme manuel doğrulanır; telafi tarihi yoksa kayıt eksik olarak uyarır, kesin hak ihlali değildir. Telafi gününü çalışmadan önce kullanmış olma ihtimali bu sürümde desteklenmez. Tatiller görev yerine göre manuel girilir. Standby çalışma sayılıp sayılmadığı kullanıcı tarafından belirlenir. Gece saatleri brüt aralıktır, molanın kesin saatine göre ayrılmaz. Günlük çalışma aralıkları 11 saatlik boşluk veya 24 saatlik başlangıç sınırı üzerinden yaklaşık gruplanır; vardiya değerlendirmesi manuel doğrulanmalıdır. Gece yarısı günlük rapor Berlin saatine bölünür. Yaz/kış saati geçişindeki belirsiz manuel saatleri kontrol et. Olağan işe gidiş gelişini iş olarak sayma; görev yolculuklarını kaydet. Evden çıkış ve otele giriş olayları kaydedilir; harcırah/otel gece sayısı otomatik hesaplanmaz. Fazla mesai haftalık pozitif farkların toplamıdır; hafta pazarın bulunduğu aya atanır, açık hafta dahil edilmez. 10 saat aylık varsayım, orijinal sözleşme ve çalışma hesabı doğrulanmalıdır. Kullanılan mesai izni manuel girilir, aylık net hareket gösterilir; kümülatif bakiye değildir. Rapor kişisel kayıt olup işveren onayı veya hukuki karar değildir.

## Test
`node test.js` hesaplama örneklerini çalıştırır. Gerçek iPhone/desktop tarayıcı testi ve GitHub yayını henüz yapılmamıştır.

## Geçmiş kayıt aktarımı (v1.1)
Ayarlar > Geçmiş JSON kayıtlarını ekle: ayrı verilen JSON dosyasını seç. Mevcut kayıtlar korunur; çakışan kayıtlar atlanır. Kayıtlar ekranında ayı seçip Düzenle veya Saatleri doğrulanacak kayıtlar > Tamamla seçeneklerini kullan. JSON kişisel veri içerir, GitHub reposuna yükleme.
