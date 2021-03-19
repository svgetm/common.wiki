В данный момент мы используем получение url из файла `address.properties`. 

В build.gradle выглядит это так:

```
    repositories {

        def repoUse = 'svnoda-not'

        if (repoUse == 'svnoda'){
            maven {
                url addressProperties.get('svnodaUrlNexus')
            }
        }else {
            maven {
                url addressProperties.get('urlNexus')
                credentials {
                    username(rootProject.hasProperty('repoUser') ? rootProject['repoUser'] : 'maven')
                    password(rootProject.hasProperty('repoPass') ? rootProject['repoPass'] : 'm@v3Nu539p@ssw0rd')
                }
            }
        }
    }
```

Что бы можно было сделать get по ключу надо загрузить файл, делаем это прям в самом начале таски buildscript:

```
    def urlPropertiesFile = rootProject.file("address.properties");
    def addressProperties = new Properties()
    addressProperties.load(new FileInputStream(urlPropertiesFile))
```

После клонирование репозитория необходимо убрать индексацию в этом файле, что бы не отлёживались изменения, для этого в терминале прописываем `git update-index --assume-unchanged address.properties`

Исключить враппер из индекса - `git update-index --assume-unchanged ./gradle/wrapper/gradle-wrapper.properties`

После этого мы можем уже менять адрес Нексуса на нужный нам `urlNexus = http://185.156.1.16:8010/repository/cuba-group/`, и изменения не будут зафиксированы гитом.  

P.S. переменную `def repoUse` не трогаем, она нам нужна для переключения репозитория на svnoda. 