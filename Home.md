# Мобильное приложение Выставка-онлайн

Мобильное приложение для посетителей содержит необходимую информацию о мероприятии: описание программы и демонстрационных показов, фотографии и описание выставочных образцов, каталог участников, новости, видео и многое другое. Приложение позволяет посетителям обмениваться контактными данными, получать открытые данные о компаниях. Отдельное внимание уделено оффлайн-работе приложения без сети интернет с поддержкой синхронизации данных при изменениях. Для этого используется механизм версионирования изменений базы данных, что позволяет мобильным приложениям загружать только изменения с момента последнего соединения.

Основные функции:

- события и их описание
- каталог организаций
- карта / схема выставки
- представители и контактные данные
- выставочные образцы
- категории / тематические разделы выставки
- новости (RSS)
- медиа-галереия (фото, видео)
- интеграция с календарем
- поиск организаций
- сохранение и отправка фотографий и файлов
- оффлайн БД (синхронизация с сервером)
- кеширование изображений

Мобильные приложения, разработанные на базе данного проекта:
- Армия-2015
- [Армия-2016](https://play.google.com/store/apps/details?id=ru.gkpromtech.parkpatriot)

## Скриншоты

<p align="center">
  <img src="https://github.com/gkpromtech/exhibition-android/blob/master/screenshots/Screenshot2.png" width="200"/>
  <img src="https://github.com/gkpromtech/exhibition-android/blob/master/screenshots/Screenshot1.png" width="200"/>
  <img src="https://github.com/gkpromtech/exhibition-android/blob/master/screenshots/Screenshot4.png" width="200"/>
  <img src="https://github.com/gkpromtech/exhibition-android/blob/master/screenshots/Screenshot3.png" width="400"/>
  <img src="https://github.com/gkpromtech/exhibition-android/blob/master/screenshots/Screenshot5.png" width="400"/>
</p>

## Инструментарий / SDK

- Android Studio 1.5+
- minSdkVersion 16

## Используемые библиотеки

- appcompat-v7
- support-v13
- [horizontallistview](https://github.com/sephiroth74/HorizontalVariableListView)
- [TileView 2.2.5](https://github.com/moagrius/TileView)

## Использование

### Шаг 1

Для полноценной работы приложения необходим сервер, предоставляющий данные для мобильного приложения.
Можно использовать собственный сервер или проект [Сервер Выставки-онлайн](https://github.com/gkpromtech/exhibition-server).

### Шаг 2

Необходимо загрузить исходные тексты проекта и изменить UI-тему приложения. Для этого необходимо изменить ресурсы приложения.

Стили (```styles.xml```):

- actionBarStyle
- colorPrimary
- colorPrimaryDark
- windowBackground
- textAppearanceSmall
- textAppearanceMedium
- textAppearanceLarge
- buttonStyle
- imageButtonStyle
- listViewStyle

Цвета (```color.xml```):

- Exhibition.Primary
- Exhibition.Secondary
- Exhibition.Background
- ListViewOddRow

Пиктограмма:

- minimap

### Шаг 3

Необходимо изменить URL сервера, а также локальный каталог приложения.

Для этого в файле ```SharedData.java``` необходимо изменить значение следующих переменных:

- SERVER_URL - базовый URL сервера
- REST_SERVER_URL - URL REST-сервера
- EXTERNAL_DIR - локальный каталог для кеша изображений, файлов

### Шаг 4 (необязательно)

Необходимо подготовить/изменить оффлайн БД для мобильного приложения. Это необходимо, если предполагается публиковать приложение с предустановленной БД. Для этого необходимо запустить скрипт из каталога ```android/app/tools```.

> ./gen_db_sqlite

Скрипт выполняет обращение к REST-серверу и получает все данные, доступные на этот момент.
Параметры доступа к серверу устанавливаются ключем ```key=<host>:<port>/path```). При необходимости, нужно изменить значение ключа для доступа к собственному серверу.

### Шаг 5

Приложение использует службу Google Analytics для сбора статистической информации. Для работы используется соответствующий ключ, установленный в файле ```SharedData.java```.

>GOOGLE_ANALYTICS_TRACKING_ID = "UA-XXXXXXXX";
