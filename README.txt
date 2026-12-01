Japanese Quest: приложение для Android (PWA)

Что внутри
  index.html            игра целиком
  manifest.webmanifest  название, иконки, полноэкранный режим
  sw.js                 работа без интернета
  icons/                иконки 192, 512 и maskable

Как установить на телефон
1. Выложите папку на любой хостинг с HTTPS (GitHub Pages, Netlify, Cloudflare Pages: достаточно перетащить папку).
2. Откройте адрес в Chrome на Android.
3. Меню (три точки) -> «Установить приложение» / «Добавить на главный экран».
Игра появится значком, откроется на весь экран и будет работать без сети. Прогресс хранится на устройстве.

Как получить APK (для Google Play или установки файлом)
Вариант 1, без программирования: pwabuilder.com -> введите адрес сайта -> Android -> скачайте пакет.
Вариант 2, Capacitor: npm i @capacitor/core @capacitor/cli @capacitor/android; npx cap init "Japanese Quest" com.example.japanesequest --web-dir .; npx cap add android; npx cap open android -> Build APK в Android Studio..
