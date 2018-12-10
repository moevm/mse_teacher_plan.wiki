DEV-сервер, встроенный в Flask, непригоден для выпуска приложения. DEV-север негибкий, низкопроизводительный и заточен скорее под debug, чем под эффективную работу с приложением. <br>
Чтобы запускать Flask-приложения в Production Enviroment, можно использовать, например, [uWSGI](https://uwsgi-docs.readthedocs.io/en/latest/)

### Конфигурация uWSGI
В конфигурации данного проекта указаны следующие параметры:
* chdir - рабочая директория
* logto - файл с логом
* `callable` - имя вызываемого модуля
* `wsgi-file` - файл, содержащий приложение
* virtualenv = %(base)/venv/
* master = true
* processes = 5
* threads = 2
* #protocol = http
* socket = :5000
* stats = 127.0.0.1:9191
* vacuum = true