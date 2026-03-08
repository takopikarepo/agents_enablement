---
name: run-sonar-analysis
description: >
  Commands and pom.xml configuration for running SonarQube/SonarCloud static
  analysis and JaCoCo coverage on a Spring Boot Maven project.
  Auto-loaded when quality gate or sonar analysis is needed.
---

# Run SonarQube Analysis

## Run Commands
```bash
# SonarQube server
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=<key> \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=<token>

# SonarCloud
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=<org>_<project> \
  -Dsonar.organization=<org> \
  -Dsonar.host.url=https://sonarcloud.io \
  -Dsonar.login=$SONAR_TOKEN
```

## Required pom.xml Config
```xml
<properties>
  <sonar.coverage.jacoco.xmlReportPaths>
    ${project.build.directory}/site/jacoco/jacoco.xml
  </sonar.coverage.jacoco.xmlReportPaths>
</properties>

<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.11</version>
  <executions>
    <execution><goals><goal>prepare-agent</goal></goals></execution>
    <execution>
      <id>report</id><phase>verify</phase>
      <goals><goal>report</goal></goals>
    </execution>
    <execution>
      <id>check</id><goals><goal>check</goal></goals>
      <configuration>
        <rules><rule><limits>
          <limit>
            <counter>LINE</counter><value>COVEREDRATIO</value>
            <minimum>0.80</minimum>
          </limit>
        </limits></rule></rules>
      </configuration>
    </execution>
  </executions>
</plugin>
```

## Quality Gate Thresholds
| Metric | Threshold |
|---|---|
| Line Coverage | ≥ 80% |
| Bugs | 0 |
| Vulnerabilities | 0 |
| Critical Code Smells | 0 |
| Duplications | < 3% |

## Coverage Exclusions
```xml
<sonar.exclusions>**/model/**,**/config/**,**/*Application.java</sonar.exclusions>
<sonar.coverage.exclusions>**/model/**,**/dto/**,**/*Application.java</sonar.coverage.exclusions>
```
