## Java 에서의 TLS 핸드셰이크 정보

#### 1. 제한 사항

- C → 메모리에 직접 접근 가능, Java → JVM이 내부에서 관리하며 직접 접근 X
- 표준 JSSE 및 Bouncy Castle(BCJSSE) 확장 API 레벨에서는 현재 애플리케이션 코드 상에서 **협상 완료된 Named Group(Key Share)을 직접 반환하는 공식 Getter API를 제공하지 않습니다.**
- BCSSLSession 에 getCipherSuite() 은 있는데 getNegotiatedNamedGroup() 는 존재 X

!image.png

#### 2. 확인 방법

- openssl 클라이언트 등 외부 도구로 확인.
- 브라우저에서 키 교환 정보 확인 (개발자 도구의 보안에서 키 교환 정보 확인, 도메인은 외부 게이트웨이로 운영되며, 내부 TLS는 못 봄)

#### 3. BouncyCastle 커스텀 빌드

1. 라이브러리 클론 
    1. 소스 다운로드: `git clone https://github.com/bcgit/bc-java.git`
    2. 브랜치 이동(1.84 버전으로):    `git checkout r1rv84`

1. 소스 수정
    1. ProvTlsServer.java에 로그 추가
    2. provider/ProvTlsServer.java 의 notifyHandshakeComplete 에 로깅 추가.

!image.png

1. 빌드

```bash
cd ~/workspace/joongi/kms/custom-build/bc-java
./gradlew :tls:jar -x :prov:compileJava25Java -x :tls:compileJava25Java
```

1. 컴파일 성공 
    1. 파일 위치: 
    `~/workspace/joongi/kms/custom-build/bc-java/tls/build/libs/bctls-jdk18on-1.84.jar`

!image.png

1. kds-lite에 적용
2. JAR 복사:

```bash
cp ~/workspace/joongi/kms/custom-build/bc-java/tls/build/libs/bctls-jdk18on-1.84.jar \
   ~/workspace/joongi/kms/kds-lite/kds-java/libs/
```

1. `build.gradle`에 로컬 JAR 의존성 추가:

```
implementation files('libs/bctls-jdk18on-1.84.jar')
```

1. 기존 Maven bctls 의존성 제거 또는 exclude