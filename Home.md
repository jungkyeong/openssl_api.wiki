## 버전
1. version_001: 서명/검증, 비대칭 키 생성, 비대칭키 암호화

2. version_002: 알고리즘 다양화 
* (해시, 암,복호화 옵션화 (SHA-256,512 / ARIA 128,192,256 / AES 128,192,256))
* EC 알고리즘 추가 (서명, 검증)

3. // version_003: openssl 3.5 version add, option build

## 참고

### RSA 생성
1. 개인키 생성
* openssl genrsa -out private_key.pem 2048

2. CSR 생성
* openssl req -new -key private_key.pem -out certificate.csr -subj "/C=KR/ST=Seoul/L=Seoul/O=MyCompany/CN=keycloak.local"

3. 자체서명 인증서 생성
* openssl x509 -req -days 365 -in certificate.csr -signkey private_key.pem -out certificate.pem

### EC 생성
1. 개인키 생성
* openssl ecparam -genkey -name prime256v1 -out ec_private.pem

2. CSR 생성
* openssl req -new -key ec_private.pem -out ec.csr -subj "/C=KR/ST=Seoul/L=Seoul/O=MyCompany/CN=ec-key"

3. 자체서명 인증서 생성
* openssl x509 -req -days 365 -in ec.csr -signkey ec_private.pem -out ec_cert.pem
