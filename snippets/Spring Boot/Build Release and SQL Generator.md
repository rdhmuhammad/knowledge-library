---
title: Spring Boot Build Release and SQL Generator Scripts
tags: snippets, backend, spring-boot, gradle, automation, devops
when: setting up SFTP deployment (build-release.gradle) or native SQL generator (build-sql.gradle)
---

# Spring Boot Build Release and SQL Generator Scripts

Two mandatory Gradle helper scripts included in Spring Boot projects.

## 1. `build-sql.gradle`: Generates `SqlQueries.java` from `queries/*.sql`

Reads all `.sql` files in `src/main/resources/queries/` and compiles them into static string constants in a generated class `SqlQueries.java`.

### Usage
In `{project}-database/build.gradle`:
```groovy
ext.sqlPackage = 'com.company.shop.database.queries'
apply from: "$rootDir/build-sql.gradle"
```

### Script Content: `build-sql.gradle`
```groovy
def sqlQueryDir = file("$projectDir/src/main/resources/queries")
def generatedSqlDir = layout.buildDirectory.dir("generated/sources/sql").get().asFile

sourceSets.main.java.srcDir generatedSqlDir

tasks.register("generateSqlQueries") {
    if (sqlQueryDir.exists()) {
        inputs.dir(sqlQueryDir)
    }
    outputs.dir(generatedSqlDir)

    doLast {
        if (!sqlQueryDir.exists()) {
            return
        }

        def packageName = project.findProperty('sqlPackage')
        if (!packageName) {
            throw new GradleException("Set ext.sqlPackage before applying build-sql.gradle")
        }
        def packagePath = packageName.replace('.', '/')
        def outputDir = new File(generatedSqlDir, packagePath)
        outputDir.mkdirs()

        def outputFile = new File(outputDir, "SqlQueries.java")
        def content = new StringBuilder()

        content.append("package ${packageName};\n\n")
        content.append("public final class SqlQueries {\n\n")
        content.append("    private SqlQueries() {}\n\n")

        fileTree(sqlQueryDir)
            .matching { include '**/*.sql' }
            .sort { a, b -> a.path <=> b.path }
            .each { sqlFile ->
                def name = sqlFile.name
                    .replaceFirst(/(?i)\.sql$/, '')
                    .split(/[^a-zA-Z0-9]+/)
                    .findAll { it }
                    .withIndex()
                    .collect { word, idx -> idx == 0 ? word.toLowerCase() : word.capitalize() }
                    .join('')

                def sql = sqlFile.getText('UTF-8').trim()
                sql = sql.replace('\\', '\\\\')
                         .replace('"', '\\"')
                         .replace('\r\n', '\n')
                         .replace('\r', '\n')
                         .replace('\n', '\\n" +\n        "')

                content.append("    public static final String ${name} = \"")
                content.append(sql)
                content.append("\";\n\n")
            }

        content.append("}\n")
        outputFile.setText(content.toString(), "UTF-8")
        println "Generated SQL constants: ${outputFile}"
    }
}

tasks.named('compileJava') {
    dependsOn 'generateSqlQueries'
}
```

## 2. `build-release.gradle`: Automated SFTP Upload & Docker Compose Deploy

Builds the production `bootJar`, uploads via SFTP to targets defined in `.env`, and restarts Docker Compose services remotely.

### Usage
In `{project}-main/build.gradle`:
```groovy
apply from: "$rootDir/build-release.gradle"

bootJar {
    launchScript()
    exclude('**/application*.properties')
    exclude('**/application*.yml')
    exclude('**/application*.yaml')
}
```

### Server Configuration in `{project}-main/.env` (Ignored in Git)
```properties
PROD1_HOST=192.168.1.100
PROD1_PORT=22
PROD1_USER=deployer
PROD1_PASSWORD=secret_password
PROD1_PATH=/opt/app/
PROD1_JAR=app-main.jar
PROD1_COMPOSE_SERVICE=api
```

### Execution
```bash
./gradlew :{project}-main:deploy
```
*(Deploy only with explicit owner approval).*
