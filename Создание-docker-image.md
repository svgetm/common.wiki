1. Добавляем плагин для создания образов в build.gradle `import com.bmuschko.gradle.docker.tasks.image.*`
2. Создаем в корне папку `docker`
3. В корне этой папке создаем `Dockerfile`

```
FROM  bellsoft/liberica-openjdk-alpine:11.0.8-10
COPY . /opt/nameProject
CMD java -Dspring.profiles.active=docker -jar /opt/nameProject/app.jar
```

4. Создаем две таски в build.gradle:

```
task copyFatJar(type: Copy) {
    dependsOn buildFatJar
    from "build/distributions/fatJar/${modulePrefix}.jar"
    into "docker"
}

task buildDockerImage(type: DockerBuildImage) {
    dependsOn copyUberJar
    inputDir = file('docker')
    images.add('app:latest')
}
```

5. Ну и добавляем `docker-compose.yml` в корень проекта для того, что бы поднять app сразу с БД:
```
version: '1'

services:
  postgres:
    image: postgres:9.6
    environment:
      - POSTGRES_DB=nameDb
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
#    volumes:
#      - ./data:/var/lib/postgresql/data
  web:
    depends_on:
      - postgres
    image: app:latest
    build: docker/
    ports:
    - 8098:8098
```

