# Universal Shop — Telegram Mini App (`tg-studio`)

Bu qovluq Telegram içində açılan şəkilli **Kataloq Reklam Studiyası**dır (0 server, 0 backend, birbaşa `Telegram.WebApp.sendData()` ilə `@universalepinccbot` botuna qoşulur).

## 1. İndi — GitHub Pages ilə pulsuz aktivləşdirmə (2 dəqiqə)

1. Qiymət faylını yeniləyin (artıq yaradılıb):
   ```powershell
   .\aletler\.venv\Scripts\python.exe aletler\miniapp_yenile.py --yenile
   ```
2. GitHub-da yeni **public** repo yaradın (məs: `universalepin-tg-studio`) və bu qovluqdakı 2 faylı (`index.html` və `kataloq-mini.json`) kök qovluğa yükləyin.
3. Repo-da **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save** seçin.
4. 1 dəqiqə sonra verilən HTTPS linkini (məs: `https://<istifadeci>.github.io/universalepin-tg-studio/`) layihənin `.env` faylına əlavə edin:
   ```env
   TELEGRAM_MINIAPP_URL=https://<istifadeci>.github.io/universalepin-tg-studio/
   ```
5. Botu yenidən başladın (`.\aletler\telegram-bot.ps1`) və Telegram-da `/start` basın → alt menyuda **📱 Kataloq Studio** düyməsi avtomatik açılacaq!

> **Qeyd:** GitHub Pages-də qiymətləri yeniləmək üçün `python aletler/miniapp_yenile.py --yenile` işlədib `kataloq-mini.json` faylını yeniləməyiniz kifayətdir (render zamanı bot onsuz da saytdan 100% canlı qiymət çəkir!).

## 2. Sonra — `universalepin.com/tg-studio/` serverinə köçürmə (1 fayl!)

1. Yalnız `tg-studio/index.html` faylını saytın serverində `/tg-studio/index.html` yoluna yükləyin (`kataloq-mini.json` lazım deyil!).
2. `index.html` avtomatik `universalepin.com` domenində olduğunu tanıyır və qiymətləri birbaşa `/assets/cat/games-az.json` faylından 100% canlı oxuyur (CORS problemi olmadan).
3. `.env` faylında linki dəyişin:
   ```env
   TELEGRAM_MINIAPP_URL=https://www.universalepin.com/tg-studio/
   ```
