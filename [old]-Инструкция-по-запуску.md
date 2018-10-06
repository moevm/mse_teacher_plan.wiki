1. Установить mongoDB в C:\Program Files\MongoDB
2. Установить Robo 3t
3. Создать папки data\db в каталоге C:\
4. Запустить mongod.exe из C:\Program Files\MongoDB
5. Запустить Robo 3t
6. В mongod.exe прописать: db.createUser( { user: "python", pwd: "python", roles: [ { role: "readWrite", db: "moevm" } ] } )
7. В Robo 3t законнектиться к серверу. Настройки аутентификации: Database = moevm, User Name = python, password = python
8. Закрыть mongod, robo 3t
9. Создать ярлык для mongod с параметром --auth
10. Взять путь для manage.py в проекте, и для него в cmd-консоли прописать: путь\manage.py createsuperuser
11. В появившемся окне ввести следующие данные: username: admin, email: , password: admin, again password: admin
12. Запустить проект по адресу: http://127.0.0.1:8000/admin и ввести логин и пароль из пред. шага
13. Создать в новом окне юзера
