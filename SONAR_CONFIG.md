# SonarQube Configuration - TP 28

## Token Information
- **Token Name:** TP_Token
- **Project Key:** SafeSite_Backend
- **SonarQube URL:** http://localhost:9000

## Token (Keep this secure!)
```
sqp_be20de51280e85cddde1f02fa12abdbbe2434010
```

## Maven Command for Analysis
```bash
# With Maven Wrapper
./mvnw clean verify sonar:sonar \
  -Dsonar.projectKey=SafeSite_Backend \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=sqp_be20de51280e85cddde1f02fa12abdbbe2434010

# With Maven
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=SafeSite_Backend \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=sqp_be20de51280e85cddde1f02fa12abdbbe2434010
```

## Notes
- Generated on: 2025-12-30
- SonarQube Container: sonarqube:lts-community on port 9000
