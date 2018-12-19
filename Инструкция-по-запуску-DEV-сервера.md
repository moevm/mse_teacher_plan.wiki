Инструкция по установке:
1. Установить интерпретатор Python >= 3.6<br>
Для Windows: скачать последнюю версию по [ссылке](https://www.python.org/downloads), загрузить Windows Installer нужной разрядности. При установке стоит поставить галочку в Add contents to PATH​<br>
Для Linux: в режиме суперпользователя `apt-get install python`​<br>
В некоторых дистрибутивах Linux в репозиториях лежит старая версия Python 3, не поддерживающая новые синтаксические конструкции. Может потребоваться собрать Python из исходников ([инструкция](https://docs.python.org/3/using/unix.html))<br>
Если уже установлена другая версия интерпретатора, здесь и далее нужно заменить python на python3 (или на другое название, используемое в системе)<br>
2. Скачать mongoDB Server >=3.2 <br>
[Для Windows](https://www.mongodb.com/download-center/community) <br>
[Для Linux](https://docs.mongodb.com/manual/administration/install-on-linux)
3. Загрузить проект <br>
`git clone https://github.com/moevm/mse_teacher_plan.git`
Для дистрибутивов на основе Debian (Ubuntu, Linux Mint etc) написан скрипт `install.sh`, выполяющий действия 4-10 и проверяющий корректность установки
4. (Настоятельно рекомендуется) создать Virtual Enviroment доступными средствами<br>
   * Через virtualenv-wrapper:<br>
Для Windows:`pip install virtualenv-wrapper-win​`<br>
Для Linux: `pip install virtualenvwrapper` <br>
`mkvirtualenv mse_teacher_plan_env`<br>
`workon mse_teacher_plan_env` – при повторном заходе в проект<br>
   * Через virtualenv:<br>
`pip install virtualenv`<br>
`virtualenv venv` <br>
Запустить подходящий activate-скрипт в `./mse_teacher_plan_env/bin/`<br>
5. Установить Node.JS и bower <br>
[Для Windows](https://nodejs.org/en/download/) <br>
Для Linux - в режиме суперпользователя: `apt-get install nodejs`<br>
Установка bower: <br>
`npm install -g bower` <br>
6. Установить зависимости. Для этого: <br>
запустить `python3 setup.py install` <br>
После чего запустить `bower install` <br>
Некоторые проблемы этапа:
   * Иногда pip вместо 'Flask' ищет пакет 'flask', который не может установить по объективным причинам. В этом случае стоит отдельно прописать `pip install Flask`. Периодически после такого требуется вручную установить зависимости Flask - актуальный список будет в логе установки<br>
   * На текущий момент возникают проблемы с пакетом pyzmq. Флаг `--ingore-installed pyzmq` может помочь решить проблему<br>
   * pip недавно получил обновление, из-за которого на некоторых системах выходит ошибка вроде `cannot import name 'main'`. Причин может быть множество, но наиболее частую в последнее время можно обойти, запуская pip так: `python -m pip ...`
7. Установить wkhtmltopdf <br>
Для Linux - в режиме суперпользователя `apt-get install wkhtmltopdf`<br>
Для дистрибутивов на основе Debian также запустить скрипт `wkhtmltox.sh`, лежащий в корне проекта<br>
[Для Windows](https://wkhtmltopdf.org/downloads.html)
8. Запустить сервер mongod <br>
Для Windows запустить `mongod.exe` <br>
Для Linux в режиме суперпользователя: <br>
`systemctl start mongod`
9. Создать БД и пользователя. Для этого: запустить консоль mongo <br>
Для Windows запустить mongo.exe <br>
Для Linux - mongo <br>
В консоли mongo выполнить команды: <br>
`use moevm_flask` <br>
`db.createUser( { user: "python", pwd: "python", roles: [ { role: "readWrite", db: "moevm" } ] } )`
10. Импортировать модели и отчёты. Для этого (после выхода из консоли mongo) выполнить команды <br>
`mongoimport --db moevm_flask --collection Models --file models.json` <br>
`mongoimport --db moevm_flask --collection Reports --file reports.json`<br>
mongoimport поставляется вместе с сервером. Для Windows положить папку сервера в PATH или использовать абсолютный путь для models.json
11. Запуск приложения: <br>
Установить параметры запуска:​<br>
Для Windows (cmd): `set FLASK_APP=main.py`<br>
Для Linux: `export FLASK_APP=main.py​`<br>
`python –m flask run`<br>
Приложение будет доступно по адресу, выведенному в консоль

## 