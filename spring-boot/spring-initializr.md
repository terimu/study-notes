# Spring Initializr

## Spring Initializr란?

[https://start.spring.io](https://start.spring.io)에서 제공하는 Spring Boot 프로젝트 생성 도구입니다.
빌드 도구, 언어, Spring Boot 버전, 프로젝트 정보, 의존성을 화면에서 선택하면 그 설정에 맞는 프로젝트 뼈대를 만들어 줍니다.

- **GENERATE**: 선택한 설정으로 프로젝트를 zip 파일로 내려받습니다.
- **EXPLORE**: 내려받기 전에 생성될 파일 구조와 내용을 미리 봅니다.

### 화면 예시

![Spring Initializr 화면](./images/spring-initializr.png)

---

## 1. Project (빌드 도구)

프로젝트를 빌드하고 의존성을 관리하는 도구를 선택합니다.

| 선택지 | 설정 파일 | 설명 |
|---|---|---|
| Maven | `pom.xml` | XML 기반으로 설정합니다. |
| Gradle - Groovy | `build.gradle` | Groovy 문법으로 설정합니다. |
| Gradle - Kotlin | `build.gradle.kts` | Kotlin 문법으로 설정합니다. |

- Maven으로 생성하면 `pom.xml`과 Maven Wrapper(`mvnw`, `mvnw.cmd`, `.mvn/`)가 함께 만들어집니다.
- Maven Wrapper를 쓰면 Maven을 따로 설치하지 않아도 `./mvnw` 명령으로 빌드할 수 있습니다.

## 2. Language

프로젝트를 작성할 언어를 선택합니다. (Java / Kotlin / Groovy)

## 3. Spring Boot 버전

| 표기 | 의미 |
|---|---|
| `4.0.10` 처럼 숫자만 있는 버전 | 정식 릴리즈 버전 |
| `4.0.11 (SNAPSHOT)` 처럼 `(SNAPSHOT)`이 붙은 버전 | 개발 중인 버전. 계속 바뀔 수 있습니다. |

## 4. Project Metadata

프로젝트를 식별하는 정보입니다.

| 항목 | 설명 | 예시 |
|---|---|---|
| Group | 프로젝트를 만든 조직/그룹 식별자. 보통 도메인을 거꾸로 씁니다. | `com.example` |
| Artifact | 프로젝트(결과물)의 이름 | `demo` |
| Name | 프로젝트 표시 이름 (기본값은 Artifact와 같음) | `demo` |
| Package name | 소스 코드의 기본 패키지. 기본값은 `Group` + `.` + `Artifact` | `com.example.demo` |

- Maven에서는 `pom.xml`의 `<groupId>`, `<artifactId>`로 들어갑니다.
- Package name은 `src/main/java/` 아래 폴더 구조가 됩니다. (`com/example/demo/`)
- 폴더 이름과 Artifact는 서로 별개입니다. 폴더 이름을 바꿔도 `pom.xml`의 `artifactId`는 그대로입니다.

## 5. Packaging

빌드했을 때 만들어지는 결과물의 형태입니다.

| 선택지 | 설명 |
|---|---|
| Jar | 내장 Tomcat이 포함된 실행 가능한 파일. `java -jar`로 바로 실행합니다. |
| War | 외부 WAS(Tomcat 등)에 배포하는 방식 |

## 6. Configuration

설정 파일 형식을 선택합니다.

| 선택지 | 파일 | 특징 |
|---|---|---|
| Properties | `application.properties` | `key=value` 형식 |
| YAML | `application.yml` | 들여쓰기로 계층 구조를 표현 |

## 7. Java 버전

프로젝트가 사용할 Java 버전입니다. (화면에는 17, 21, 25, 27이 표시됨)
`pom.xml`에서는 `<java.version>` 속성으로 들어갑니다. 실행하는 환경에 설치된 JDK 버전과 맞아야 합니다.

---

## 8. Dependencies (의존성)

필요한 기능을 라이브러리 묶음(starter) 단위로 추가합니다. `ADD DEPENDENCIES...` 버튼(`Ctrl + B`)으로 검색해서 추가할 수 있습니다.

| 의존성 | 분류 | 설명 |
|---|---|---|
| Spring Web | WEB | Spring MVC로 웹/REST API 애플리케이션을 만듭니다. 내장 Tomcat이 기본 서버로 포함됩니다. |
| Thymeleaf | TEMPLATE ENGINES | 서버에서 HTML을 만들어 주는 템플릿 엔진. 템플릿 파일은 `src/main/resources/templates`에 둡니다. |
| Spring Data JPA | SQL | JPA와 Hibernate로 DB 데이터를 객체처럼 다루게 해 줍니다. |
| H2 Database | SQL | 메모리에서 동작하는 가벼운 DB. 브라우저 기반 콘솔도 제공합니다. |
| Lombok | DEVELOPER TOOLS | 어노테이션으로 getter, setter, 생성자 같은 반복 코드를 줄여 줍니다. |
| Spring Boot DevTools | DEVELOPER TOOLS | 코드 변경 시 애플리케이션 자동 재시작, LiveReload 등 개발 편의 기능 |

---

## 9. 생성된 프로젝트 구조 (Maven 기준)

```
프로젝트 폴더/
├── .mvn/wrapper/              Maven Wrapper 설정
├── mvnw, mvnw.cmd             Maven Wrapper 실행 스크립트 (Linux·Mac / Windows)
├── pom.xml                    Maven 설정 파일 (의존성, Java 버전 등)
├── HELP.md                    Initializr가 만든 참고 문서
├── .gitignore, .gitattributes
└── src/
    ├── main/
    │   ├── java/com/example/demo/
    │   │   └── DemoApplication.java      애플리케이션 시작 클래스
    │   └── resources/
    │       ├── application.properties    애플리케이션 설정 파일
    │       ├── static/                   정적 파일 (css, js, 이미지)
    │       └── templates/                Thymeleaf 템플릿
    └── test/java/com/example/demo/
        └── DemoApplicationTests.java     테스트 클래스
```

- `DemoApplication.java`: `main` 메서드가 있는 시작 클래스입니다. 이 클래스를 실행하면 애플리케이션이 시작됩니다.
- `pom.xml`: 선택한 의존성이 `<dependency>`로 들어가 있습니다.
- Initializr를 쓰면 의존성 이름과 `pom.xml`의 실제 `artifactId`가 다를 수 있어서, 최종 확인은 `pom.xml`로 합니다. (예: Spring Web 선택 시 `spring-boot-starter-webmvc`가 들어가 있음)

---

## 관련 실습

- [01-hello-springboot](https://github.com/terimu/study-springboot/tree/main/01-hello-springboot): Initializr로 첫 프로젝트 생성
