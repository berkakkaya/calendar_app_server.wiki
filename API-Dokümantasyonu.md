# Giriş
API dokümantasyonuna hoş geldiniz. Burada, beli başlı erişim noktalarının (endpoint) detaylarına
ulaşabilirsiniz. Öncelikle şunları belirtmek istiyoruz:

- `Authorization` header'ı gereken yerlerde, erişim noktası açıklamalarında belirtilmese bile şu hata kodlarını alabilirsiniz:
  - `400` - `Authorization` header'ı belirtilmemişse veya boşsa
  - `401` - Geçersiz erişim veya yenileme anahtarı
- Gerekli verileri JSON tipinde gönderiniz.

# Oturum Yönetimi
Bu başlıktaki erişim noktaları, kullanıcının kayıt olup oturum açabilmesini sağlar. Ayrıca erişim anahtarının
yönetilmesini sağlayan erişim noktası da içerir.

## POST /login

**Açıklama**

Kullanıcının, sunucuda var olan hesabına giriş yapmasını sağlar.
Bu erişim noktası, bir erişim anahtarı ve bir yenileme anahtarı döndürür.

**Gerekli Parametreler**
- `email` (string): E-posta
- `password` (string): Şifre

**Döndürülen Veri**
- `access_token` (string): Erişim Anahtarı
- `refresh_token` (string): Yenileme anahtarı

**Dönüş Kodları**
- `200` - Kullanıcı oturum açtı.
- `400` - Geçersiz istek.
- `403` - Yanlış e-posta veya şifre.

**Örnek Dönüş**

```json
{
  "access_token": "abcdewdfwfw...",
  "refresh_token": "sfdhjhfdshjfds..."
}
```

## POST /register

**Açıklama**

Kullanıcının sunucuya kayıt olmasını sağlar.
Bu erişim noktası, bir erişim anahtarı ve bir yenileme anahtarı döndürür.

**Gerekli Parametreler**
- `name` (string): Kullanıcının adı
- `surname` (string): Kullanıcının soyadı
- `email` (string): Kullanıcının e-postası
- `username` (string): Benzersiz bir kullanıcı adı
- `password` (string): Kullanıcının şifresi
- `tc_identity_number` (int): Kullanıcının T.C. kimlik numarası
- `phone` (string): Kullanıcının telefon numarası
- `address` (string): Kullanıcının adresi

**Döndürülen Veri**
- `access_token` (string): Erişim Anahtarı
- `refresh_token` (string): Yenileme anahtarı

**Dönüş Kodları**
- `200` - Kullanıcı başarıyla kayıt oldu.
- `400` - Gerekli parametreler eksik.
- `409` - Benzer e-postaya ve/veya şifreye sahip bir kullanıcı mevcut.

**Örnek Dönüş**
```json
{
  "access_token": "dsfhfhdsjdfs....",
  "refresh_token": "dskjfdsjfdskjkfdj..."
}
```

## POST /token

**Açıklama**
Bu erişim noktası kullanıcıya yeni bir erişim anahtarı oluşturur.

**Gerekli Header'lar**
- `Authorization`: Kullanıcının yenileme anahtarı (`Bearer` ön eki ile)

**Döndürülen Veri**
- `access_token` (string): Erişim Anahtarı

**Dönüş Kodları**
- `200` - Yeni bir erişim anahtarı başarıyla oluşturuldu.
- `400` - `Authorization` header'ı yanlış belirtilmiş.
- `401` - Geçersiz yenileme anahtarı

**Örnek Dönüş**
```json
{
  "access_token": "h38fhshdkjf843j..."
}
```

# Kullanıcı Verisi
Bu alt başlıktaki erişim noktaları kullanıcı verilerini almakta kullanılabilir.

## GET /users

**Açıklama**
Platformdaki bütün kullanıcıların bir listesini döndürür. Bu erişim noktasından veriler
`GET /user` erişim noktasına kıyasla daha özet bir biçimde veri göndermektedir.

**Gerekli Header'lar**

- `Authorization`: Erişim anahtarı (`Bearer` ön eki ile birlikte)

**Döndürülen Veri**
*Veriler bir liste içinde döner.*

- `_id` (string): Kullanıcı ID'si
- `name`: Kullanıcının adı
- `surname`: Kullanıcının soyadı
- `username`: Kullanıcının kullanıcı adı

**Dönüş Kodları**

- `200`: Kullanıcı listesi başarıyla döndürüldü.

