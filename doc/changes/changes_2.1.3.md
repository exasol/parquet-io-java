# Parquet for Java 2.1.3, released 2026-??-??

Code name: Fixed vulnerability CVE-2026-116486 in org.objenesis:objenesis:jar:3.3:test

## Summary

This release fixes the following vulnerability:

### CVE-2026-116486 (CWE-386) in dependency `org.objenesis:objenesis:jar:3.3:test`
Objenesis before 3.6 contains a type confusion vulnerability that allows code in one class loader to substitute objects into another by exploiting instantiator caching keyed on class name. When a shared ObjenesisStd instance caches instantiators by clazz.getName() in ObjenesisBase.getInstantiatorOf(), same-named classes collide, causing newInstance() to return wrong-class objects and ClassCastException failures.
#### References
* https://guide.sonatype.com/vulnerability/CVE-2026-116486?component-type=maven&component-name=org.objenesis%2Fobjenesis&utm_source=ossindex-client&utm_medium=integration&utm_content=1.8.1
* http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2026-116486
* https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/116xxx/CVE-2026-116486.json

## Security

* #113: Fixed CVE-2026-116486 (cross-classloader type confusion) in dependency `org.objenesis:objenesis:jar:3.3:test` (CWE-386, score 2.0; fixed in 3.6).
* #115: Fixed [CVE-2026-150713](https://github.com/luben/zstd-jni/security/advisories/GHSA-6mmm-m5x8-3f7x) (sequence producer use-after-free) in dependency `com.github.luben:zstd-jni:jar:1.5.7-15:compile` (CWE-416, score 6.7; fixed in 1.6.0-2).
* #116: Fixed [CVE-2026-150714](https://github.com/luben/zstd-jni/security/advisories/GHSA-j5r9-m7fw-rc62) (buffer position race and out-of-bounds read) in dependency `com.github.luben:zstd-jni:jar:1.5.7-15:compile` (CWE-367, score 9.5; fixed in 1.6.0-2).
* #117: Fixed [CVE-2026-150715](https://github.com/luben/zstd-jni/security/advisories/GHSA-85xc-g9hc-ph9j) (native handle leak) in dependency `com.github.luben:zstd-jni:jar:1.5.7-15:compile` (CWE-772, score 4.0; fixed in 1.6.0-2).
* #118: Fixed [CVE-2026-150716](https://github.com/luben/zstd-jni/security/advisories/GHSA-grxr-jpr2-94j9) (compression dictionary use-after-free) in dependency `com.github.luben:zstd-jni:jar:1.5.7-15:compile` (CWE-362, score 6.7; fixed in 1.6.0-2).

## Dependency Updates

### Compile Dependency Updates

* Updated `org.apache.hadoop:hadoop-client-api:3.4.3` to `3.5.0`
* Updated `org.apache.parquet:parquet-hadoop:1.18.1` to `1.18.2`

### Runtime Dependency Updates

* Added `com.github.luben:zstd-jni:1.6.0-2`
* Updated `org.apache.hadoop:hadoop-client-runtime:3.4.3` to `3.5.0`

### Test Dependency Updates

* Updated `org.mockito:mockito-core:5.24.0` to `5.25.0`
* Updated `org.mockito:mockito-junit-jupiter:5.24.0` to `5.25.0`

### Plugin Dependency Updates

* Added `com.diffplug.spotless:spotless-maven-plugin:3.12.0`
* Updated `com.exasol:error-code-crawler-maven-plugin:2.1.2` to `2.1.3`
* Updated `com.exasol:project-keeper-maven-plugin:5.8.0` to `5.9.0`
* Updated `io.github.git-commit-id:git-commit-id-maven-plugin:10.0.1` to `10.0.2`
* Added `org.apache.maven.plugins:maven-dependency-plugin:3.11.0`
* Updated `org.apache.maven.plugins:maven-enforcer-plugin:3.6.3` to `3.7.0`
* Updated `org.apache.maven.plugins:maven-surefire-plugin:3.6.0` to `3.6.1`
* Updated `org.codehaus.mojo:build-helper-maven-plugin:3.6.2` to `3.9.0`
* Updated `org.codehaus.mojo:flatten-maven-plugin:1.8.0` to `1.10.1`
* Updated `org.codehaus.mojo:versions-maven-plugin:2.23.0` to `2.26.0`
* Updated `org.jacoco:jacoco-maven-plugin:0.8.15` to `0.8.16`
* Updated `org.sonarsource.scanner.maven:sonar-maven-plugin:5.8.0.7211` to `5.9.0.7382`
