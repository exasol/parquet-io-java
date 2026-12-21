<!-- Generated and maintained by https://github.com/exasol/project-keeper -->
<!-- @formatter:off -->
# Dependencies

## Compile Dependencies

| Dependency                 | License                                       |
| -------------------------- | --------------------------------------------- |
| [Apache Parquet Hadoop][0] | [The Apache Software License, Version 2.0][1] |
| Apache Hadoop Client API   | [Apache-2.0][1]                               |
| [snappy-java][2]           | [Apache-2.0][3]                               |
| [error-reporting-java][4]  | [MIT License][5]                              |

## Test Dependencies

| Dependency                                 | License                          |
| ------------------------------------------ | -------------------------------- |
| [SLF4J JDK14 Provider][6]                  | [MIT][7]                         |
| [JUnit Jupiter (Aggregator)][8]            | [Eclipse Public License v2.0][9] |
| [mockito-core][10]                         | [MIT][11]                        |
| [mockito-junit-jupiter][10]                | [MIT][11]                        |
| [Hamcrest][12]                             | [BSD-3-Clause][13]               |
| [EqualsVerifier \| release normal jar][14] | [Apache License, Version 2.0][1] |

## Runtime Dependencies

| Dependency                          | License                    |
| ----------------------------------- | -------------------------- |
| [aircompressor][15]                 | [Apache License 2.0][3]    |
| [zstd-jni][16]                      | [BSD 2-Clause License][17] |
| Apache Hadoop Client Runtime        | [Apache-2.0][1]            |
| [JCL 1.2 implemented over SLF4J][6] | [Apache-2.0][1]            |

## Plugin Dependencies

| Dependency                                              | License                                        |
| ------------------------------------------------------- | ---------------------------------------------- |
| [SonarQube Scanner for Maven][18]                       | [GNU LGPL 3][19]                               |
| [Apache Maven Toolchains Plugin][20]                    | [Apache-2.0][1]                                |
| [Apache Maven Compiler Plugin][21]                      | [Apache-2.0][1]                                |
| [Spotless Maven Plugin][22]                             | [The Apache Software License, Version 2.0][1]  |
| [Apache Maven Enforcer Plugin][23]                      | [Apache-2.0][1]                                |
| [Maven Flatten Plugin][24]                              | [Apache Software License][1]                   |
| [org.sonatype.ossindex.maven:ossindex-maven-plugin][25] | [ASL2][26]                                     |
| [Maven Surefire Plugin][27]                             | [Apache-2.0][1]                                |
| [Versions Maven Plugin][28]                             | [Apache License, Version 2.0][1]               |
| [OpenFastTrace Maven Plugin][29]                        | [GNU General Public License v3.0][30]          |
| [Project Keeper Maven plugin][31]                       | [The MIT License][32]                          |
| [duplicate-finder-maven-plugin Maven Mojo][33]          | [Apache License 2.0][34]                       |
| [Apache Maven Artifact Plugin][35]                      | [Apache-2.0][1]                                |
| [Apache Maven Deploy Plugin][36]                        | [Apache-2.0][1]                                |
| [Apache Maven Source Plugin][37]                        | [Apache-2.0][1]                                |
| [Apache Maven Javadoc Plugin][38]                       | [Apache-2.0][1]                                |
| [spdx-maven-plugin Maven Plugin][39]                    | [The Apache Software License, Version 2.0][26] |
| [Build Helper Maven Plugin][40]                         | [The MIT License][41]                          |
| [Apache Maven GPG Plugin][42]                           | [Apache-2.0][1]                                |
| [Central Publishing Maven Plugin][43]                   | [The Apache License, Version 2.0][1]           |
| [Apache Maven Dependency Plugin][44]                    | [Apache-2.0][1]                                |
| [JaCoCo :: Maven Plugin][45]                            | [EPL-2.0][46]                                  |
| [error-code-crawler-maven-plugin][47]                   | [MIT License][48]                              |
| [Git Commit Id Maven Plugin][49]                        | [GNU Lesser General Public License 3.0][50]    |
| [Apache Maven Clean Plugin][51]                         | [Apache-2.0][1]                                |
| [Apache Maven Resources Plugin][52]                     | [Apache-2.0][1]                                |
| [Apache Maven Install Plugin][53]                       | [Apache-2.0][1]                                |
| [Apache Maven Site Plugin][54]                          | [Apache-2.0][1]                                |

