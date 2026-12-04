---
title: Gradle Multi-Module Configuration for Spring Boot
tags: snippets, backend, spring-boot, gradle, build
when: setting up Gradle build scripts, root build.gradle, or JitPack dependencies for Spring Boot
---

# Gradle Multi-Module Configuration for Spring Boot

Setup for root `build.gradle`, `settings.gradle`, and `gradle.properties` utilizing `spring-commons` from JitPack.

## 1. `gradle.properties`

```properties
# spring-commons version from JitPack
springCommonVersion=2.0.4

# JVM configuration
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
org.gradle.caching=true
org.gradle.parallel=true
```

## 2. Root `settings.gradle`

```groovy
rootProject.name = 'shop-api'

// Core foundation modules
include 'shop-api-main'
include 'shop-api-application'
include 'shop-api-database'
include 'shop-api-security'
include 'shop-api-payload'
include 'shop-api-validation'
include 'shop-api-test'

// External integration modules
include 'shop-api-integration-storage'
include 'shop-api-integration-payment'

// Business domain modules
include 'shop-api-order'
include 'shop-api-customer'
include 'shop-api-inventory'
```

## 3. Root `build.gradle`

```groovy
plugins {
    id 'org.springframework.boot' version '2.7.17' apply false
    id 'io.spring.dependency-management' version '1.0.15.RELEASE'
}

allprojects {
    group = 'com.company.shop'
    version = '1.0.0'
}

subprojects {
    apply plugin: 'java'
    apply plugin: 'io.spring.dependency-management'

    dependencyManagement {
        imports {
            mavenBom "org.springframework.boot:spring-boot-dependencies:2.7.17"
        }
    }

    java {
        toolchain {
            languageVersion = JavaLanguageVersion.of(11)
        }
    }

    repositories {
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }

    dependencies {
        // Shared core web and persistence
        implementation 'org.springframework.boot:spring-boot-starter-web'
        implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
        implementation 'org.springframework.boot:spring-boot-starter-validation'

        // spring-commons from JitPack
        implementation "com.github.onevour.spring-commons:spring-common:${springCommonVersion}"
        implementation "com.github.onevour.spring-commons:spring-common-jpa:${springCommonVersion}"

        // Lombok
        compileOnly 'org.projectlombok:lombok'
        annotationProcessor 'org.projectlombok:lombok'
        testCompileOnly 'org.projectlombok:lombok'
        testAnnotationProcessor 'org.projectlombok:lombok'

        // Testing
        testImplementation 'org.springframework.boot:spring-boot-starter-test'
    }

    tasks.withType(JavaCompile).configureEach {
        options.encoding = 'UTF-8'
        options.compilerArgs << '-parameters'
    }

    test {
        useJUnitPlatform()
    }
}
```

## 4. Business Module `build.gradle` (e.g. `shop-api-order/build.gradle`)

```groovy
plugins {
    id 'java-library'
}

// Domain: Orders, order items, and checkout processing
dependencies {
    api project(':shop-api-application')
    implementation project(':shop-api-database')
    implementation project(':shop-api-payload')
    testImplementation project(':shop-api-test')
}
```
