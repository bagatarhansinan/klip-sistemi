# Klip Sistemi

Uzun yayınlardan dikey, animasyonlu, altyazılı klip çıkaran ve onayınla sosyal medyada planlayan sistem. Kurulumu da günlük işi de Claude yapar.

**Link at → klipler çıksın → taslağı gör → "planla" de.**

## Kurulum

Claude Code'u aç (masaüstü uygulamasında Code sekmesi ya da terminal) ve şunu yaz:

> https://github.com/bagatarhansinan/klip-sistemi reposunu indir, SKILL.md ve KURULUM.md dosyalarını oku, sistemi kur ve çalıştır.

Gerekenler:

- Docker Desktop ve Git
- En az 40 GB boş disk
- Kendi Gemini ya da Claude API anahtarın
- Paylaşım için kendi Metricool hesabın

NVIDIA ekran kartı varsa çok daha hızlı çalışır. Windows ve NVIDIA kartla geliştirildi; Mac ve Linux'ta denenmedi.

## Ne yapar

- Videonun en iyi anlarını bulur, 70–90 saniyelik dikey kliplere çevirir.
- Anlatılanı gösteren sarı animasyon sahneleri, küçük altyazı ve eğik etiketli başlık ekler.
- Küfürleri bipler, yazısını yıldızlar, yanlış duyulan altyazıları düzeltir.
- Klibi izleyiciye soru soran bir kapanış ekranıyla bitirir.
- Konuşur gibi, kısa bir başlık ve açıklama yazar.
- Sen onaylayınca Metricool'da planlar. Onaysız hiçbir şey yayınlamaz.

## Dosyalar

| Dosya | İçinde ne var |
|---|---|
| `SKILL.md` | Claude'un izlediği günlük akış |
| `KURALLAR.md` | Görünüş, metin ve paylaşım kuralları; kendine göre değiştir |
| `KURULUM.md` | Adım adım kurulum ve bilinen sorunlar |
| `sistem.patch` | OpenShorts üzerine eklenen kod |
| `ayarlar.env` | Örnek ayarlar, içinde anahtar yok |
| `docker-compose.nvidia.yml` | NVIDIA kart ayarı |

## Bilmen gereken

Yalnızca sahibinin izin verdiği videolardan klip çıkar. İzin telifi çözer ama platformlar başkasının videosunu olduğu gibi paylaşan kanalları daha az önerebilir; kendi yorumunu eklemek en iyisidir.

## Lisans

MIT. [OpenShorts](https://github.com/mutonby/openshorts) üzerine kuruludur ve onun lisansını korur. İkonlar [Lucide](https://lucide.dev) (ISC), sesler [sfx-kit](https://github.com/wyzowl/sfx-kit) (CC0); ayrıntılar `sistem.patch` içindeki lisans dosyalarında.
