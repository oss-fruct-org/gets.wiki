1. Установить PostgreSQL

1. Склонировать репозиторий с исходным кодом git clone https://github.com/oss-fruct-org/gets.git

1. Разместить каталоги service и web-client не сервере для доступа по протоколу http

1. Создать базу данных используя схему https://github.com/oss-fruct-org/gets/blob/master/db/create_the_tables.sql

1. Создать с таблице users пользователя админа

1. На сайте https://console.developers.google.com создается новый проект и в разделе credentials создается новый client ID для веб приложений (адрес сервиса с окончанием "service/include/GoogleAuth.php").

1. В файле service/include/config.inc указываются адрес сервиса GeTS (GETS_SERVER_URL, UPLOAD_URL), учетные данные пользователя админа (GEO2TAG_USER, GEO2TAG_PASSWORD, GEO2TAG_EMAIL), настройка работы с БД (GEO2TAG_DB_STRING) и параметры работы с Google (GOOGLE_APP_NAME, GOOGLE_CLIENT_ID, GOOGLE_SECRET_ID).

1. В файле web-client/dist/actions/utils/config.inc указывается адрес GeTS сервера

1. В окне браузера открыть веб-клиент

1. Выполнить авторизацию пользователя
