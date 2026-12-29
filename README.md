<div align="center">

# Klip Sistemi

**Yayın linkini Claude'a at. Klipleri çıkarsın, düzenlesin, sen onaylayınca paylaşımı planlasın.**

<img src="gorseller/once-sonra.gif" width="640" alt="Solda ham görüntü, sağda aynı görüntüden çıkan klip: eğik etiketli başlık, animasyonlu sahneler, altyazı ve kapanış sorusu">

</div>

Uzun bir yayından 70–90 saniyelik dikey klipler çıkarır. Başlığı, animasyonları, altyazıyı ve kapanış ekranını kendisi ekler; küfrü bipler, başlık ve açıklamayı yazar.

## Claude'un içinde çalışır

Yeni bir program öğrenmene gerek yok. Claude Code'a normal cümlelerle yazarsın, kurulumu da günlük işi de o yapar.

<div align="center">
<img src="gorseller/claude-akisi.gif" width="640" alt="Temsili sohbet: kullanıcı link atıyor, Claude klipleri hazırlayıp taslağı gösteriyor, kullanıcı planla yazınca paylaşım planlanıyor">
</div>

| Nerede | Çalışır mı |
|---|---|
| Claude masaüstü uygulaması, Code sekmesi | Evet, burada geliştirildi |
| Terminalde veya kod editöründe Claude Code | Evet, aynı komutları kullanır |
| claude.ai sohbeti ve telefon | Hayır, videolar senin bilgisayarında işlenir |

## Kurulum

Claude Code'u aç ve şunu yapıştır:

```text
https://github.com/bagatarhansinan/klip-sistemi reposunu indir, SKILL.md ve KURULUM.md dosyalarını oku, sistemi kur ve çalıştır.
```

Claude eksik olanı söyler, büyük indirmeden önce sorar, bitince bir deneme klibi çıkarır.

**Gerekenler**

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) ve [Git](https://git-scm.com)
- En az 40 GB boş disk
- Gemini (ücretsiz kotası var) ya da Claude API (kullandıkça ücretli) anahtarı
- Paylaşım için bir [Metricool](https://metricool.com) hesabı; ücretsiz planı yeter

NVIDIA ekran kartı şart değil ama işi çok hızlandırır.

## Nasıl kullanılır

| Şunu yaz | Claude ne yapar |
|---|---|
| "Şu yayından klip çıkar: *link*" | Yayını indirir, en iyi anları bulur, klipleri çizer |
| "En temizini paylaşıma hazırla" | Küfür, siyaset ve yanlış altyazıya bakar, birini önerip hazırlar |
| "Başlığı kısalt", "kapanış düz renk olsun" | Düzeltir, eskiyi ve yeniyi yan yana gösterir |
| "Planla" | Metricool'da gününe ve saatine koyar |
| "Sonuçlara bak" | İzlenmeleri okur, sıradaki konuyu önerir |

**Onaysız hiçbir şey yayınlanmaz.** Her paylaşımdan önce videoyu, metni, kanalı ve saati görürsün.

## Klipte neler oluyor

1. **Konuşma yazıya dökülür**, en ilgi çekici anlar seçilir.
2. **Duraklamalar kesilir**, görüntü konuşanı takip eden dikey kareye çevrilir.
3. **Animasyonlar çizilir:** adımlar, karşılaştırmalar, sayılar, haritalar. Yalnızca söylenen şey çizilir.
4. **Başlık ve altyazı** eklenir, söylenen kelime sarı yanar.
5. **Küfür biplenir**, yazısı yıldızlanır.
6. **Kapanış ekranı** izleyiciye bir soru sorar ve yayıncının kanalını gösterir.

<div align="center">
<img src="gorseller/kufur-bip.gif" width="640" alt="Aynı an, önce ve sonra: altyazıdaki kelime yıldızlanıyor, ses dalgasında o kelimenin yerine bip geliyor">
</div>

## Kendine göre değiştir

Bütün tarz [KURALLAR.md](KURALLAR.md) içinde, düz Türkçe: süre, renk, müzik, kapanış sorusu, açıklamanın dili, etiketler, paylaşım saati. Dosyayı değiştir ya da Claude'a "bundan sonra şöyle yap" de.

## Sık sorulanlar

**Herkesin videosundan klip çıkarabilir miyim?**
Yalnızca sahibinin izin verdiklerinden. İzin telifi çözer ama YouTube, Instagram ve TikTok başkasının videosunu olduğu gibi paylaşan kanalları az önerebilir; kendi yorumunu eklemek en iyisidir.

**Videolarım nereye gidiyor?**
Çizim ve düzenleme senin bilgisayarında yapılır. Konuşmanın yazısı ve bazı kareler, seçtiğin yapay zekâya (Gemini ya da Claude) gönderilir; hiç konuşma olmayan videoda Gemini videonun kendisini izler. Klip ancak paylaşımı onayladığında paylaşım için internete yüklenir.

**Anahtarlarımı Claude'a vermem gerekiyor mu?**
Hayır. Kendi bilgisayarındaki `.env` dosyasına sen yazarsın.

**Mac'te çalışır mı?**
Denenmedi. Windows 11 ve NVIDIA ekran kartıyla geliştirildi. Denersen sonucu [buraya yaz](https://github.com/bagatarhansinan/klip-sistemi/issues).

## Dosyalar

| Dosya | İçinde ne var |
|---|---|
| [SKILL.md](SKILL.md) | Claude'un izlediği günlük akış |
| [KURALLAR.md](KURALLAR.md) | Görünüş, metin ve paylaşım kuralları |
| [KURULUM.md](KURULUM.md) | Adım adım kurulum ve bilinen sorunlar |
| `sistem.patch` | OpenShorts üzerine eklenen kod |
| `ayarlar.env`, `docker-compose.nvidia.yml` | Örnek ayarlar, içinde anahtar yok |

## Lisans

MIT. [OpenShorts](https://github.com/mutonby/openshorts) üzerine kuruludur ve onun lisansını korur. İkonlar [Lucide](https://lucide.dev) (ISC), sesler [sfx-kit](https://github.com/wyzowl/sfx-kit) (CC0).

<sub>Gif'lerdeki konuşmacı çizimdir; klip görüntüleri sistemin gerçek çıktısıdır, sohbet temsilidir.</sub>
