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
![](https://sun9-24.userapi.com/impg/4uPJDmphqIGUkl01Sb6Z_cZ_1rwam9ST4Lh7Cw/qF0wr89XxUI.jpg?size=1114x220&quality=96&sign=4a8d41c1156f9c2f3515f5fee391b637&type=album)
Такое сообщение возникает, если ОС не может записывать данные в папку, указанную в переменной `GRADLE_USER_HOME`