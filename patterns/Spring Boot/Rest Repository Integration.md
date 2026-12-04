---
title: Outbound HTTP Integration with RestRepository
tags: patterns, backend, spring-boot, integration, http, rest-repository
when: making outbound HTTP calls to third-party APIs or external services in Spring Boot
---

# Outbound HTTP Integration with RestRepository

Connect to external HTTP services safely using `RestRepository` from `spring-commons` inside isolated `{project}-integration-{x}` modules.

## Architectural Constraints
1. **Never** use `RestTemplate`, `WebClient`, `HttpClient`, OkHttp, or Feign directly in project code.
2. Place all third-party integrations in dedicated `{project}-integration-{x}` modules (e.g. storage, payment, SMS).
3. Outbound HTTP calls **must NEVER** occur inside database write transactions (`@Transactional`). Execute remote calls before or after DB persistence.
4. Always specify `connect` and `read` timeouts in milliseconds.
5. Set `throwException = false` to handle network anomalies and non-2xx responses via `ResponseWrapper<T>`.

## Implementation Pattern

### 1. Define the Client Interface (`RestRepository`)
```java
package com.company.shop.providers.payment.rest;

import com.company.shop.providers.payment.request.ChargeRequest;
import com.company.shop.providers.payment.response.ChargeResponse;
import com.onevour.core.applications.annotation.Get;
import com.onevour.core.applications.annotation.PathVariable;
import com.onevour.core.applications.annotation.Post;
import com.onevour.core.applications.base.Response;
import com.onevour.core.applications.base.ResponseWrapper;
import com.onevour.core.applications.rest.repository.RestRepository;
import org.springframework.http.HttpHeaders;

public interface PaymentRestRepository extends RestRepository {

    @Post(key = "${app.payment.url}", url = "/v1/charges", connect = 5000, read = 15000, throwException = false)
    ResponseWrapper<Response<ChargeResponse>> charge(HttpHeaders headers, ChargeRequest request);

    @Get(key = "${app.payment.url}", url = "/v1/charges/{charge_id}", connect = 5000, read = 10000, throwException = false)
    ResponseWrapper<Response<ChargeResponse>> status(HttpHeaders headers, @PathVariable("charge_id") String chargeId);
}
```

### 2. Wrap with a Domain Provider Service
Business modules interact with integration providers, never with `RestRepository` directly:

```java
package com.company.shop.providers.payment;

import com.company.shop.applications.exceptions.InvalidDataException;
import com.company.shop.providers.payment.request.ChargeRequest;
import com.company.shop.providers.payment.response.ChargeResponse;
import com.company.shop.providers.payment.rest.PaymentRestRepository;
import com.onevour.core.applications.base.Response;
import com.onevour.core.applications.base.ResponseWrapper;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;

import java.util.Objects;

@Slf4j
@Component
public class PaymentProvider {

    @Autowired
    PaymentRestRepository repository;

    public ChargeResponse createCharge(ChargeRequest request) {
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);

        ResponseWrapper<Response<ChargeResponse>> response = repository.charge(headers, request);

        boolean isFailed = response.isError()
                || Objects.isNull(response.getBody())
                || Objects.isNull(response.getBody().getResult());

        if (isFailed) {
            String detail = response.isErrorResourceAccessException()
                    ? response.getResourceAccessException().getMessage()
                    : String.valueOf(response.getCode());

            log.warn("Payment charge failed: code={} detail={}", response.getCode(), detail);
            throw new InvalidDataException("Gagal memproses pembayaran melalui gateway");
        }

        return response.getBody().getResult();
    }
}
```
