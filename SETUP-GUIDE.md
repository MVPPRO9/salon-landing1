# 📦 Комплект передачи для покупателя

## Что входит в покупку

Вы получаете полностью готовый к использованию сайт со всеми файлами и документацией.

---

## 📁 Структура файлов

```
salon-landing/
├── index.html          # Главный HTML-файл
├── styles.css          # Все стили сайта
├── script.js           # JavaScript функционал
├── README.md           # Основная документация
└── SETUP-GUIDE.md      # Это руководство по установке
```

---

## 🚀 Быстрый старт (5 минут)

### Вариант 1: Локальный запуск (для теста)

1. Распакуйте архив в любую папку
2. Откройте файл `index.html` в браузере
3. Готово! Сайт работает

### Вариант 2: Размещение в интернете

#### На бесплатном хостинге (GitHub Pages):

1. Создайте аккаунт на **github.com**
2. Создайте новый репозиторий (New Repository)
3. Загрузите все файлы через веб-интерфейс
4. Settings → Pages → Source: main branch → Save
5. Ваш сайт будет доступен по адресу: `username.github.io/repository-name`

#### На платном хостинге:

1. Купите хостинг и домен (рекомендую: Timeweb, Beget)
2. Загрузите файлы через FTP или панель управления
3. Убедитесь, что `index.html` находится в корневой папке
4. Откройте ваш домен в браузере

---

## ⚙️ Настройка под ваш бизнес

### 1. Изменение названия и контактов

Откройте `index.html` в текстовом редакторе (Notepad++, VS Code, Sublime Text)

**Найдите и замените:**

```html
<!-- Название салона -->
<div class="nav-brand">Элегант</div>
Замените на: <div class="nav-brand">Ваше название</div>

<!-- Заголовок -->
<h1 class="hero-title">Преобразим ваш образ</h1>
Замените на свой текст

<!-- Адрес -->
<p>г. Москва, ул. Примерная, д. 123</p>
Замените на ваш адрес

<!-- Телефон -->
<p>+7 (495) 123-45-67</p>
Замените на ваш телефон

<!-- Email -->
<p>info@elegant-salon.ru</p>
Замените на ваш email

<!-- Режим работы -->
<p>Пн-Вс: 09:00 - 21:00</p>
Замените на ваш график
```

### 2. Изменение цветовой схемы

Откройте `styles.css` и найдите переменные в начале файла:

```css
:root {
    --primary: #8B5CF6;      /* Основной цвет */
    --secondary: #EC4899;    /* Дополнительный цвет */
    --accent: #F59E0B;       /* Акцентный цвет */
}
```

**Готовые палитры для разных бизнесов:**

**Салон красоты (розово-фиолетовый):**
```css
--primary: #EC4899;
--secondary: #F472B6;
--accent: #FCD34D;
```

**Фитнес-клуб (зелёный):**
```css
--primary: #10B981;
--secondary: #34D399;
--accent: #FCD34D;
```

**Премиум-салон (золотой):**
```css
--primary: #D4AF37;
--secondary: #000000;
--accent: #FFFFFF;
```

**Кафе/Ресторан (тёплый):**
```css
--primary: #F59E0B;
--secondary: #EF4444;
--accent: #DC2626;
```

### 3. Редактирование услуг

В `index.html` найдите секцию `<section id="services">`:

```html
<div class="service-card">
    <h3>Парикмахерские услуги</h3>  <!-- Название услуги -->
    <p>Описание услуги...</p>        <!-- Описание -->
    <span class="service-price">от 1 500 ₽</span>  <!-- Цена -->
</div>
```

Измените на свои услуги. Можно добавить или удалить карточки, скопировав/удалив блок `<div class="service-card">...</div>`.

### 4. Добавление реальных фотографий

#### Шаг 1: Подготовьте изображения
- Оптимизируйте фото (рекомендую: tinypng.com)
- Создайте папку `images/` рядом с `index.html`
- Поместите туда ваши фото

#### Шаг 2: Вставьте в галерею

Замените градиентные фоны на реальные фото:

**Было:**
```html
<div class="gallery-item" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);">
```

**Стало:**
```html
<div class="gallery-item" style="background-image: url('images/work1.jpg'); background-size: cover; background-position: center;">
```

#### Шаг 3: Фон Hero-секции

В `styles.css` найдите `.hero` и добавьте изображение:

```css
.hero {
    background: linear-gradient(rgba(139, 92, 246, 0.8), rgba(236, 72, 153, 0.8)),
                url('images/hero-background.jpg') center/cover;
}
```

### 5. Подключение карты (Яндекс.Карты)

1. Перейдите на **https://yandex.ru/map-constructor/**
2. Введите ваш адрес
3. Настройте карту (масштаб, метка)
4. Нажмите "Получить код" → Скопируйте HTML-код
5. В `index.html` найдите `.map-placeholder` и замените на скопированный код

### 6. Настройка формы записи

**Вариант A: Отправка на email**

Добавьте в тег `<form>`:
```html
<form class="booking-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

Получите форму на **formspree.io** (бесплатно до 50 заявок/мес)

**Вариант B: Telegram-уведомления**

В `script.js` замените обработчик формы на отправку в Telegram:

```javascript
const TELEGRAM_BOT_TOKEN = 'ваш_токен_бота';
const TELEGRAM_CHAT_ID = 'ваш_chat_id';

