# GCtest

Google Cloud Functions용 Java 11 HTTP 함수 예제 프로젝트입니다.
요청이 들어오면 간단한 텍스트("hello~~~")를 응답으로 반환합니다.

## 구성
- `src/main/java/functions/HelloWorld.java`: HTTP 함수 구현
- `src/test/java/functions/HelloWorldTest.java`: 테스트 코드
- `pom.xml`: Maven 빌드 설정
- `cloudbuild.yaml`: Cloud Build로 패키징/배포 설정

## 로컬 실행
```bash
mvn function:run -Drun.functionTarget=functions.HelloWorld
```

## 빌드
```bash
mvn package
```
