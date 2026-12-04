---
title: Hierarchical Multi-Tenant Configuration Resolution Pattern
tags: patterns, backend, spring-boot, multi-tenant, configuration
when: implementing dynamic tenant, site, or branch business settings in Spring Boot
---

# Hierarchical Multi-Tenant Configuration Resolution Pattern

Manage dynamic feature flags, calculation rules, and thresholds per tenant/branch without deploying code or altering database schemas.

## Problem
In SaaS multi-tenant environments, different companies (and branches/sites within a company) require different operational rules (e.g. attendance tolerance minutes, face recognition enabled, tax percentage). Hardcoding conditional checks (`if (companyId == 3)`) is prohibited.

## Resolution Hierarchy
The effective value resolves in strict priority order:
```text
Site / Branch Value  >  Tenant / Company Value  >  Global System Default
(site_id > 0)           (site_id = 0)              (sys_config table)
```

## Database Schema

```sql
-- Global system keys and defaults
CREATE TABLE public.sys_config (
    key          varchar(64)  NOT NULL PRIMARY KEY,
    config       text         NOT NULL,
    config_type  varchar(16)  NOT NULL, -- STRING, INT, BOOLEAN, DOUBLE
    description  text         NOT NULL
);

-- Per-tenant or per-site overrides
CREATE TABLE public.sys_config_company (
    company_id   bigint       NOT NULL,
    site_id      bigint       NOT NULL DEFAULT 0, -- 0 = all sites in tenant
    key          varchar(64)  NOT NULL,
    config       text         NOT NULL,
    PRIMARY KEY (company_id, site_id, key)
);
```

Key naming convention: `MODUL_NAMA` in uppercase snake case (e.g., `ATT_FACE_ENABLED`, `SL_TAX_PERCENTAGE`).

## Service Implementation

```java
@Service
public class SystemConfigService {

    @Autowired
    SysConfigRepository configRepo;

    @Autowired
    SysConfigCompanyRepository companyConfigRepo;

    public boolean getBoolean(Long companyId, Long siteId, String key, boolean fallback) {
        String val = resolveConfig(companyId, siteId, key);
        return val != null ? Boolean.parseBoolean(val) : fallback;
    }

    public int getInt(Long companyId, Long siteId, String key, int fallback) {
        String val = resolveConfig(companyId, siteId, key);
        try {
            return val != null ? Integer.parseInt(val) : fallback;
        } catch (NumberFormatException e) {
            return fallback;
        }
    }

    private String resolveConfig(Long companyId, Long siteId, String key) {
        // 1. Check specific site override
        if (siteId != null && siteId > 0) {
            Optional<SysConfigCompanyEntity> siteOpt = companyConfigRepo.findByCompanyIdAndSiteIdAndKey(companyId, siteId, key);
            if (siteOpt.isPresent()) return siteOpt.get().getConfig();
        }

        // 2. Check company-wide override (site_id = 0)
        if (companyId != null) {
            Optional<SysConfigCompanyEntity> compOpt = companyConfigRepo.findByCompanyIdAndSiteIdAndKey(companyId, 0L, key);
            if (compOpt.isPresent()) return compOpt.get().getConfig();
        }

        // 3. Fallback to global default
        return configRepo.findById(key).map(SysConfigEntity::getConfig).orElse(null);
    }
}
```

## Usage in Business Services

```java
@Service
public class AttendanceServiceImpl {

    private static final String KEY_TOLERANCE_MINUTES = "ATT_TOLERANCE_MINUTES";

    @Autowired
    SystemConfigService configService;

    public void processCheckIn(UserManifest user, LocalDateTime checkInTime) {
        int toleranceMinutes = configService.getInt(user.getCompanyId(), user.getSiteId(), KEY_TOLERANCE_MINUTES, 15);
        // Apply rule dynamically
    }
}
```
