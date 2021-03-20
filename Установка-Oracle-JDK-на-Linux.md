Примеры приведены для ОС семейства `Debian/Ubuntu`.
1. Скачать на целевую машину [архив с JDK](http://sv-noda.risde.ru:8011/repository/file-store/dev/java/jdk/jdk-8u221-linux-x64.tar.gz); `wget http://sv-noda.risde.ru:8011/repository/file-store/dev/java/jdk/jdk-8u221-linux-x64.tar.gz`
2. Создать рабочую папку инструментария `sudo mkdir /usr/lib/jvm/`;
3. Распаковать архив в созданную папку `sudo tar -zxvf jdk-8u221-linux-x64.tar.gz -C /usr/lib/jvm/`;
4. Добавить исполняемыйй файл к спискам обновлений менеджера пакетов `sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.8.0_221/bin/java 3`;
5. В случае, если это не единственный пакет с JDK - его нужно активировать `sudo update-alternatives --config java`;
6. Добавить переменные окружения `sudo nano /etc/profile.d/java8jdk.sh`:
```bash
 export PATH=$PATH:/usr/lib/jvm/jdk1.8.0_221/bin
 export JAVA_HOME=/usr/lib/jvm/jdk1.8.0_221/
 export JRE_HOME=/usr/lib/jvm/jdk1.8.0_221/jre/
 export J2SDKDIR=/usr/lib/jvm/jdk1.8.0_221/
 export J2REDIR=/usr/lib/jvm/jdk1.8.0_221/jre/
```
7. Загрузить эти переменные `source /etc/profile.d/java8jdk.sh`;
8. Проверить правильность установки `java -version`.