# ExpressJS Joke API

Express.js ile geliştirilmiş, şakalar üzerinde CRUD işlemleri sunan basit bir REST API.

## Özellikler

- Rastgele veya ID ile şaka getirme
- Türe göre filtreleme
- Yeni şaka ekleme
- Şakaları tamamen veya kısmen güncelleme
- Master key ile korunan geçici silme işlemleri
- Postman koleksiyonu

## Kurulum

Gereksinim: Node.js 20.12 veya üzeri.

```bash
git clone https://github.com/mustafaacan/ExpressJS-Joke-API.git
cd ExpressJS-Joke-API
npm install
cp .env.example .env
npm run dev
```

Uygulama varsayılan olarak `http://localhost:3000` adresinde çalışır.

## Ortam değişkenleri

| Değişken | Açıklama | Varsayılan |
| --- | --- | --- |
| `PORT` | Sunucunun çalışacağı port | `3000` |
| `MASTER_KEY` | DELETE isteklerinde `x-master-key` başlığıyla gönderilen demo anahtarı | `4VGP2DN-6EWM4SJ-N6FGRHV-Z3PR3TT` |

Bu proje öğrenim amaçlı olduğu için demo master key herkese açıktır. Gerçek bir uygulamada gizli ve güçlü bir anahtar kullanılmalı, `.env` dosyası repoya eklenmemelidir.

## API uçları

| Metot | Uç | Açıklama |
| --- | --- | --- |
| `GET` | `/` veya `/random` | Rastgele bir şaka getirir |
| `GET` | `/jokes/:id` | ID ile bir şaka getirir |
| `GET` | `/filter?type=Science` | Şakaları türe göre filtreler |
| `POST` | `/jokes` | Yeni şaka ekler |
| `PUT` | `/jokes/:id` | Bir şakayı tamamen günceller |
| `PATCH` | `/jokes/:id` | Bir şakayı kısmen günceller |
| `DELETE` | `/jokes/:id` | Bir şakayı geçici olarak siler |
| `DELETE` | `/all` | Tüm şakaları geçici olarak siler |

### Yeni şaka örneği

```bash
curl -X POST http://localhost:3000/jokes \
  -H "Content-Type: application/json" \
  -d '{"text":"Why did the developer go broke? Because they used up all their cache.","type":"Programming"}'
```

### Silme örneği

```bash
curl -X DELETE http://localhost:3000/jokes/1 \
  -H "x-master-key: 4VGP2DN-6EWM4SJ-N6FGRHV-Z3PR3TT"
```

Hazır istekler için [`postman/JokeAPI.postman_collection.json`](postman/JokeAPI.postman_collection.json) koleksiyonunu Postman'e aktarabilirsiniz.

## Proje yapısı

```text
.
├── src/
│   └── index.js
├── docs/
│   └── Notes.txt
├── postman/
│   └── JokeAPI.postman_collection.json
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

> Veriler bellekte tutulur. Sunucu yeniden başlatıldığında çalışma sırasında yapılan değişiklikler sıfırlanır.

## Lisans

MIT
