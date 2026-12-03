# LocalDream-Enhanced — карта репозитория

Локальная генерация изображений на Android. Карта охватывает основные точки входа ветки `master`.

## Где искать по задаче

| Задача | С чего начать |
|---|---|
| Движок генерации | [DitEngine.kt](app/src/main/java/io/github/xororz/localdream/data/DitEngine.kt) → [DitEngine.cpp](app/src/main/cpp/dit/DitEngine.cpp) |
| Хранение моделей | [ModelStorage.kt](app/src/main/java/io/github/xororz/localdream/data/ModelStorage.kt) → [ModelStorageTest.kt](app/src/test/java/io/github/xororz/localdream/ModelStorageTest.kt) |
| Интерфейс и проверка рисования | [MainActivity.kt](app/src/main/java/io/github/xororz/localdream/MainActivity.kt) → [DrawingRegressionTest.kt](app/src/androidTest/java/io/github/xororz/localdream/ui/screens/DrawingRegressionTest.kt) |

## Дерево ключевых файлов

- [app/src/](app/src)
  - [androidTest/java/io/github/xororz/localdream/ui/screens/DrawingRegressionTest.kt](app/src/androidTest/java/io/github/xororz/localdream/ui/screens/DrawingRegressionTest.kt)
  - [main/](app/src/main)
    - [cpp/dit/DitEngine.cpp](app/src/main/cpp/dit/DitEngine.cpp)
    - [java/io/github/xororz/localdream/](app/src/main/java/io/github/xororz/localdream)
      - [data/](app/src/main/java/io/github/xororz/localdream/data)
        - [DitEngine.kt](app/src/main/java/io/github/xororz/localdream/data/DitEngine.kt)
        - [ModelStorage.kt](app/src/main/java/io/github/xororz/localdream/data/ModelStorage.kt)
      - [MainActivity.kt](app/src/main/java/io/github/xororz/localdream/MainActivity.kt)
  - [test/java/io/github/xororz/localdream/ModelStorageTest.kt](app/src/test/java/io/github/xororz/localdream/ModelStorageTest.kt)
- [README.md](README.md)

## Как продолжить работу

Чтобы посмотреть остальные отслеживаемые файлы выбранной части проекта, выполните из корня:

```sh
git ls-files -- app/src/main/java/io/github/xororz/localdream/data
```

Структура сверена с коммитом `db162df4d9bb`. При продолжении в другой ревизии проверьте, какие пути добавились, исчезли или переехали:

```sh
git diff --name-status --diff-filter=ADR -M db162df4d9bb HEAD
```

При переносе указанного файла или появлении нового основного модуля обновите его маршрут в этой карте вместе с изменением.
