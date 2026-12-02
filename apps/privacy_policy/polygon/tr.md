# Gizlilik Politikası (Polygon Wallet)

_Son güncelleme: 2 Aralık 2026_

Bu Gizlilik Politikası, geliştirici **normidar** ("biz") tarafından Google Play ve App Store'da yayınlanan, Polygon PoS ağı için kendi kendine saklamalı (self-custody) bir cüzdan uygulaması olan **Polygon Wallet** (paket adı `com.normidar.polygon`, "Uygulama") için geçerlidir. Uygulama bağımsız bir uygulamadır; Polygon Labs tarafından geliştirilmemiştir ve Polygon Labs ile bir bağlantısı yoktur. Bu politika, Uygulamanın hangi bilgileri nasıl işlediğini açıklar.

## 1. Topladığımız Bilgiler

Adınız, adresiniz veya telefon numaranız gibi **kişisel olarak tanımlayıcı bilgileri toplamayız** ve Uygulamada kullanıcı hesabı yoktur.

Uygulama aşağıdaki bilgileri işler:

- **Özel anahtar ve kurtarma ifadesi**: cihazınızda oluşturulur veya içe aktarılır, şifrelenir ve yalnızca cihazınızda (iOS Anahtar Zinciri / Android Keystore) saklanır. Bize veya başka hiç kimseye asla gönderilmez.
- **Cüzdan adresi ve blokzincir verileri**: bakiyelerinizi ve geçmişinizi göstermek ve işlem göndermek için Uygulama, herkese açık cüzdan adresinizi ve imzaladığınız işlemleri 4. bölümde listelenen blokzincir hizmetlerine gönderir. Herkese açık bir blokzincirdeki bilgiler (adresler, bakiyeler, işlemler) doğası gereği herkese açıktır ve herkes tarafından görülebilir.
- **Uygulama kullanım verileri**: Firebase Analytics, özelliklerin nasıl kullanıldığına dair toplu istatistikleri (örneğin hangi ekranların açıldığı ve hangi işlemlerin yapıldığı), bir uygulama örneği kimliği ve temel cihaz bilgileriyle (cihaz modeli, işletim sistemi sürümü, dil ve yaklaşık ülke gibi) birlikte toplar. Cüzdan adreslerini, özel anahtarları, kurtarma ifadelerini veya işlem tutarlarını asla içermez. Bunu istediğiniz zaman Ayarlar'dan kapatabilirsiniz.
- **Çökme bilgileri**: Uygulama çökerse Firebase Crashlytics, çökmenin türünü ve yerini, cihaz modeli ve işletim sistemi sürümüyle birlikte toplar. Hata mesajı metnini veya girdiğiniz hiçbir şeyi asla içermez. Ayarlar'da analizi kapatmak bunu da kapatır.
- **Kamera**: yalnızca QR kodlarını taramak için cihazınızda kullanılır. Görüntüler kaydedilmez veya gönderilmez.
- **Biyometrik / cihaz kimlik doğrulaması**: cihazınızın işletim sistemi tarafından yürütülür. Uygulama yalnızca kimlik doğrulamanın başarılı olup olmadığını öğrenir.

## 2. Bilgileri Nasıl Kullanırız

- Cüzdan özelliklerini sunmak için (bakiyeleri ve geçmişi göstermek, token göndermek, dApp'lere bağlanmak)
- Hangi özelliklerin kullanıldığını anlayarak Uygulamayı geliştirmek için
- Hataları bulup düzeltmek ve kararlılığı artırmak için

## 3. Veri Depolama ve Paylaşım

- Özel anahtarınız, kurtarma ifadeniz ve ayarlarınız yalnızca cihazınızda saklanır. Bunları saklayan bir sunucu işletmiyoruz.
- Bilgilerinizi satmayız. 4. bölümde listelenen hizmet sağlayıcılar ve bağlanmayı seçtiğiniz dApp'ler dışında bilgileri üçüncü taraflarla paylaşmayız.

## 4. Üçüncü Taraf Hizmetler

- **Polygon RPC düğümleri**: herkese açık RPC uç noktaları (dRPC, PublicNode, Tenderly, 1RPC) veya kendi eklediğiniz özel bir RPC URL'si, bakiyeleri okumak ve işlemleri yayınlamak için cüzdan adresinizi ve gönderdiğiniz işlemleri alır.
- **Etherscan API** (Etherscan): işlem geçmişinizi sorgulamak için cüzdan adresinizi alır. Gizlilik politikası: <https://etherscan.io/privacyPolicy>
- **WalletConnect** (Reown): bir dApp'e bağlandığınızda bağlantı istekleri WalletConnect ağı üzerinden iletilir; cüzdan adresiniz dApp ile yalnızca siz bağlantıyı onayladıktan sonra paylaşılır. Onayınız olmadan hiçbir şey imzalanmaz. Gizlilik politikası: <https://reown.com/privacy-policy>
- **CoinGecko**: Uygulama, itibari para değerlerini göstermek için POL fiyatını alır. Hiçbir cüzdan bilgisi gönderilmez.
- **Firebase Analytics / Firebase Crashlytics** (Google LLC): 1. bölümde açıklandığı gibi kullanım istatistikleri ve çökme raporları. Gizlilik politikası: <https://policies.google.com/privacy>
- **Google Play / App Store**: Uygulama, mağazada daha yeni bir sürüm olup olmadığını kontrol eder.

Her hizmet, aldığı verileri kendi gizlilik politikasına göre işler. Bu hizmetlere yapılan istekler şifreli (HTTPS) bağlantılar üzerinden gönderilir; şifresiz HTTP kullanan özel bir RPC yalnızca yerel ağ adresleri için kabul edilir.

## 5. Seçimleriniz ve Verilerin Silinmesi

- Kullanım analizini ve çökme raporlarını istediğiniz zaman Ayarlar'dan kapatabilirsiniz.
- Cüzdan verilerini Uygulama içinden veya Uygulamayı kaldırarak cihazdan silebilirsiniz. Önce kurtarma ifadenizi mutlaka yedekleyin: onu sizin için kurtaramayız.
- Blokzincire zaten kaydedilmiş işlemler hiç kimse tarafından silinemez.
- Bizde hiçbir hesap veya kişisel veri tutulmadığından, bizim tarafımızda düzeltilecek veya silinecek bir şey yoktur. Sorularınız için bizimle iletişime geçebilirsiniz.

## 6. Çocukların Gizliliği

Uygulama 13 yaşın altındaki çocuklara yönelik değildir ve onlardan bilerek kişisel bilgi toplamayız.

## 7. Bu Politikadaki Değişiklikler

Bu Gizlilik Politikasını zaman zaman güncelleyebiliriz. Değişiklikler bu sayfada yayınlanacaktır.

## 8. İletişim

- **Uygulama**: Polygon Wallet (`com.normidar.polygon`)
- **Geliştirici**: normidar
- **E-posta**: normidar7@gmail.com
