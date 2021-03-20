Примеры приведены для ОС семейства `Debian/Ubuntu`.

1. Скачать на целевую машину [архив с Gradle](http://sv-noda.risde.ru:8011/repository/file-store/dev/java/gradle/gradle-4.3.1-all.zip) `wget http://sv-noda.risde.ru:8011/repository/file-store/dev/java/gradle/gradle-4.3.1-all.zip`;
2. Создать рабочую папку инструментария `sudo mkdir /usr/lib/gradle/`;
3. Распаковать архив в созданную папку `sudo unzip -oqq gradle-4.3.1-all.zip -d /usr/lib/gradle/`;
4. Добавить переменные окружения `sudo nano /etc/profile.d/gradlenv.sh`:

```shell
 export PATH=$PATH:/usr/lib/gradle/gradle-4.3.1/bin
 export GRADLE_HOME=/usr/lib/gradle/gradle-4.3.1/
 export GRADLE_USER_HOME=/home/user/.gradle/
```

5. Загрузить эти переменные `source /etc/profile.d/gradlenv.sh`;
6. Проверить правильность установки `gradle -v`.

----
Возможно возникновение проблемы:
![](http://185.156.1.16:3033/thw/common/-/wikis/uploads/c5f3dc8778e4f2294cb299a45f7634bd/image.png)
Такое сообщение возникает, если ОС не может записывать данные в папку, указанную в переменной `GRADLE_USER_HOME`