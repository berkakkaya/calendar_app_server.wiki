
# Projenin Yapısı

Bu projeyi oluşturan temel elementler istemci (mobil uygulama kısmı), sunucu ve veri tabanıdır. Sunucu yazılımı, veri tabanı çözümü olarak
MongoDB kullanmaktadır. MongoDB veri tabanını isterseniz kendi sunucunuzda çalıştırabilir (self-hosted), isterseniz de MongoDB'nin Atlas
sunucu çözümünü kullanabilirsiniz. Sunucu yazılımı belirtilen iki veri tabanı çözümünü de desteklemektedir.

- [Projenin İstemcisi (Mobil Uygulama)](https://github.com/berkakkaya/calendar_app)
- [MongoDB Websitesi](https://www.mongodb.com/)

Projenin yapı diyagramı aşağıda verilmiştir:

<img width="1100" alt="App Organization Scheme" src="https://github.com/berkakkaya/calendar_app_server/assets/31767631/bb780973-31bf-4cc0-abd9-2b2a185632d4">

# Sunucuyu Kurma ve Dağıtma (Deploying)

Bu bölümde, sunucuyu dağıtma stratejileri ve kurulum aşamalarına yer verilecektir.

## WSGI ve HTTP Sunucu Yazılımı Seçimi
Flask, geliştirme ve hata ayıklama amacıyla sunucuyu [Werkzeug](https://pypi.org/project/Werkzeug/) araç kiti üzerinden kullanıma
açmaktadır. Ancak Flask geliştiricileri, bu yapının ana sunucularda **kullanılmaması** gerektiğini şu sözlerle ifade etmiştir:
> “Production” means “not development”, which applies whether you’re serving your application publicly to millions of users or privately / locally to a single user. **Do not use the development server when deploying to production. It is intended for use only during local development. It is not designed to be particularly secure, stable, or efficient.**

Bu yüzden bu sunucu yazılımının geliştirme ve hata ayıklama amaçlı kullanımı haricinde bir WSGI ve HTTP sunucu yazılımıyla dağıtılmasını
tavsiye ediyoruz. Flask kütüphanesinin bu konuyla ilgili dokümantasyonuna [buradan ulaşabilirsiniz.](https://flask.palletsprojects.com/en/2.3.x/deploying/)

## Oturum Anahtarları
Sunucu yazılımı, kullanıcı oturumlarını yönetmek için [JWT](https://jwt.io/) standardını kullanmaktadır. Oturum anahtarları, sunucu tarafında
ikili anahtar mimarisi ile sağlanmaktadır:
- **Erişim Anahtarı (Access Token)**: Kaynaklara erişimde kullanılan anahtar. 10 dakika süreyle geçerlidir.
- **Yenileme Anahtarı (Access Token)**: Erişim anahtarını yenilemede kullanılan anahtar. 30 gün süreyle geçerlidir.

Oturum açma gerektiren erişim noktalarına (endpoint) bu anahtarları `Authorization` başlığında `Bearer` ön takısıyla belirtebilirsiniz.
Eğer özel bir istemci yazılımı kullanacaksanız, bu anahtarların yenilenme aralıklarına dikkat ediniz. Bu anahtarların yönetilmesi
için kullanılabilecek erişim noktalarına API dokümantasyonu sayfasından erişebilirsiniz.

## Kurulum ve Çalıştırılması

Öncelikle projeyi klonlayın.

```bash
git clone https://github.com/berkakkaya/calendar_app_server.git
```

Projenin gereksinimlerini saklamak için bir sanal ortam (virtual environment) oluşturunuz. Bunun için [virtualenv](https://pypi.org/project/virtualenv/)
paketini kullanabilirsiniz. Bu paketi kurmak için şu komutu girin:
```bash
pip install virtualenv
```

Kurulum tamamlandıktan sonra şu komutla kendinize yeni bir sanal ortam oluşturun:
```bash
virtualenv venv
```

Proje kök dizininde `venv` adlı yeni bir klasör göreceksiniz. Bu klasör, sizin sanal ortamınızın yer alacağı klasördür.
Sanal ortama girebilmek için aşağıdaki komutları kullanabilirseniz:

- Windows:
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```
- Linux'da:
  ```bash
  source venv/bin/activate
  ```

Gereksinimleri şu komutla kurun:
```bash
pip install -r requirements.txt
```

Proje için ortam değişkenlerini ayarlayın. Ortam değişkenlerini `.env` dosyasında saklayabilirsiniz.
MongoDB URL'sini dosyada şu şekilde belirtebilirsiniz:
```env
DATABASE_URL = "mongodb+srv://..."
```

Oturum servisinde kullanılacak erişim ve yenileme anahtarları için bir secret belirlenmesi gerekmektedir. Bu secret'ları yine
`.env` dosyasında belirtebilirsiniz. İsterseniz aşağıdaki komutla gerekli secretları oluşturabilirsiniz:
```bash
python -c "import secrets; print('REFRESH_SECRET =', secrets.token_hex(32), '\nACCESS_SECRET =', secrets.token_hex(32))"
```

Hazır olduğunuzda aşağıda belirtilen şekilde bu secretları dosyaya yerleştirin:
```env
REFRESH_SECRET = 67868...
ACCESS_SECRET = 0badaa...
```

Sunucuyu çalıştırmak için kendi WSGI ve HTTP yazılımınızı kullanın. Her ne kadar **kendi sunucunuzda yapmanızı önermesek de**
Flask üzerinden şu şekilde bir geliştirme sunucusu başlatabilirsiniz:
```bash
flask run --host 0.0.0.0
```

`--host` parametresi ile sunucunun çalışmasını istediğiniz adresi belirtebilirsiniz. Bu kombinasyon, yerel ağ üzerinden sunucuya erişebilmenize
olanak tanır. Sunucu başlatıldıktan sonra verilen IP adresinden sunucuya erişim sağlayabilirsiniz.