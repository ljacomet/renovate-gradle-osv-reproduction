# Renovate: OSV vulnerability alerts for the Gradle version

Minimal reproduction for [renovatebot/renovate#48621](https://github.com/renovatebot/renovate/pull/48621).

## Content

- `gradle/wrapper/gradle-wrapper.properties`: Gradle Wrapper at 8.3.
- `.github/workflows/build.yml`: `gradle/actions/setup-gradle` with `gradle-version: 9.1.0`.
- `renovate.json`: `osvVulnerabilityAlerts` enabled, nothing else.

Renovate extracts both versions with the `gradle-version` datasource.

OSV.dev has advisories for the Maven package `org.gradle:gradle-core` that affect both versions, for example [GHSA-w78c-w6vf-rw82](https://osv.dev/vulnerability/GHSA-w78c-w6vf-rw82), fixed in 8.14.4 and in 9.3.0.

## Current behavior

Renovate does not look the Gradle version up in OSV. It proposes only the regular updates, to the latest release of each line:

```
DEBUG: fetchVulnerabilities() - osvVulnerabilityAlerts=true
DEBUG: 3 flattened updates found: gradle, gradle, gradle
DEBUG: Returning 2 branch(es)
```

with the branches `renovate/gradle-8.x` and `renovate/gradle-9.x`.

## Expected behavior

Renovate finds the advisories and proposes a security update to the first fixed version of each release line:

```
DEBUG: Vulnerability GHSA-mqwm-5m85-gmcv affects gradle 8.3
DEBUG: Vulnerability GHSA-w78c-w6vf-rw82 affects gradle 8.3
DEBUG: Vulnerability GHSA-mqwm-5m85-gmcv affects gradle/gradle 9.1.0
DEBUG: Vulnerability GHSA-w78c-w6vf-rw82 affects gradle/gradle 9.1.0
DEBUG: Setting allowed version [9.3.0,) to fix vulnerability GHSA-w78c-w6vf-rw82 in gradle/gradle 9.1.0
DEBUG: Setting allowed version [8.14.4,) to fix vulnerability GHSA-w78c-w6vf-rw82 in gradle 8.3
DEBUG: 2 flattened updates found: gradle, gradle
DEBUG: Returning 1 branch(es)
```

with the branch `renovate/gradle-version-gradle-vulnerability`, which updates the wrapper to 8.14.4 and the workflow to 9.3.0.

Both logs come from `LOG_LEVEL=debug renovate --platform=local` in this repository.