[0]: https://parquet.apache.org
[1]: https://www.apache.org/licenses/LICENSE-2.0.txt
[2]: https://github.com/xerial/snappy-java
[3]: https://www.apache.org/licenses/LICENSE-2.0.html
[4]: https://github.com/exasol/error-reporting-java/
[5]: https://github.com/exasol/error-reporting-java/blob/main/LICENSE
[6]: http://www.slf4j.org
[7]: https://opensource.org/license/mit
[8]: https://junit.org/
[9]: https://www.eclipse.org/legal/epl-v20.html
[10]: https://github.com/mockito/mockito
[11]: https://opensource.org/licenses/MIT
[12]: http://hamcrest.org/JavaHamcrest/
[13]: https://raw.githubusercontent.com/hamcrest/JavaHamcrest/master/LICENSE
[14]: https://www.jqno.nl/equalsverifier
[15]: https://github.com/airlift/aircompressor
[16]: https://github.com/luben/zstd-jni
[17]: https://opensource.org/licenses/BSD-2-Clause
[18]: https://docs.sonarsource.com/sonarqube-server/latest/extension-guide/developing-a-plugin/plugin-basics/sonar-scanner-maven/sonar-maven-plugin/
[19]: http://www.gnu.org/licenses/lgpl.txt
[20]: https://maven.apache.org/plugins/maven-toolchains-plugin/
[21]: https://maven.apache.org/plugins/maven-compiler-plugin/
[22]: https://github.com/diffplug/spotless
[23]: https://maven.apache.org/enforcer/maven-enforcer-plugin/
[24]: https://www.mojohaus.org/flatten-maven-plugin/
[25]: https://sonatype.github.io/ossindex-maven/maven-plugin/
[26]: http://www.apache.org/licenses/LICENSE-2.0.txt
[27]: https://maven.apache.org/surefire/maven-surefire-plugin/
[28]: https://www.mojohaus.org/versions/versions-maven-plugin/
[29]: https://github.com/itsallcode/openfasttrace-maven-plugin
[30]: https://www.gnu.org/licenses/gpl-3.0.html
[31]: https://github.com/exasol/project-keeper/
[32]: https://github.com/exasol/project-keeper/blob/main/LICENSE
[33]: https://basepom.github.io/duplicate-finder-maven-plugin
[34]: http://www.apache.org/licenses/LICENSE-2.0.html
[35]: https://maven.apache.org/plugins/maven-artifact-plugin/
[36]: https://maven.apache.org/plugins/maven-deploy-plugin/
[37]: https://maven.apache.org/plugins/maven-source-plugin/
[38]: https://maven.apache.org/plugins/maven-javadoc-plugin/
[39]: https://github.com/spdx/spdx-maven-plugin
[40]: https://www.mojohaus.org/build-helper-maven-plugin/
[41]: https://spdx.org/licenses/MIT.txt
[42]: https://maven.apache.org/plugins/maven-gpg-plugin/
[43]: https://central.sonatype.org
[44]: https://maven.apache.org/plugins/maven-dependency-plugin/
[45]: https://www.jacoco.org/jacoco/trunk/doc/maven.html
[46]: https://www.eclipse.org/legal/epl-2.0/
[47]: https://github.com/exasol/error-code-crawler-maven-plugin/
[48]: https://github.com/exasol/error-code-crawler-maven-plugin/blob/main/LICENSE
[49]: https://github.com/git-commit-id/git-commit-id-maven-plugin
[50]: http://www.gnu.org/licenses/lgpl-3.0.txt
[51]: https://maven.apache.org/plugins/maven-clean-plugin/
[52]: https://maven.apache.org/plugins/maven-resources-plugin/
[53]: https://maven.apache.org/plugins/maven-install-plugin/
[54]: https://maven.apache.org/plugins/maven-site-plugin/
