import org.jooq.codegen.GenerationTool
import org.jooq.meta.jaxb.Database
import org.jooq.meta.jaxb.Generator
import org.jooq.meta.jaxb.Jdbc
import org.jooq.meta.jaxb.Target

```
buildscript {
    dependencies {
        classpath group: 'org.jooq', name: 'jooq', version: '3.13.4'
        classpath group: 'org.jooq', name: 'jooq-meta', version: '3.13.4'
        classpath group: 'org.jooq', name: 'jooq-codegen', version: '3.13.4'
        classpath group: 'org.postgresql', name: 'postgresql', version: '42.2.16'
    }
}

dependencies {

    implementation 'org.jooq:jooq:3.13.4'
    implementation 'org.jooq:jooq-meta:3.13.4'
    implementation 'org.jooq:jooq-codegen:3.13.4'

}

ext.db = [
        url: 'jdbc:postgresql://localhost:5432/postgres',
        user: 'postgres',
        password: 'postgres',
        schema: 'ozp_card_registry',
        driver: 'org.postgresql.Driver',
        jooqDbImpl: 'org.jooq.meta.postgres.PostgresDatabase',
        packageName: 'jooq',
        skip: true
]

ext.genpath = new File("${projectDir}/dao/src/main/java/ru/otr/registry/dao")

sourceSets.main.java.srcDirs += genpath.toString()

task generateCode() {

    onlyIf { !db.skip }

    doLast {
        if (!genpath.exists()) { genpath.mkdirs() }

        org.jooq.meta.jaxb.Configuration configuration = new
                org.jooq.meta.jaxb.Configuration()
                .withJdbc(new Jdbc()
                        .withDriver(db.driver)
                        .withUrl(db.url)
                        .withUser(db.user)
                        .withPassword(db.password)
                )
                .withGenerator(new Generator()
                        .withDatabase(new Database()
                                .withName(db.jooqDbImpl)
                                .withExcludes("databasechangelog|databasechangeloglock|flyway_schema_history|shedlock")
                                .withInputSchema(db.schema)
                        )
                        .withTarget(new Target()
                                .withPackageName(db.packageName)
                                .withDirectory(genpath.toString())
                        )
                )
        GenerationTool.generate(configuration)
    }
}

task deleteGeneratedCode(type: Delete) {
    delete genpath
}
```