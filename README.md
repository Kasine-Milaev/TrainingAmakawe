# Training Pro Amakawe 🎓

Современная платформа для обучения и тестирования сотрудников с веб-порталом, статистикой, сертификатами и чат-поддержкой.

![Preview](https://via.placeholder.com/800x400/00b4d8/ffffff?text=Training+Pro+Amakawe)

## ✨ Возможности

- 📚 Прохождение тестов с автоматической проверкой
- 📊 Визуализация прогресса (графики, диаграммы)
- 🏆 Генерация сертификатов в формате PDF
- 🏅 Система достижений и наград
- 💬 Чат с поддержкой (бот + опционально DeepSeek AI)
- 👥 Админ-панель для управления пользователями и экспорта отчётов
- 🌙 Тёмная/светлая тема с сохранением предпочтений
- 📱 Адаптивный дизайн для всех устройств

## 🚀 Быстрый запуск

### Требования
- .NET Framework 4.7.2 или выше
- Visual Studio 2019/2022 (или MSBuild)
- Браузер: Chrome 90+, Firefox 88+, Edge 90+

### Установка и запуск

Соберите проект: Ctrl+Shift+B или Build → Build Solution
Запустите: F5 или Debug → Start Debugging
Откройте в браузере: http://localhost:8080
Первый вход
Используйте логин/пароль, созданные через десктоп-приложение
Или добавьте тестового пользователя в users.json вручную
Данные админа:
Логин: admin
Пароль: admin123

## 📁 Структура проекта
TrainingProAmakawe/
├── 📄 TrainingProAmakawe.sln          # Решение Visual Studio
├──  TrainingProAmakawe/             # Основной проект
│   ├── 📄 WebServer.cs                # Веб-сервер и API
│   ├── 📄 JsonDatabase.cs             # Работа с данными
│   ├── 📄 ExcelExporter.cs            # Экспорт в Excel
│   ├── 📄 AchievementSystem.cs        # Система достижений
│   ├── 📄 CertificateGenerator.cs     # Генерация PDF
│   ├── 📄 EmailHelper.cs              # Отправка email
│   └── 📄 Models/                     # Классы данных (User, TestResult...)
├── 📁 WebPortal/                      # Веб-интерфейс
│   ├── 📄 index.html                  # Страница входа
│   ├── 📄 dashboard.html              # Личный кабинет
│   ├── 📄 certificates.html           # Сертификаты
│   ├── 📄 achievements.html           # Достижения
│   ├── 📁 css/
│   │   └── 📄 style.css              # Стили с анимациями
│   └── 📁 js/
│       └── 📄 charts.js              # Функции для графиков
├──  avatars/                        # Аватары пользователей
├── 📄 users.json                      # База пользователей
├── 📄 tests.json                      # Тесты и вопросы
├──  results.json                    # Результаты тестов
├── 📄 LICENSE                         # Лицензия MIT
└──  README.md                       # Этот файл

## 📄 Лицензия
Проект распространяется под лицензией MIT.
© 2026 ООО «Амакавэ». Все права защищены.

## 📬 Контакты
💬 Чат поддержки: доступен в веб-портале
📧 Email: support@amakawe.ru

**Клонируйте репозиторий:**
```bash


git clone https://github.com/ваш-юзернейм/TrainingProAmakawe.git
cd TrainingProAmakawe
