---
name: klip-sistemi
description: Uzun yayın veya videodan dikey, animasyonlu, altyazılı klip çıkarır, paylaşıma hazırlar ve onayla Metricool'da planlar. Kullanıcı bir video linki atıp klip istediğinde, "sıradaki klibi hazırla", "paylaş", "planla", "sonuçlara bak" dediğinde ya da bu sistemi kurmak istediğinde kullan.
---

# Klip sistemi

Zincir: video linki → klipler → animasyon → küfür bipi, düzgün altyazı, kapanış ekranı → başlık ve açıklama → kullanıcı onayı → Metricool → sonuç takibi.

Üretim bilgisayardaki OpenShorts'ta (panel `http://localhost:5175/#app`, API `http://localhost:8000`), paylaşım Metricool bağlayıcısında yapılır. İkisini sen bağlarsın.

**Önce oku:** [KURALLAR.md](KURALLAR.md). Görünüş, metin ve paylaşım kuralları orada; her işte geçerlidir.

**Sistem kurulu mu?** `curl -s http://localhost:8000/api/config` yanıt vermiyorsa: `openshorts` klasörü varsa Docker'ı açıp `docker compose up -d` çalıştır; klasör yoksa [KURULUM.md](KURULUM.md) adımlarını uygula.

## 1. Klip çıkar

1. İlk kez gelen yayıncı için sor: kesit paylaşma izni var mı, nerede söylemiş? İzin yoksa durup söyle. Yayıncının adını ve kanalını not et ("Kick: Ad").
2. `openshorts` MCP aracı `process_video`: `source_url`, `confirm_rights: true`, `hook_style: "sticker"`. Araç yoksa aynı iş panelden yapılır. Süreyi verme, `.env` belirler.
3. `get_job_status` ile bitmesini bekle, sonra `list_clips`.
4. Her klibi animasyonlu yap (numara 0'dan başlar, klip başına birkaç dakika, sırayla):

   ```bash
   curl -s -X POST http://localhost:8000/api/clip/mode -H "Content-Type: application/json" \
     -d '{"job_id":"<iş>","clip_index":0,"mode":"animated"}'
   ```

## 2. Seç

Her klibin sözlerini oku (`GET /api/clip/<iş>/<numara>/transcript`) ve birkaç karesine bak. Şunları kullanıcıya söyle:

- küfür, siyaset, başkasına yakıştırılmış doğrulanmamış söz, reklam, ekranın kenarında yarım kalmış yazı
- aynı konuyu başka bir kesit kanalı paylaşmış mı
- yanlış duyulmuş kelimeler (anlamsız duran kelime çoğu zaman yanlış duyulmuştur)

En temiz klibi öner, tek klip.

## 3. Paylaşıma hazırla

`openshorts` klasöründe (numara 1'den başlar):

```bash
docker exec openshorts-backend python publish_prep.py <iş> <numara> \
  --question "Bu konu hakkında senin düşüncelerin ne?" --credit "Kick: Ad" \
  --fix yanlış=doğru --bleep kelime
```

- Küfürleri kendisi bulur, sesi bipler, yazıyı yıldızlar. Kaçırdığı olursa `--bleep`.
- `--fix` ve `--bleep` birden çok kez yazılabilir, gerekmiyorsa hiç yazma. Klipte geçmeyen kelime hata verir.
- Sonuç `output/<iş>/ready_clip_<numara>.mp4`; asıl klip değişmez. Çıktıdaki `said`, klipte söylenenlerdir: başlık ve açıklamayı bundan yaz.
- Emin olamadığın düzeltmeyi kullanıcıya saniyesiyle söyle, dinlesin.

Dosyayı kullanıcının istediği yere kopyala: `output/` içindeki işler 7 gün sonra silinir.

Kontrol et: `docker exec openshorts-backend ffmpeg -v error -i output/<iş>/ready_clip_<numara>.mp4 -f null -` boş dönmeli; biplenen anın, düzeltilen yazıların ve son ekranın karelerine bak.

## 4. Taslağı göster

Videoyu, başlığı, açıklamayı, etiketleri, kanalı ve saati birlikte göster. "Planla" onayını bekle. Değişiklik gelirse yeniden göster.

## 5. Planla

Onaydan sonra:

1. Metricool yalnızca internetteki bir bağlantıdan video alır. Bağlı Higgsfield varsa `media_upload` → dönen adrese yükle → `media_confirm`:

   ```bash
   curl -sS -X PUT -H "Content-Type: video/mp4" -H "If-None-Match: *" --data-binary @klip.mp4 "<upload_url>"
   ```

   Bu bağlantı herkese açıktır; ilk seferde kullanıcıya söyle. Higgsfield yoksa kullanıcı videoyu Google Drive'a atar (Drive, Metricool'da bağlı olmalı) ya da videoyu Metricool'a kendi ekler.
2. `getBrandSettings` ile marka numarasını, saat dilimini ve bağlı kanalları al. `getScheduledPosts` ile o güne bak.
3. `createScheduledPost`: `media` o bağlantı, `text` açıklama, `youtubeData` içinde `title`, `type: "short"`, `privacy: "public"`, `madeForKids: false`.
4. `getScheduledPosts` ile kaydı doğrula, kullanıcıya gününü ve saatini söyle.

## 6. Sonuca bak

Yayından sonra Metricool'dan izlenmeleri al. İlk üç klipte hangi konu ve başlığın tuttuğunu yaz, sıradakini ona göre öner. Kullanıcı her gün rapor isterse zamanlanmış görev kur; uygulama açıkken çalışır.
