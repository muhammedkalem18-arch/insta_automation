<div align="center">

<h1>Instagram Reels Otomasyonu (n8n)</h1>

<p><b>Tek tıkla uçtan uca Reels üretim ve paylaşım hattı.</b><br>
Google Drive'dan arka plan müziği, Supabase'den ayet/hadis/söz verisi çekerek otomatik olarak <b>1080×1920 dikey görsel kart</b> tasarlar, müziğiyle birleştirip <b>Instagram Reels</b> olarak yayınlar, altına ilk yorumu atar, sayacı günceller ve geçici dosyaları temizler.</p>

<img src="https://img.shields.io/badge/n8n-Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
<img src="https://img.shields.io/badge/FFmpeg-Video%20Engine-007808?style=for-the-badge&logo=ffmpeg&logoColor=white" alt="FFmpeg" />
<img src="https://img.shields.io/badge/Supabase-DB%20%26%20Storage-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
<img src="https://img.shields.io/badge/Google%20Drive-OAuth2-4285F4?style=for-the-badge&logo=googledrive&logoColor=white" alt="Google Drive" />
<img src="https://img.shields.io/badge/Instagram-Graph%20API-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />

</div>

<hr>

<h2>Bu Otomasyon Ne Yapar?</h2>

<p>Bir Instagram sayfası için düzenli Reels üretirken yapılan bütün manuel işleri (müzik seçme, ses kesme, tasarım, Arapça harekeli metin yerleştirme, açıklama/etiket yazma, yükleme ve temizlik) tek bir n8n akışına bağlar:</p>

<ul>
  <li><b>Veri Kaynağı:</b> Arka plan müzikleri <b>Google Drive</b>'daki <code>muzikler</code> klasöründen (<code>.mp4</code>), paylaşılacak metinler ise <b>Supabase</b> veritabanından rastgele çekilir.</li>
  <li><b>Tasarım &amp; Kurgu:</b> İçerik ve ses, dışarıdan hiçbir ücretli video editörüne ihtiyaç duymadan doğrudan container içindeki <b>FFmpeg</b> ile işlenir (<code>1080×1920</code>, koyu vinyet zemin, <i>Cormorant</i> + <i>Amiri</i> fontları, altın vurgular, <code>libass</code> ile düzgün Arapça hareke yerleşimi).</li>
  <li><b>Yayınlama:</b> Instagram Graph API videoyu bir URL üzerinden istediği için dosya geçici olarak <b>Supabase Storage</b>'a yüklenir, Reels yayınlandıktan hemen sonra otomatik silinir.</li>
  <li><b>Takip &amp; Etkileşim:</b> Yayın sonrası gönderinin altına otomatik ilk yorum bırakılır ve paralel olarak Supabase'deki RPC fonksiyonu ile paylaşım sayacı artırılır.</li>
</ul>

<h2>Workflow Görseli</h2>

<p align="center">
  <img src="assets/workflow.png" alt="n8n Instagram Reels Otomasyon Akışı" width="100%" />
</p>

<pre>
Manuel Tetikleme
  └─ Google Drive (muzikler klasörü → rastgele .mp4 → indir)
       └─ FFmpeg (.mp3 ses ayır + ffprobe süre ölç)
            └─ Supabase (rastgele 1 satır içerik çek)
                 └─ Code JS (1080×1920 PNG kart üret)
                      └─ Code JS (PNG + MP3 → maks. 90 sn MP4 + caption/hashtag)
                           └─ Supabase Storage (geçici upload)
                                └─ Instagram API (REELS oluştur → 100 sn bekle → durum kontrol → yayınla)
                                     ├─ [Üst Dal] Supabase RPC (paylaşım sayacını artır)
                                     └─ [Alt Dal] Instagram API (ilk yorum) → Supabase Storage (geçici videoyu sil)
</pre>