**Örnek Dönüş**
```json
[
  {
    "_id": "sjkfsjsdfds...",
    "name": "Berk",
    "surname": "Akkaya",
    "username": "berkakkaya"
  }
]
```

## GET /user

**Açıklama**

Kullanıcının profilini döndürmeye yarar. Varsayılan olarak isteği gerçekleştiren kullanıcının
bilgilerini döndürür, ama kullanıcı ID'si belirterek başkasının kullanıcı profilini de döndürebilmek
mümkündür.

**Gerekli Header'lar**

- `Authorization`: Erişim anahtarı (`Bearer` ön eki ile birlikte)

**İsteğe Bağlı Parametreler**

- `user_id` (string): Kullanıcı ID'si

**Döndürülen Veri**

- `_id` (string): Kullanıcı ID'si
- `name` (string): Kullanıcının adı
- `surname` (string): Kullanıcının soyadı
- `email` (string): Kullanıcının e-postası
- `username` (string): Benzersiz bir kullanıcı adı
- `tc_identity_number` (int): Kullanıcının T.C. kimlik numarası
- `phone` (string): Kullanıcının telefon numarası
- `address` (string): Kullanıcının adresi

**Dönüş Kodları**

- `200` - Kullanıcının verisi başarıyla döndürüldü.
- `400` - İstek JSON türünden değil.
- `404` - Talep edilen kullanıcı bulunamadı.

**Örnek Dönüş**
```json
{
  "_id": "fshjhw4r2udn...",
  "name": "Ahmet",
  "surname": "Şeker",
  "email": "ahmetseker@gmail.com",
  "username": "ahmetseker",
  "tc_identity_number": 123456,
  "phone": "+9005078925255",
  "address": "... İstanbul / Türkiye"
}
```

# Etkinlik Yönetimi

Bu alt başlıktaki erişim noktaları üzerinden kullanıcının katılım sağladığı etkinliklere,
tekil bir etkinliğin detaylarına erişim sağlanabilmektedir. Ayrıca bu erişim noktaları üzerinden
yeni bir etkinlik oluşturulabilmekte ve düzenleme yetkisi bulunulan etkinlikler düzenlenip
silinebilmektedir.

## GET /events

**Açıklama**

Bu erişim noktası, şu kriterleri karşılayan etkinliklerin bir listesini döndürmektedir:
- kullanıcının katılım sağladığı etkinlikler
- henüz bitmemiş etkinlikler (gelecekteki veya şu an devam eden etkinlikler)

**Gerekli Header'lar**

- `Authorization`: Erişim anahtarı (`Bearer` ön eki ile birlikte)

**Döndürülen Veri**

- `_id` (string): Etkinlik ID'si
- `name` (string): Etkinlik adı
- `type` (string): Etkinlik türü
- `starts_at` (int): Etkinliğin başlangıç zamanı (timestamp)
- `ends_at` (int): Etkinliğin bitiş zamanı (as timestamp)
- `remind_at` (list<int>): Etkinlik bildirimleri ("etkinlikten ... dakika önce" cinsinden)

**Dönüş Kodları**

- `200` - Etkinlik listesi başarıyla döndürüldü.

**Örnek Dönüş**

```json
[
  {
    "_id": "jhdsfhfdshj...",
    "name": "Weekly Meeting",
    "type": "meeting",
    "starts_at": 446466865,
    "ends_at": 4466466645,
    "remind_at": [15],
  }
]
```

## GET /event

**Açıklama**

Bu erişim noktası, parametre ile belirtilmiş etkinlik ID'sine sahip etkinliğin detaylarını döndürür.

**Gerekli Header'lar**

- `Authorization`: Erişim anahtarı (`Bearer` ön eki ile birlikte)

**Gerekli Parametreler**

- `_id` (string): Etkinlik ID'si

**Dönüş Verisi**

- `_id` (string): Etkinlik ID'si
- `name` (string): Etkinlik adı
- `type` (string): Etkinlik türü
- `created_by` (string): Etkinliği oluşturan kullanıcının ID'si
- `participants` (list<string>): Etkinliğe katılım sağlayan kullanıcıların ID'lerini içeren bir liste
- `starts_at` (int): Etkinliğin başlangıç zamanı (timestamp)
- `ends_at` (int): Etkinliğin bitiş zamanı (as timestamp)
- `remind_at` (list<int>): Etkinlik bildirimleri ("etkinlikten ... dakika önce" cinsinden)

**Dönüş Kodları**

