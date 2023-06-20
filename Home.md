# Giriş

Uygulamanın wikisine hoşgeldiniz! Bu wikide, bu sunucuyu nasıl kurabileceğiniz, yönetimini nasıl yapabileceğiniz ve bu sunucunun
sağladığı API'larla nasıl etkileşime girebileceğinizi öğrenebileceksiniz. Bu bilgiler wikide ayrı sayfalar ve ayrı bölümler
altında bölümlendirilmiştir. Bu bölümlere sağ taraftaki bölmeden ulaşabilirsiniz.

- Bu sunucu yazılımı, arka tarafta Flask kütüphanesini kullanmaktadır. Flask kütüphanesinin dokümantasyonuna [bu sayfadan erişebilirsiniz.](https://flask.palletsprojects.com/en/2.3.x/)
- Projenin istemci kısmına (mobil uygulama) [buradan ulaşabilirsiniz.](https://github.com/berkakkaya/calendar_app)

# Projenin Yapısı

Bu projeyi oluşturan temel elementler istemci (mobil uygulama kısmı), sunucu ve veri tabanıdır. Sunucu yazılımı, veri tabanı çözümü olarak
MongoDB kullanmaktadır. MongoDB veri tabanını isterseniz kendi sunucunuzda çalıştırabilir (self-hosted), isterseniz de MongoDB'nin Atlas
sunucu çözümünü kullanabilirsiniz.

Projenin yapı diyagramı aşağıda verilmiştir:

<img width="1233" alt="App Organization Scheme" src="https://github.com/berkakkaya/calendar_app_server/assets/31767631/bb780973-31bf-4cc0-abd9-2b2a185632d4">