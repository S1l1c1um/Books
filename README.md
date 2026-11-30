# Book Library

Мобильное приложение на Flutter для поиска книг и управления личной коллекцией. Интерфейс выполнен в стиле Apple Liquid Glass: матовое стекло, размытие и плавные анимации.

## Возможности

- **Поиск книг** через Google Books API.
- **Личная библиотека:** предзагруженная коллекция из 39 прочитанных книг с оценками по 10-балльной шкале.
- **Категории:** художественная литература, наука, бизнес, фэнтези, история.
- **Карточка книги:** рейтинг, описание, количество страниц, дата публикации, ссылка на предпросмотр в Google Books.
- **Избранное** с локальным хранением (SharedPreferences).
- **Фильтры** личной библиотеки: все книги, только избранные, только с оценкой.

## Дизайн

- Контейнеры с эффектом матового стекла и размытием.
- Каскадные анимации списков и hero-переходы.
- Градиентные кнопки и индикаторы категорий.
- Адаптивная вёрстка под разные размеры экранов.
- Переиспользуемые виджеты (`liquid_glass_container`, `book_card`).

## Архитектура

```
lib/
├── main.dart                          # точка входа
├── models/
│   ├── book.dart                      # модель книги, разбор JSON
│   └── read_book.dart                 # книга личной библиотеки с оценкой
├── services/
│   ├── books_api_service.dart         # работа с Google Books API
│   ├── favorites_service.dart         # локальное хранение избранного
│   └── my_library_service.dart        # личная библиотека
├── screens/
│   ├── home_screen.dart               # главный экран, поиск и категории
│   ├── book_details_screen.dart       # подробная информация о книге
│   ├── favorites_screen.dart          # избранное
│   └── my_library_screen.dart         # личная библиотека
└── widgets/
    ├── liquid_glass_container.dart    # виджет «матовое стекло»
    └── book_card.dart                 # карточка книги в списке
```

## Стек

Flutter, Dart, Google Books API, SharedPreferences.

| Пакет | Для чего |
|---|---|
| `http` | запросы к API |
| `shared_preferences` | локальное хранение |
| `cached_network_image` | загрузка и кэширование обложек |
| `google_fonts` | шрифт Inter |
| `flutter_staggered_animations` | анимации списков |
| `shimmer` | индикаторы загрузки |
| `flutter_rating_bar` | отображение оценок |
| `url_launcher` | открытие внешних ссылок |

## Запуск

Нужны Flutter SDK 3.0 или новее и Android Studio или Xcode.

```bash
git clone https://github.com/S1l1c1um/Books.git
cd Books
flutter pub get
flutter run
```

Сборка:

```bash
flutter build apk --release   # Android
flutter build ios --release   # iOS
```

## API

Приложение использует Google Books API: поиск, метаданные книг, обложки, рейтинги и ссылки на предпросмотр. Для базового использования ключ не нужен, но действуют ограничения по числу запросов.

## Скриншот

![Book Library](docs/screenshots/screenshot.png)