fetch(`https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage`, {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({
        chat_id: TELEGRAM_CHAT_ID,
        text: `Новая заявка!\nИмя: ${data.name}\nТелефон: ${data.phone}\nУслуга: ${data.service}`
    })
});
```

---

## 🎨 Дополнительные настройки

### Изменение шрифтов

В `styles.css`:

```css
:root {
    --font-primary: 'Montserrat', sans-serif;  /* Основной шрифт */
    --font-heading: 'Playfair Display', serif; /* Заголовки */
}
```

Подключите шрифты из Google Fonts в `<head>` файла `index.html`:

```html
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
```

### Добавление логотипа

1. Поместите файл логотипа в папку `images/logo.png`
2. В `index.html` замените текстовое название на изображение:

```html
<!-- Было -->
<div class="nav-brand">Элегант</div>

<!-- Стало -->
<div class="nav-brand">
    <img src="images/logo.png" alt="Логотип" style="height: 40px;">
</div>
```

### Добавление иконок соцсетей

В футере замените ссылки на ваши соцсети:

```html
<li><a href="https://instagram.com/ваш_аккаунт">Instagram</a></li>
<li><a href="https://vk.com/ваша_группа">VKontakte</a></li>
<li><a href="https://t.me/ваш_канал">Telegram</a></li>
```

---

## 📱 Проверка адаптивности

После настройки проверьте сайт на разных устройствах:

1. Откройте сайт в Chrome
2. Нажмите F12 (DevTools)
3. Нажмите Ctrl+Shift+M (режим устройства)
4. Выберите разные устройства: iPhone, iPad, Desktop
5. Убедитесь, что всё отображается корректно

---

## 🔍 SEO-оптимизация

### Обязательно заполните:

В `<head>` файла `index.html`:

```html
<!-- Заголовок страницы -->
<title>Салон красоты "Элегант" - Москва | Запись онлайн</title>

<!-- Описание -->
<meta name="description" content="Салон красоты премиум-класса в Москве. Стрижки, окрашивание, маникюр, косметология. ☎ +7 (495) 123-45-67">

<!-- Ключевые слова -->
<meta name="keywords" content="салон красоты москва, парикмахерская, маникюр, педикюр">
```

### Для соцсетей (Open Graph):

```html
<meta property="og:title" content="Салон красоты Элегант">
<meta property="og:description" content="Профессиональный уход за собой">
<meta property="og:image" content="images/preview.jpg">
<meta property="og:url" content="https://ваш-домен.ru">
```

---

## ⚠️ Частые проблемы и решения

### Проблема: Сайт не открывается

**Решение:**
- Убедитесь, что файл называется `index.html` (с маленькой буквы)
- Проверьте, что все файлы (html, css, js) в одной папке
- Откройте файл через браузер: Правая кнопка → Открыть с помощью → Chrome

### Проблема: Стили не применяются

**Решение:**
- Проверьте путь к CSS в `index.html`: `<link rel="stylesheet" href="styles.css">`
- Убедитесь, что `styles.css` в той же папке
- Очистите кэш браузера: Ctrl+Shift+R

### Проблема: JavaScript не работает

**Решение:**
- Проверьте путь к JS в конце `index.html`: `<script src="script.js"></script>`
- Откройте консоль (F12) и проверьте ошибки
- Убедитесь, что `script.js` в той же папке

### Проблема: Изображения не отображаются

**Решение:**
- Проверьте правильность путей: `url('images/photo.jpg')`
- Убедитесь, что папка `images/` существует
- Проверьте расширения файлов (.jpg, .png, .webp)

---

## 📊 Аналитика

### Google Analytics

1. Создайте счётчик на **analytics.google.com**
2. Скопируйте код отслеживания
3. Вставьте в `<head>` файла `index.html` перед `</head>`

### Яндекс.Метрика

1. Создайте счётчик на **metrika.yandex.ru**
2. Скопируйте код
3. Вставьте в `<head>` файла `index.html`

---

## 🛠️ Рекомендуемые инструменты

**Редакторы кода:**
- VS Code (бесплатно) - code.visualstudio.com
- Sublime Text - sublimetext.com
- Notepad++ (Windows) - notepad-plus-plus.org

**Оптимизация изображений:**
- TinyPNG - tinypng.com
- Squoosh - squoosh.app

**Тестирование:**
- Google PageSpeed - pagespeed.web.dev
- Mobile-Friendly Test - search.google.com/test/mobile-friendly

---

## 💡 Идеи для улучшения

- Добавьте раздел "Цены" с подробным прайс-листом
- Создайте галерею "До/После"
- Добавьте раздел "Наши мастера" с фото
- Интегрируйте онлайн-оплату (ЮKassa, Stripe)
- Подключите чат-бот (Jivo, Carrot quest)
- Добавьте систему онлайн-записи (Yclients)

---

## 📞 Техподдержка

**Если нужна помощь:**
- Опишите проблему подробно
- Приложите скриншот ошибки
- Укажите браузер и устройство

**Поддержка включена:** 7 дней после покупки

---

## ✅ Чек-лист запуска

- [ ] Заменил название салона
- [ ] Изменил контакты (телефон, email, адрес)
- [ ] Настроил цвета под бренд
- [ ] Отредактировал услуги и цены
- [ ] Добавил реальные фотографии
- [ ] Подключил карту
- [ ] Настроил форму записи
- [ ] Заполнил SEO-теги
- [ ] Проверил на мобильных устройствах
- [ ] Загрузил на хостинг
- [ ] Подключил аналитику

---

**Готово! Ваш сайт готов к запуску! 🚀**

Если возникнут вопросы - пишите, помогу!

Создано с помощью Claude Code
Дата: 27.11.2026