# Giriş

API dokümantasyon sayfasına hoş geldiniz. Göz atmaya başlamadan önce size birkaç not belirtmek istiyoruz:
- Oturum açmanın gerekli olduğu erişim noktalarında (endpoint) `Authorization` başlığını `Bearer` ön ekiyle belirtin.
- Parametre gerektiren yerlere veriyi JSON olarak sağlayın. Aksi taktirde büyük ihtimalle `400` koduyla bir dönüş alacaksınız.

# Oturum Yönetimi
Bu başlıktaki erişim noktaları, kullanıcının kayıt olup oturum açabilmesini sağlar. Ayrıca erişim anahtarının
yönetilmesini sağlayan erişim noktası da içerir.

## POST /login

### Açıklama

Kullanıcının, sunucuda var olan hesabına giriş yapmasını sağlar.
Bu erişim noktası, bir erişim anahtarı ve bir yenileme anahtarı döndürür.

### Gerekli Parametreler
- `email` (string): E-posta
- `password` (string): Şifre

### Dönüş Kodları
- `200` - Kullanıcı oturum açtı.
- `400` - Geçersiz istek.
- `403` - Yanlış e-posta veya şifre.

### Örnek Dönüş

```json
{
  "access_token": "abcdewdfwfw...",
  "refresh_token": "sfdhjhfdshjfds..."
}
```

## POST /register

### Açıklama

Kullanıcının sunucuya kayıt olmasını sağlar.
Bu erişim noktası, bir erişim anahtarı ve bir yenileme anahtarı döndürür.

### Gerekli Parametreler
- `email` (string): E-posta
- `password` (string): Şifre

### Gerekli Parametreler
- `name` (string): Kullanıcının adı
- `surname` (string): Kullanıcının soyadı
- `email` (string): Kullanıcının e-postası
- `username` (string): Benzersiz bir kullanıcı adı
- `password` (string): Kullanıcının şifresi
- `tc_identity_number` (int): Kullanıcının T.C. kimlik numarası
- `phone` (string): Kullanıcının telefon numarası
- `address` (string): Kullanıcının adresi

### Dönüş Kodları
- `200` - Kullanıcı başarıyla kayıt oldu.
- `400` - Gerekli parametreler eksik.
- `409` - Benzer e-postaya ve/veya şifreye sahip bir kullanıcı mevcut.

### Örnek Dönüş
```json
{
  "access_token": "dsfhfhdsjdfs....",
  "refresh_token": "dskjfdsjfdskjkfdj..."
}
```

## POST /token

**Bu erişim noktasını kullanmak için oturum açılmalıdır.**

### Açıklama
Bu erişim noktası kullanıcıya yeni bir erişim anahtarı oluşturur.