<h2>Düğümler (Nodes) ve Görevleri</h2>

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Düğüm Adı</th>
      <th>Tür</th>
      <th>Görevi</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>1</b></td>
      <td><code>When clicking ‘Execute workflow’</code></td>
      <td>Manual Trigger</td>
      <td>Akışı manuel olarak başlatır (istersen Schedule Trigger ile günlük zamana bağlanabilir).</td>
    </tr>
    <tr>
      <td><b>2</b></td>
      <td><code>Klasoru bul1</code></td>
      <td>Google Drive</td>
      <td>Drive içinde <code>muzikler</code> adlı klasörü arar ve ID'sini alır.</td>
    </tr>
    <tr>
      <td><b>3</b></td>
      <td><code>Klasordeki dosyalar1</code></td>
      <td>Google Drive</td>
      <td>Bulunan klasörün içindeki tüm dosyaları listeler.</td>
    </tr>
    <tr>
      <td><b>4</b></td>
      <td><code>Rastgele sec1</code></td>
      <td>Code (JS)</td>
      <td>Listeden <code>.mp4</code> uzantılı dosyaları filtreler ve rastgele birini seçer.</td>
    </tr>
    <tr>
      <td><b>5</b></td>
      <td><code>Download file1</code></td>
      <td>Google Drive</td>
      <td>Seçilen video dosyasını binary veri olarak indirir.</td>
    </tr>
    <tr>
      <td><b>6</b></td>
      <td><code>ffmpeg ses ayir1</code></td>
      <td>Code (JS)</td>
      <td>Videodan sesi <code>.mp3</code> olarak ayırır (<code>ffmpeg</code>), süresini saniye cinsinden ölçer (<code>ffprobe</code>).</td>
    </tr>
    <tr>
      <td><b>7</b></td>
      <td><code>Get many rows</code></td>
      <td>Supabase</td>
      <td>Tablodan rastgele 1 satır içerik çeker (<code>motivasyon_cumlesi</code>, <code>arapcasi</code>, <code>soyleyen</code>, <code>kaynak</code>, <code>kaynak_adi</code>).</td>
    </tr>
    <tr>
      <td><b>8</b></td>
      <td><code>Code in JavaScript3</code></td>
      <td>Code (JS)</td>
      <td>1080×1920 boyutunda, vinyet zeminli ve altın vurgulu PNG kartı üretir. Arapça harekeler için <code>Amiri</code> + <code>libass</code> kullanır.</td>
    </tr>
    <tr>
      <td><b>9</b></td>
      <td><code>Code in JavaScript6</code></td>
      <td>Code (JS)</td>
      <td>Kart ile müziği birleştirip H.264/AAC MP4 (maks. 90 sn, sonda 1.5 sn fade-out) üretir; ayet/hadis türüne göre açıklama, CTA ve hashtag hazırlar.</td>
    </tr>
    <tr>
      <td><b>10</b></td>
      <td><code>HTTP Request6</code></td>
      <td>HTTP Request</td>
      <td>Oluşturulan MP4 dosyasını geçici olarak Supabase Storage'a yükler.</td>
    </tr>
    <tr>
      <td><b>11</b></td>
      <td><code>HTTP Request7</code></td>
      <td>HTTP Request</td>
      <td>Instagram Graph API'ye <code>REELS</code> tipinde medya container oluşturma isteği atar.</td>
    </tr>
    <tr>
      <td><b>12</b></td>
      <td><code>Wait1</code></td>
      <td>Wait</td>
      <td>Instagram'ın videoyu işlemesi için <b>100 saniye</b> bekler.</td>
    </tr>
    <tr>
      <td><b>13</b></td>
      <td><code>HTTP Request10</code></td>
      <td>HTTP Request</td>
      <td>Oluşturulan medyanın <code>status_code</code> ve <code>status</code> bilgisini kontrol eder.</td>
    </tr>
    <tr>
      <td><b>14</b></td>
      <td><code>HTTP Request8</code></td>
      <td>HTTP Request</td>
      <td>Hazır olan videoyu Instagram'da yayınlar (<code>media_publish</code>). Çıktı iki paralel dala ayrılır:</td>
    </tr>
    <tr>
      <td><b>15a</b></td>
      <td><code>sayi arttir</code></td>
      <td>HTTP Request</td>
      <td><i>(Üst dal)</i> Supabase RPC fonksiyonunu çağırarak ilgili içeriğin paylaşım sayısını 1 artırır.</td>
    </tr>
    <tr>
      <td><b>15b</b></td>
      <td><code>HTTP Request11</code></td>
      <td>HTTP Request</td>
      <td><i>(Alt dal)</i> Yayınlanan Reels gönderisinin altına otomatik ilk yorumu bırakır.</td>
    </tr>
    <tr>
      <td><b>16</b></td>
      <td><code>HTTP Request9</code></td>
      <td>HTTP Request</td>
      <td>Yayın tamamlandıktan sonra geçici videoyu Supabase Storage'dan siler.</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Kurulum Adımları</h2>

<h3>1. FFmpeg Destekli n8n Container'ını Kur</h3>

<p>Standart n8n imajında FFmpeg kurulu olmadığı için küçük bir <code>Dockerfile</code> oluştur:</p>

```dockerfile
FROM n8nio/n8n:latest
USER root
RUN apk add --no-cache ffmpeg
USER node
