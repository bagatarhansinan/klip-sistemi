# Kurulum

Sırayla uygula. Her adımın kontrolü geçmeden sonrakine geçme. Kullanıcıya kısa durum ver; büyük indirmeden önce boyutu söyleyip onay al.

## 0. Bak ve sor

- Git ve Docker Desktop kurulu mu? Değilse kullanıcı kursun: git-scm.com, docker.com/products/docker-desktop.
- NVIDIA ekran kartı var mı (`nvidia-smi`)? Varsa ekran kartlı kurulum: imajlar diskte yaklaşık 20 GB. Yoksa işlemciyle çalışır: daha az yer, belirgin şekilde daha yavaş.
- En az 40 GB boş disk olsun; her video işi birkaç GB daha tutar, 7 gün sonra silinir.
- Kullanıcıya sor: kurulacak klasör, hangi yayıncının kesitleri, izin nerede yazıyor.

Windows'ta ve NVIDIA kartla denendi. Mac ve Linux'ta denenmedi; orada takılan adımı uydurma, hatayı oku.

## 1. Kod

OpenShorts (MIT) üzerine bu sistemin değişiklikleri eklenir. Klasörde zaten bir `openshorts` varsa üstüne yazma, sor.

```bash
git clone -c core.autocrlf=input https://github.com/mutonby/openshorts.git
cd openshorts
git checkout -b klip-sistemi 5692dfe5653fa0e0e35267ac898ba99b6a045667
git apply "<bu paketin klasörü>/sistem.patch"
```

Kontrol: `publish_prep.py` ve `animate.py` oluşmuş olmalı. Yama başka bir sürüme uygulanmaz, o yüzden yukarıdaki sürümde kal.

## 2. Ayarlar

`ayarlar.env` dosyasını `openshorts/.env` olarak kopyala. NVIDIA varsa dosyadaki dört ekran kartı satırının başındaki `#` işaretini kaldır ve `docker-compose.nvidia.yml` dosyasını `openshorts/docker-compose.override.yml` olarak kopyala.

**Yapay zekâ anahtarı:** Klipleri seçen model için biri gerekir. Kullanıcı `.env` içine kendisi yazar, sana göndermez:

- `GEMINI_API_KEY=` : aistudio.google.com/apikey, ücretsiz kotası var, yoğun günde dolabilir.
- `ANTHROPIC_API_KEY=` : platform.claude.com, kullandıkça ücretli; claude.ai aboneliğinden ayrıdır.

## 3. Kur ve aç

```bash
docker compose up -d --build
```

İlk kurulum uzun sürer; arka planda çalıştır, bitince devam et. Kontrol:

```bash
docker compose ps
curl -s http://localhost:8000/api/config
```

Üç konteyner ayakta olmalı, panel `http://localhost:5175/#app` açılmalı. Panelde "AI key missing" yazıyorsa anahtar okunmamıştır: `.env` dosyasını kaydettir, `docker compose restart backend`.

Hazırlama aracını dene: `docker exec openshorts-backend python publish_prep.py --help`.

## 4. Claude'a bağla

```bash
claude mcp add --scope user --transport http openshorts http://localhost:8000/mcp
```

Bu paketin klasörünü `~/.claude/skills/klip-sistemi` altına kopyala. Yeni bir oturumda "şu videodan klip çıkar" demek yeter.

## 5. Paylaşım hesapları

Kullanıcı claude.ai'de Ayarlar → Bağlayıcılar'dan kendi hesabıyla bağlar:

- **Metricool:** YouTube, TikTok, Instagram hesaplarını da Metricool içinde bağlar. Ücretsiz plan yeter.
- **Higgsfield** (isteğe bağlı): büyük videoyu Metricool'a bağlantı olarak vermek için.

Kontrol: `getBrandSettings` kullanıcının kanalını göstermeli.

## 6. Dene

Kullanıcının izni olan kısa bir videoyla [SKILL.md](SKILL.md) adımlarını 4. adıma kadar uygula, taslağı göster. Hiçbir şey yayınlama.

## Takılırsan

- **Docker (Windows):** Claude masaüstü uygulamasının içinden `Start-Process` ile açılırsa `engine.sock` hatası verip fabrika ayarına dönmeyi önerebilir; kabul etme. `explorer.exe "<Docker Desktop.exe yolu>"` ile aç.
- **Python dosyası değişti:** `docker compose restart -t 3 backend`. Klip çizilirken dosya değiştirme.
- **`render-service/` değişti:** `docker compose build renderer`, sonra `docker compose up -d renderer`.
- **Git Bash'te `docker exec` yolları bozuluyor:** `export MSYS_NO_PATHCONV=1`.
- **Gemini 429:** günlük ücretsiz kota doldu; ertesi gün devam et ya da diğer anahtara geç.
- **Süre ayarı:** `CLIP_MIN_SECONDS` 60 değil 70: duraklamalar kesilince klip kısalır.
