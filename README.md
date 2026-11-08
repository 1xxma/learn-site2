# LEARN — онлайн-репетиторы

Учебный веб-проект **ВВФ МТУСИ**: спокойные онлайн-уроки по школьным предметам, запись к репетитору и личный кабинет.

🌐 **Сайт:** [https://1xxma.github.io/learn-site2/](https://1xxma.github.io/learn-site2/)

---

## Возможности

- Каталог предметов и классов с поиском репетитора  
- Страницы репетиторов, расписание и запись на урок  
- Регистрация / вход, личный кабинет и «Мои записи»  
- Избранные репетиторы  
- Отзывы с фильтрами по предметам  
- Страницы «О нас», «Контакты», политика и согласие  
- PWA: можно добавить на экран телефона  

---

## Стек

- HTML, CSS, JavaScript  
- `localStorage` — аккаунты, записи и избранное  
- Service Worker + Web App Manifest — PWA  

Бэкенд-сервер не используется: данные хранятся в браузере пользователя.

---

## Структура

```text
learn-site2/
├── index.html          # Главная
├── subjects.html       # Предметы и поиск
├── reviews.html        # Отзывы
├── about.html          # О проекте
├── contacts.html       # Контакты и форма вопроса
├── login.html / register.html
├── profile.html        # Личный кабинет
├── schedule.html       # Запись на урок
├── tutor*.html         # Страницы репетиторов
├── privacy.html        # Политика и согласие
├── auth.js             # Авторизация, записи, избранное, PWA
├── style.css
├── sw.js / manifest.webmanifest / icons/
└── offline.html
```

---

## Команда

| Роль | Участник |
|------|----------|
| Lead Dev | Ошарина |
| UI/UX | Суслова |
| Backend / DevOps | Бульдина |

---

## Контакты проекта

- Почта: `learn.vvf.mtuci@gmail.com`  
- Telegram-канал: [@learn_vvf](https://t.me/learn_vvf)  
- Telegram-чат: [@learn_vvf_chat](https://t.me/learn_vvf_chat)  

---

С любовью, проект **ВВФ МТУСИ**
