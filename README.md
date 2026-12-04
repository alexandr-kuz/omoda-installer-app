<div align="center">

<p>
  <img src="media/ic_installer.png" alt="COMODA Installer Icon" width="88" />
  &nbsp;&nbsp;&nbsp;
  <img src="media/zz_brand_emblem.svg" alt="COMODA Emblem" width="64" />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/zz_brand_wordmark_dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="media/zz_brand_wordmark_light.svg" />
    <img src="media/zz_brand_wordmark_light.svg" alt="COMODA" height="30" />
  </picture>
  &nbsp;&nbsp;&nbsp;
  <img src="media/ic_installer_round.png" alt="COMODA Installer Round Icon" width="88" />
</p>

<h3>Установщик мод-лаунчера для OMODA C5 / Chery T19C</h3>

<p>
  <strong>🇷🇺 Русский</strong> &nbsp;|&nbsp; <a href="README.en.md">🇬🇧 English</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Installer-v1.6.7-00E5FF?style=for-the-badge&logo=android&logoColor=white" alt="Installer v1.6.7" />
  <img src="https://img.shields.io/badge/Launcher-v1.0.153-0EA5E9?style=for-the-badge" alt="Launcher v1.0.153" />
  <img src="https://img.shields.io/badge/Platform-Android%2010%20%2F%20YFVE-1E293B?style=for-the-badge" alt="Android 10 YFVE" />
</p>

<p>
  <a href="https://github.com/alexandr-kuz/omoda-installer-app/releases/latest/download/installer.apk">
    <img src="https://img.shields.io/badge/СКАЧАТЬ_INSTALLER.APK_(v1.6.7)-00B4D8?style=for-the-badge&logo=download&logoColor=white" alt="Скачать installer.apk" />
  </a>
</p>

<sub>Исходный код приложения и системных модулей закрыт. На этой странице публикуются только подписанные релизные APK-сборки установщика.</sub>

</div>

---

## О проекте

**COMODA Installer** — мобильный Android-установщик для безопасного развёртывания и обновления мод-лаунчера **COMODA** на штатном головном устройстве **OMODA C5 / Chery T19C** (SoC `SEMIDRIVE X9`, Android 10, прошивка YFVE) по Wi-Fi или USB-ADB без перепрошивки через флешку.

Перед изменением системных файлов установщик автоматически сохраняет оригинальные бэкапы на ГУ, проверяет **SHA-256** каждого загружаемого пакета и позволяет откатиться обратно в сток.

---

## Основные возможности лаунчера

| Раздел | Что добавлено и улучшено |
|---|---|
| **3 рабочих стола** | Главная сетка иконок, стол виджетов (Музыка, Визуализатор, Flip-часы, Погода, Бортовой журнал, «Окно» приложений) и экран **Split** для 2 приложений рядом |
| **Яндекс.Музыка и Навигатор** | Встроенный плеер Я.Музыки («Моя волна», тексты, обложки, кнопки на руле) + сплит с Я.Навигатором + согласованный уровень подсказок |
| **Видео 16:9 / 24:9 и Dock** | Плавающая панель быстрых переключений, плавающая кнопка «Назад» и полноэкранный режим без обрезания краёв |
| **COMODA Keyboard v2.1** | Автомобильная клавиатура на 11 языков с тёмной/светлой темой, цифровой панелью и крупными клавишами |
| **Камера 360° (AVM)** | Русификация подсказок, удаление мешающей нижней плашки, чёткие стрелки направления, экономия ресурсов AVM |
| **Центр настроек и OTA** | Управление приложениями (заморозка, разрешения), RAM Plus, DSP/эквалайзер, GNSS/CAN-телеметрия и автообновления OTA |

---

## Что устанавливает Установщик

1. **COMODA Launcher** (`1.0.153`) — модифицированный автомобильный рабочий стол.
2. **COMODA Keyboard** (`2.1`) — фирменная клавиатура (активируется автоматически).
3. **Wallpaper / Overlay fix** — системный оверлей совместимости рабочего стола.
4. **Settings Mod** — модифицированные настройки ГУ с контролем целостности SHA-256.
5. **AVM Localization & Arrows** — локализация камеры 360° под язык системы + чистые стрелки.
6. **Framework Mod** — устанавливается последним, атомарно с проверкой хеша и авто-откатом при сбое.

---

## Как установить

1. Скачайте [`installer.apk` (v1.6.7)](https://github.com/alexandr-kuz/omoda-installer-app/releases/latest/download/installer.apk) на Android-смартфон и установите APK.
2. Подключите смартфон и ГУ автомобиля к одной **Wi-Fi** сети (или точке доступа телефона) и включите **ADB** на ГУ.
3. Откройте **COMODA Installer**, нажмите **«Найти устройство»** (или введите IP-адрес ГУ вручную).
4. Нажмите **«Установить»**, дождитесь завершения всех шагов и перезагрузите ГУ.

---

## Скриншоты

### Приложение Установщика на телефоне

<div align="center">
  <img src="media/01_installer_phone.jpg" alt="COMODA Installer на Android-смартфоне" width="320" />
</div>

### Интерфейс на экране ГУ (1920×720)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="media/02_widgets_navi.png" alt="Виджеты: Я.Музыка, Визуализатор, Навигатор" /><br />
      <sub><b>Рабочий стол виджетов:</b> Я.Музыка + Визуализатор + Навигатор</sub>
    </td>
    <td align="center" width="50%">
      <img src="media/03_clock_weather.png" alt="Виджеты: Музыка, Flip-часы, Погода" /><br />
      <sub><b>Виджеты:</b> Flip-часы и системная геолокация погоды</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="media/04_split_windows.png" alt="Два окна приложений" /><br />
      <sub><b>Два независимых мини-окна («Окно»)</b> на одном экране</sub>
    </td>
    <td align="center">
      <img src="media/08_home_grid.png" alt="Главная сетка приложений" /><br />
      <sub><b>Главный рабочий стол:</b> быстрый доступ и OEM-функции</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="media/05_settings_system.png" alt="Настройки: Система и RAM Plus" /><br />
      <sub><b>Система:</b> RAM Plus, оптимизация ассистента Chery и OTA</sub>
    </td>
    <td align="center">
      <img src="media/06_settings_sound.png" alt="Настройки: Звук и DSP" /><br />
      <sub><b>Звук:</b> громкость при старте, автозапуск, DSP и лимитер</sub>
    </td>
  </tr>
</table>

<div align="center">
  <img src="media/07_settings_dev.png" alt="Настройки: Разработчик и GNSS/CAN" width="760" /><br />
  <sub><b>Разработчик:</b> диагностика GNSS / CAN-шины, мониторинг CPU/RAM и отладка</sub>
</div>

---

## Лицензия и контрольная сумма

- **Пробный период:** 3 дня бесплатно на реальном ГУ после установки.
- **Полная лицензия:** 1000 ₽ пожизненно (привязка к аппаратному ID головного устройства), оплата и управление — прямо в Установщике / разделе `ID` в лаунчере.
- **Файл дистрибутива:** `installer.apk` (`v1.6.7`, `versionCode 14`, `1 246 812` байт)
- **SHA-256:** `339c2aec89367acf05d508ebc051941629dedeccab09ec0e7763e3edf0241b93`

> **Важно:** Независимый проект для **OMODA C5 / Chery T19C (Android 10, YFVE)**. Установка затрагивает системные файлы — перед началом обязательно сохраните резервную копию штатных компонентов через кнопку в Установщике.
