# GeoSocial

GeoSocial — учебное Android-приложение с картой мест и отзывами. Пользователь отмечает точку на карте, добавляет название и описание. Другие пользователи могут найти это место поблизости, поставить оценку и рассказать о нём в общей ленте.

[Android-приложение](geosocial/android/) · [Сервер](geosocial/server/) · [Курсовая работа (PDF)](Курсовая%20работа_АлимхановДР_ИКБО-64-23.pdf)

## Как пользоваться

- **Найти место.** На карте можно искать по названию. Когда доступны координаты пользователя, приложение запрашивает места в радиусе 10 км, а сервер сортирует их по расстоянию.
- **Добавить точку.** Долгое нажатие на карту открывает форму создания места. Положение маркера можно уточнить, затем указать название, категорию, описание и при желании адрес.
- **Оставить отзыв.** В карточке места можно прочитать отзывы, написать свой и выбрать оценку от 1 до 5. Свежие публикации появляются в общей ленте, откуда можно перейти к месту.
- **Управлять профилем.** После регистрации по электронной почте пользователь может изменить отображаемое имя, заполнить раздел «О себе» и посмотреть свои места.

## Как устроен проект

Обе части написаны на Kotlin. Android-клиент получает ID-токен при входе через Firebase Authentication и передаёт его в REST API. Сервер проверяет токен через Firebase Admin SDK и связывает пользователя с профилем в PostgreSQL. В этой же базе хранятся места и отзывы.

| Компонент | Реализация |
| --- | --- |
| [Android-клиент](geosocial/android/app/src/main/java/com/example/geosocial/) | Экраны на Jetpack Compose, карта на Google Maps Compose. ViewModel управляют состоянием экранов, Retrofit и OkHttp выполняют запросы, Hilt связывает зависимости. Код разделён на `presentation`, `domain` и `data`. |
| [REST API](geosocial/server/src/main/kotlin/com/example/geosocial/routes/) | Ktor 3 обслуживает запросы к профилям, местам, отзывам и ленте. По координатам и радиусу сервер вычисляет расстояние до мест. |
| [База данных](geosocial/server/src/main/resources/db/schema.sql) | PostgreSQL 16 и Exposed. У каждого места есть автор, а каждый отзыв связан и с автором, и с местом. Таблицы создаются при запуске сервера. |

## Локальный запуск

Для сервера понадобятся JDK 17, Gradle и Docker Compose. В репозитории два самостоятельных Gradle-проекта. Команды ниже рассчитаны на запуск из корня репозитория в PowerShell.

### 1. Поднять базу и запустить сервер

В текущей версии для компиляции требуется добавить строку `import org.jetbrains.exposed.sql.SqlExpressionBuilder.eq` в список импортов [PostRepository.kt](geosocial/server/src/main/kotlin/com/example/geosocial/data/PostRepository.kt). С этим импортом команда `gradle compileKotlin` проходит на JDK 17 и Gradle 8.14.

```powershell
cd geosocial/server
docker compose up -d
```

Для входа из Android-приложения укажите путь к JSON-ключу сервисного аккаунта вашего проекта Firebase. Файл ключа храните вне репозитория. Следующие команды выполняются в том же терминале.

```powershell
$env:FIREBASE_SERVICE_ACCOUNT = 'C:\keys\geosocial-service-account.json'
$env:AUTH_DEV_MODE = 'false'
gradle run
```

Для локальной проверки API предусмотрен отдельный режим разработки, который задаётся переменной `AUTH_DEV_MODE`. Порт сервера по умолчанию — `8080`, порт PostgreSQL — `5432`. Их конфигурация описана в [application.conf](geosocial/server/src/main/resources/application.conf) и [docker-compose.yml](geosocial/server/docker-compose.yml).

В другом терминале проверьте доступность API. Ожидаемый ответ — `{"message":"ok"}`.

```powershell
Invoke-RestMethod http://localhost:8080/api/health
```

### 2. Запустить Android-клиент

1. Откройте `geosocial/android` в Android Studio. Для сборки нужен Android SDK 35, для запуска — устройство или эмулятор с Android 7.0 (API 24) или новее.
2. В том же проекте Firebase зарегистрируйте Android-приложение `com.example.geosocial` и включите вход **Email/Password**. Поместите скачанный `google-services.json` в `geosocial/android/app/`.
3. Включите **Maps SDK for Android** для своего проекта Google Cloud. Добавьте строку `MAPS_API_KEY=ваш_ключ` в `geosocial/android/local.properties`, сохранив существующий `sdk.dir`.
4. Синхронизируйте Gradle и запустите модуль `app`. Эмулятор обращается к серверу на компьютере по адресу `http://10.0.2.2:8080/`. Для физического устройства в той же сети укажите в `BASE_URL` локальный IP компьютера и пересоберите приложение. [Конфигурация Android-клиента](geosocial/android/app/build.gradle.kts)

## Основные маршруты API

Пути в таблице указаны относительно `/api`. При работе с Firebase передавайте `Authorization: Bearer <Firebase ID token>`. Проверка доступности `GET /api/health` открыта без авторизации.

| Действие | Метод и путь |
| --- | --- |
| Синхронизировать профиль после входа | `POST /auth/sync` |
| Получить или изменить свой профиль | `GET /users/me`, `PATCH /users/me` |
| Получить профиль, места или отзывы пользователя | `GET /users/{id}`, `GET /users/{id}/places`, `GET /users/{id}/posts` |
| Найти места в радиусе 5 км | `GET /places?lat=55.75&lon=37.61&radius=5` |
| Добавить место, открыть карточку или удалить своё место | `POST /places`, `GET /places/{id}`, `DELETE /places/{id}` |
| Прочитать или добавить отзыв о месте | `GET /places/{id}/posts`, `POST /places/{id}/posts` |
| Прочитать общую ленту или удалить свой отзыв | `GET /feed`, `DELETE /posts/{id}` |
