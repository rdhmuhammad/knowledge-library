---
title: Removable Feature Module Pattern in Spring Boot
tags: patterns, backend, spring-boot, modularity, architecture
when: designing modular features that can be toggled or detached without altering other modules
---

# Removable Feature Module Pattern in Spring Boot

Design modular feature packages that can be enabled or disabled at build time without breaking dependencies or requiring code changes across other modules.

## Problem
In large multi-module applications, removing or toggling a feature (e.g. for a custom enterprise client deployment) often causes compilation failures across other modules that directly reference its classes, controllers, or database models.

## Solution Architecture
Decouple features using interface ports in a shared parent module (`{project}-{big}`) and resolve implementations dynamically using Spring's `ObjectProvider<Port>` or `List<Port>`.

```text
               ┌───────────────────────┐
               │    {project}-main     │
               └───────────┬───────────┘
                           │ includes
         ┌─────────────────┴─────────────────┐
         ▼                                   ▼
┌──────────────────┐               ┌──────────────────┐
│  {project}-{big} │               │ {project}-{feat} │
│  (Port Interface)│◄──────────────┤  (Implements)    │
└──────────────────┘               └──────────────────┘
```

## Implementation Steps

### 1. Define the Port in the Shared Domain (`{big}`)
```java
package com.company.shop.domain.port;

public interface LoyaltyDiscountPort {
    BigDecimal calculateDiscount(Long customerId, BigDecimal subtotal);
}
```

### 2. Implement the Port in the Removable Feature Module
```java
package com.company.shop.loyalty.service;

import com.company.shop.domain.port.LoyaltyDiscountPort;
import org.springframework.stereotype.Component;
import java.math.BigDecimal;

@Component
public class LoyaltyDiscountProvider implements LoyaltyDiscountPort {
    @Override
    public BigDecimal calculateDiscount(Long customerId, BigDecimal subtotal) {
        // Feature logic
        return subtotal.multiply(new BigDecimal("0.05"));
    }
}
```

### 3. Consume via `ObjectProvider` in Caller Modules
```java
package com.company.shop.order.service;

import com.company.shop.domain.port.LoyaltyDiscountPort;
import org.springframework.beans.factory.ObjectProvider;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.math.BigDecimal;

@Service
public class CheckoutServiceImpl {

    @Autowired
    ObjectProvider<LoyaltyDiscountPort> loyaltyPortProvider;

    public BigDecimal computeTotal(Long customerId, BigDecimal amount) {
        LoyaltyDiscountPort port = loyaltyPortProvider.getIfAvailable();
        BigDecimal discount = BigDecimal.ZERO;

        if (port != null) {
            discount = port.calculateDiscount(customerId, amount);
        }

        return amount.subtract(discount);
    }
}
```

### 4. Dynamic Gradle Configuration in `settings.gradle`
```groovy
// settings.gradle
def features = [
    'shop-api-loyalty',
    'shop-api-giftcard',
    'shop-api-payroll'
]

// Exclude features via -Pwithout=shop-api-loyalty
if (hasProperty('without')) {
    def excluded = without.split(',') as Set
    features.removeAll(excluded)
}

gradle.ext.features = features
features.each { include it }
```

In `{project}-main/build.gradle`:
```groovy
dependencies {
    gradle.ext.features.each {
        implementation project(":$it")
    }
}
```

## Verification Checklist
- [ ] No other module depends directly on `{project}-{feat}`.
- [ ] Cross-feature interactions use interface ports in `{big}`.
- [ ] Consumers handle absence gracefully (`ObjectProvider.getIfAvailable() == null`).
- [ ] Compiling without the feature module succeeds cleanly.