- `200` - Etkinlik detayları başarıyla döndürüldü.
- `400` - Geçersiz JSON verisi.
- `404` - Talep edilen etkinlik bulunamadı.

**Örnek Dönüş**

```json
{
  "_id": "jhdsfhfdshj...",
  "name": "Weekly Meeting",
  "type": "meeting",
  "created_by": "dskfdshkjshfdjhjfds...",
  "participants": [
    "hjfdshfhdsjjhfdshjfs...",
    "lkrwpojfoınwhovhedsf..."
  ],
  "starts_at": 446466865,
  "ends_at": 4466466645,
  "remind_at": [45]
}
```

## POST /event

**Açıklama**

Bu erişim noktası, verilen parametreleri kullanarak isteği yapan kullanıcı adına bir etkinlik
oluşturur.

**Gerekli Header'lar**

- `Authorization`: Erişim anahtarı (`Bearer` ön eki ile birlikte)

**Gerekli Parametreler**

- `name` (string): Etkinlik adı
- `type` (string): Etkinlik türü
- `participants` (list<string>): Etkinliğe katılım sağlayan kullanıcıların ID'lerini içeren bir liste
- `starts_at` (int): Etkinliğin başlangıç zamanı (timestamp)
- `ends_at` (int): Etkinliğin bitiş zamanı (as timestamp)
- `remind_at` (list<int>): Etkinlik bildirimleri ("etkinlikten ... dakika önce" cinsinden)

**Dönüş Verisi**

- `_id` (string): Etkinlik ID'si
- `name` (string): Etkinlik adı
- `type` (string): Etkinlik türü
- `created_by` (string): Etkinliği oluşturan kullanıcının ID'si
- `participants` (list<string>): Etkinliğe katılım sağlayan kullanıcıların ID'lerini içeren bir liste
- `starts_at` (int): Etkinliğin başlangıç zamanı (timestamp)
- `ends_at` (int): Etkinliğin bitiş zamanı (as timestamp)
- `remind_at` (list<int>): Etkinlik bildirimleri ("etkinlikten ... dakika önce" cinsinden)

**Dönüş Kodları**

- `200` - Etkinlik listesi başarıyla oluşturuldu.
- `400` - Geçersiz JSON verisi.

**Örnek Dönüş**

```json
{
  "_id": "jhdsfhfdshj...",
  "name": "Weekly Meeting",
  "type": "meeting",
  "created_by": "dskfdshkjshfdjhjfds...",
  "participants": [
    "hjfdshfhdsjjhfdshjfs...",
    "lkrwpojfoınwhovhedsf..."
  ],
  "starts_at": 446466865,
  "ends_at": 4466466645,
  "remind_at": [45]
}
```

## PATCH /event

**Açıklama**

Bu erişim noktası, parametre ile verilen ID'ye sahip dokümanı bulur ve onun verisini parametre
olarak verilen veriyle modifiye eder.

**Gerekli Header'lar**

- `Authorization`: Erişim anahtarı (`Bearer` ön eki ile birlikte)

**Gerekli Parametreler**

- `_id` (string): Etkinlik ID'si
- `name` (string): Etkinlik adı
- `type` (string): Etkinlik türü
- `created_by` (string): Etkinliği oluşturan kullanıcının ID'si
- `participants` (list<string>): Etkinliğe katılım sağlayan kullanıcıların ID'lerini içeren bir liste
- `starts_at` (int): Etkinliğin başlangıç zamanı (timestamp)
- `ends_at` (int): Etkinliğin bitiş zamanı (as timestamp)
- `remind_at` (list<int>): Etkinlik bildirimleri ("etkinlikten ... dakika önce" cinsinden)

**Dönüş Kodları**

- `200` - Etkinlik başarıyla düzenlendi.
- `400` - Geçersiz JSON verisi.
- `404` - Talep edilen etkinlik mevcut değil.
- `406` - Kullanıcı bu etkinliğe sahip değil.

## DELETE /event

**Açıklama**

Bu erişim noktası, parametre olarak verilen ID'ye sahip etkinliği bulur ve siler.

**Gerekli Header'lar**

- `Authorization`: Erişim anahtarı (`Bearer` ön eki ile birlikte)

**Gerekli Parametreler**
- `event_id` (string): Etkinlik ID'si

**Dönüş Kodları**

- `200` - Etkinlik başarıyla silindi.
- `400` - Geçersiz JSON verisi.
- `404` - Talep edilen etkinlik mevcut değil.
- `406` - Kullanıcı bu etkinliğe sahip değil.