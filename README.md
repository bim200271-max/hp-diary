# Дневник давления / Blood Pressure Diary

[Русский](#русский) · [English](#english)

<p align="center"><img src="screenshots/app-dark.png" width="300" alt="Dark theme"> <img src="screenshots/app-light.png" width="300" alt="Light theme"></p>

*Screenshots use fictional demo data.*

## Русский

Простое веб-приложение (PWA) для учёта артериального давления и пульса. Работает в браузере на компьютере и телефоне, устанавливается как обычное приложение и не требует регистрации и сервера.

**Открыть:** https://bim200271-max.github.io/hp-diary/

### Возможности

- Ввод верхнего и нижнего давления, пульса и заметки, с проверкой значений.
- Последнее измерение, дата и оценка уровня давления.
- График давления и пульса с выбором периода: неделя, месяц, год, всё время или свой диапазон дат. Под графиком показаны средние значения.
- График изменения давления относительно предыдущего измерения.
- Нажатие на график открывает его на весь экран в альбомном режиме (закрыть: нажатие, «Закрыть» или Esc).
- Сохранение графика в PDF (A4, книжная или альбомная ориентация).
- Импорт из XLS, XLSX и CSV (в том числе из приложения «Кардио Журнал») с выбором периода. Для XLS и XLSX нужен интернет при первой загрузке библиотеки SheetJS.
- Выгрузка в CSV, правка и удаление заметок, очистка всех записей, напоминание о резервной копии.
- Тёмная тема и адаптивный вид для смартфона.
- Работа без интернета после первой загрузки (service worker).

### Установка на устройство

- **Android (Chrome):** меню ⋮ → «Установить приложение».
- **iPhone (Safari):** «Поделиться» → «На экран Домой».
- **Компьютер (Chrome/Edge):** значок установки в адресной строке.

### Конфиденциальность

Все данные хранятся только в браузере устройства (`localStorage`) и никуда не отправляются. Данные на разных устройствах не синхронизируются. Для переноса используйте экспорт и импорт CSV.

### Файлы проекта

| Файл | Назначение |
|---|---|
| `index.html` | Всё приложение: интерфейс, графики, импорт и экспорт |
| `manifest.json` | Описание PWA (название, иконки, цвета) |
| `sw.js` | Service worker для работы офлайн |
| `icon-192.png`, `icon-512.png` | Иконки приложения |

### Публикация

Сайт размещён на GitHub Pages (Settings → Pages → ветка `main`, папка `/ (root)`). Чтобы обновить его, загрузите новые файлы в репозиторий и через 1–2 минуты обновите страницу (Ctrl+F5).

> Приложение не является медицинским изделием и не заменяет консультацию врача.

---

## English

A simple installable web app (PWA) for tracking blood pressure and pulse. Runs in any browser on desktop and phone, no sign-up and no server.

**Open:** https://bim200271-max.github.io/hp-diary/

### Features

- Log systolic/diastolic pressure, pulse and a note, with input validation.
- Latest measurement with date and status.
- Pressure and pulse chart with period selection: week, month, year, all time or a custom date range; averages shown below.
- Chart of pressure change versus the previous measurement.
- Tap a chart to open it full screen in landscape mode.
- Export the chart to PDF (A4, portrait or landscape).
- Import from XLS, XLSX and CSV (including the "Cardio Journal" app) with a period filter.
- CSV export, inline note editing, backup reminder.
- Dark theme, mobile-friendly layout, works offline after first load.

### Install

- **Android (Chrome):** menu ⋮ → "Install app".
- **iPhone (Safari):** Share → "Add to Home Screen".
- **Desktop (Chrome/Edge):** install icon in the address bar.

### Privacy

All data stays in your browser (`localStorage`) and is never sent anywhere. Data is not synced between devices; use CSV export/import to move it.

### Run locally

Open `index.html` in a browser, or serve the folder with any static server. No build step is needed.

> This app is not a medical device and does not replace professional medical advice.

## License

[MIT](LICENSE)