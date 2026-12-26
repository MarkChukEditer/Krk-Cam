# Krk Cam

Неофициальный просмотрщик городских камер Красноярска (cam.krk.ru) для Windows.

Приложение открывает сайт камер в удобном окне — без вкладок браузера и лишних интерфейсов.

## Возможности

- Просмотр городских камер Красноярска
- Работает одним файлом EXE — установка не нужна
- Лёгкий и быстрый запуск

> При первом запуске Windows может показать окно SmartScreen. Это нормально:
> у файла нет цифровой подписи. Нажми «Подробнее» → «Выполнить в любом случае».

## Важно

- Камеры и видеопоток принадлежат ООО «Орион телеком», официальный сайт — cam.krk.ru.
- Krk Cam — неофициальный просмотрщик и никак не связан с оператором камер.
- Приложение не записывает и не хранит видео — только показывает то, что доступно на сайте.
- Запрещено использовать записи с камер для нарушения прав и свобод других людей.

## Структура проекта

```
KrkCam/
├── main.js            — главный скрипт приложения
├── package.json       — настройки проекта и сборки
├── icon.ico           — иконка приложения
└── node_modules/      — библиотеки (в репозиторий не заливают)
```

## Исходный код

### main.js

```javascript
const { app, BrowserWindow } = require('electron');

function createWindow() {
  const win = new BrowserWindow({
    width: 1280,
    height: 800,
    title: 'Krk Cam',
    icon: 'icon.ico'
  });

  win.loadURL('https://cam.krk.ru');
}

app.whenReady().then(createWindow);

app.on('window-all-closed', () => {
  app.quit();
});
```

### package.json

```json
{
  "name": "krk-cam",
  "version": "1.0.0",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "build": "electron-builder"
  },
  "build": {
    "appId": "ru.krkkam.app",
    "win": {
      "icon": "icon.ico",
      "target": ["portable"]
    }
  }
}
```

## Технологии

- [Electron](https://www.electronjs.org) — оболочка приложения
- HTML + CSS — интерфейс
