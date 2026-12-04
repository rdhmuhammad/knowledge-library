---
title: Distributed Job Scheduling and Locking Pattern with ShedLock
tags: patterns, backend, spring-boot, scheduler, shedlock, cron
when: scheduling background tasks, @Scheduled jobs, or distributed execution in Spring Boot
---

# Distributed Job Scheduling and Locking Pattern with ShedLock

Safely execute `@Scheduled` background tasks in clustered/multi-instance environments using ShedLock to prevent duplicate processing.

## Problem
In production, backend services run with multiple replicas behind a load balancer. A naive `@Scheduled` task executes on every instance simultaneously, causing race conditions, duplicated notifications, and conflicting database mutations.

## Solution Architecture
Use ShedLock backed by JDBC datasource to coordinate a distributed database lock with automatic expiration.

```text
Instance 1 ────┐
Instance 2 ────┼──► [ ShedLock Table (PostgreSQL) ] ──► Only 1 Instance Wins Lock
Instance 3 ────┘
```

## Setup & Configuration

### 1. Database Table Migration
```sql
-- V15__shedlock.sql
CREATE TABLE IF NOT EXISTS public.shedlock (
    name       varchar(64)  NOT NULL PRIMARY KEY,
    lock_until timestamp    NOT NULL,
    locked_at  timestamp    NOT NULL,
    locked_by  varchar(255) NOT NULL
);
```

### 2. Lock Provider Bean Setup
```java
// In {project}-application or {project}-main
@Configuration
@EnableScheduling
@EnableSchedulerLock(defaultLockAtMostFor = "PT30M")
public class SchedulerLockConfiguration {

    @Bean
    public LockProvider lockProvider(DataSource dataSource) {
        return new JdbcTemplateLockProvider(
            JdbcTemplateLockProvider.Configuration.builder()
                .withJdbcTemplate(new JdbcTemplate(dataSource))
                .usingDbTime()
                .build()
        );
    }
}
```

### 3. Job Implementation Rules
1. Thin job class in package `scheduler/` annotated with `@Component`, `@Slf4j`.
2. Dynamic cron, time zone, and enable flag loaded from properties (`@Scheduled(cron = "${app.{module}.{job}.cron:...}", zone = "${app.time-zone:Asia/Jakarta}")`).
3. Set `@SchedulerLock(name = "{module}-{job}", lockAtMostFor = "PT30M", lockAtLeastFor = "PT2M")`.
4. Populate MDC `traceId` on start and clear in `finally`.
5. Call a transactional service method; do not execute database logic directly in the job.
6. Job must be idempotent.

```java
package com.company.shop.order.scheduler;

import com.company.shop.order.service.OrderExpiryService;
import lombok.extern.slf4j.Slf4j;
import net.javacrumbs.shedlock.spring.annotation.SchedulerLock;
import org.slf4j.MDC;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.util.UUID;

@Slf4j
@Component
public class ExpiredOrderCleanupJob {

    @Autowired
    OrderExpiryService service;

    @Value("${app.order.cleanup-job.enabled:true}")
    boolean enabled;

    @Scheduled(cron = "${app.order.cleanup-job.cron:0 0 2 * * *}", zone = "${app.time-zone:Asia/Jakarta}")
    @SchedulerLock(name = "order-cleanup-expired", lockAtMostFor = "PT30M", lockAtLeastFor = "PT5M")
    public void run() {
        if (!enabled) {
            return;
        }

        try {
            MDC.put("traceId", UUID.randomUUID().toString());
            int cancelled = service.expirePendingOrders();
            if (cancelled > 0) {
                log.info("Order cleanup completed: {} pesanan kedaluwarsa dibatalkan", cancelled);
            }
        } catch (RuntimeException ex) {
            log.error("Order cleanup job gagal", ex);
        } finally {
            MDC.clear();
        }
    }
}
```
