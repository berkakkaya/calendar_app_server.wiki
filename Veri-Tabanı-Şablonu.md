# Veri Tabanı Şablonu

Veri tabanı şablonu sayfasına hoş geldiniz. Burada, veri tabanı içerisinde kullanılan şablonlara göz atabilirsiniz. Bu şablon,
MongoDB veri tabanı kullanımı göz önünde bulundurularak tasarlanmıştır. Bu sayfada verilecek olan tablolar `Database` adlı
veri tabanı içerisinde saklanmaktadır.

## `users` (Kullanıcılar)

| Parametre            | Tipi       | Özellikler | Açıklama                                 |
|----------------------|------------|------------|------------------------------------------|
| `_id`                | `ObjectID` | Benzersiz  | Kullanıcı ID'si                          |
| `name`               | `string`   |            | Kullanıcı adı                            |
| `surname`            | `string`   |            | Kullanıcı soyadı                         |
| `username`           | `string`   | Benzersiz  | Kullanıcının kullanıcı adı (@beyza gibi) |
| `tc_identity_number` | `int`      |            | Kullanıcının T.C. kimlik numarası        |
| `phone`              | `string`   |            | Kullanıcının telefon numarası            |
| `email`              | `string`   | Benzersiz  | Kullanıcının e-postası                   |
| `address`            | `string`   |            | Kullanıcının adresi                      |
| `is_admin`           | `boolean`  |            | Kullanıcı yönetici mi?                   |

## `events` (Etkinlikler)

| Parametre      | Tipi             | Özellikler | Açıklama                                                                       |
|----------------|------------------|------------|--------------------------------------------------------------------------------|
| `_id`          | `ObjectID`       | Benzersiz  | Etkinlik ID'si                                                                 |
| `name`         | `string`         |            | Etkinlik adı                                                                   |
| `type`         | `string`         |            | Etkinlik türü (etkinlik, toplantı vb.)                                         |
| `created_by`   | `ObjectID`       |            | Etkinliği oluşturan kişinin ID'si                                              |
| `participants` | `list<ObjectID>` |            | Etkinliğe katılan kullanıcıların ID'lerini tutan bir liste                     |
| `starts_at`    | `Date`           |            | Etkinliğin başlangıç zamanı                                                    |
| `ends_at`      | `Date`           |            | Etkinliğin bitiş zamanı                                                        |
| `remind_at`    | `list<int>`      |            | Etkinlik bildirimlerinin bir listesi ("etkinlikten ... dakika önce" cinsinden) |