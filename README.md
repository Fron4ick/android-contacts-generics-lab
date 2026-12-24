# Android Contacts — Generics Lab

Учебный проект по рефакторингу экрана «Контакты» с использованием обобщённых компонентов Jetpack Compose.

## Что сделано

- `CountryCodeBottomSheet` переписан через общий `CommonBottomSheet<CountryCode>`.
- `MessengersBottomSheet` переписан через общий `CommonBottomSheet<MessagingApp>`.
- Для обоих листов сохранён множественный выбор: состояние хранится в `Set`, а `CommonBottomSheet` обновляет его через `onItemsSelected`.
- Удалены дублирующиеся `ModalBottomSheet`, `LazyColumn`, `Surface`, обработчики выбора и лишние импорты.
- `SortBottomSheet` и `CommonBottomSheet` оставлены без изменений и используются как референс.

## Проверка

- `:app:assembleDebug` — сборка проходит успешно.
- Изменённые файлы:
  - `app/src/main/java/ru/yandex/practicum/contacts/presentation/country/CountryCodeBottomSheet.kt`
  - `app/src/main/java/ru/yandex/practicum/contacts/presentation/messengers/MessengersBottomSheet.kt`
- В обоих листах сохранены: закрытие по `onDismissRequest`, выбор нескольких опций, передача выбранного множества наружу.

## Сборка

```bash
./gradlew :app:assembleDebug
```

Требования: JDK 21 и Android SDK 35.
