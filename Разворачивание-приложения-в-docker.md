1. Необходимо скачать и установить сам docker:

- [WIN](https://desktop.docker.com/win/stable/Docker%20Desktop%20Installer.exe) 
- [MacOS](https://desktop.docker.com/mac/stable/Docker.dmg) 

# *Важно*:
Второй и третий пункт актуален только в закрытой сети, если деплой происходит на ПК с доступом в интернет, то мы пропускаем 2 и 3 пункт, а пишем сразу:
- `docker pull postgres:9.6`
- `docker pull bellsoft/liberica-openjdk-alpine:11.0.8-10`

2. Скачиваем два образа из dockerhub

3. Запускаем докер, в терминале переходим в папку куда скачали эти два образа и пишем:

- `docker load -i .\liberica-openjdk-alpine.tar.gz`
- `docker load -i .\pstgres9.6.tar.gz`


# *Важно*:
Необходимо включить данный пункт.

![](https://sun1-91.userapi.com/impg/TKw3GjsR1_rtIwGv-AcvevaKQ4-UTpZWQ4pbkw/qX2CtxrqEAY.jpg?size=1244x724&quality=96&sign=7a8c55a005fc611ddf61ff9624eebf8a&type=album)

4. Следующим шагом клонируем проект с ГЛ `git clone http://address.com/users/project.git`
5. Переходим в папку с проектом `cd */project/`
6. Выбираем нужную нам ветку `git checkout <branch>`
7. Выполняем таску `./gradlew buildDockerImage` (все зависимости от fatJar уже есть)
8. Запускаем контейнер с образом нашего приложения и БД `docker-compose up` - важно находиться в папке с проектом !

P.S. возможно будет косяк, что приложение стартует раньше БД и не будет работать, тогда необходимо перезапустить только контейнер с приложением `docker restart project_web_1`
