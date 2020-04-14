# mysql 연동하기 

## mysql 설치하기

    $ sudo apt-get update
    $ sudo apt-get install mysql-server

## 최초 접속 후 우분투 패키지 업그레이드 및 한글 설정

    $ sudo apt-get update
    $ sudo apt-get upgrade
    $ sudo apt-get install language-pack-ko
    $ sudo locale-gen ko_KR.UTF-8

## 이어서 한글 로케일 설정

    $ locale
    $ sudo -i
    $ cat << 'EOF' > /etc/default/locale
    LANG="ko_KR.UTF-8"
    LANGUAGE="ko_KR:ko:en_US:en"
    EOF

bash 재시작 후 확인

    $ locale

utf8로 설정 됐는지 확인하기 

    mysql> status 

## utf-8 설정하기 (2차 시도)

    !includedir /etc/mysql/conf.d/
    !includedir /etc/mysql/mysql.conf.d/

- `!includedir` 은 지정된 디렉토리의 모든 cnf 파일을 읽는다는 의미임
- `my.cnf`가 아니라 `!includedir /etc/mysql/mysql.conf.d` 수정
- 결론적으로 utf8mb4로는 변경이 안됨. utf8로 했음
- `/ect/mysql/mysql.conf.d` 폴더 안의 `mysqld.cnf`  파일 내용을 아래와 같이 수정함

    [client]
    default-character-set=utf8
    [mysql]
    default-character-set=utf8
    [mysqld]
    collation-server = utf8_unicode_ci
    init-connect='SET NAMES utf8'
    character-set-server = utf8

출처: Jay

## user 생성하기

    CREATE USER ‘userID’@’%’ IDENTIFIED BY ‘user_password’ // 외부 접근 허용

    CREATE USER ‘userID’@’localhost’ IDENTIFIED BY ‘user_password’; // localhost 내부만 사용할 때

## user 권한 설정하기

- grant all privileges on *.* to 'userID'@'%';
    - 사용자에게 모든 DB 모든 테이블에 모든 권한 부여(거의 루트계정)
- grant all privileges on DBname.* to 'userID'@'%';
    - 사용자에게 특정 DB에 대한 모든 권한 부여
- grant select, insert, update on DBname.* to 'userID'@'%';
    - 사용자에게 특정 DB에 대한 select,insert,update 권한 부여

# spring boot 와 mysql 연동하기

 

    //build.gradle 
    compile group: 'mysql', name: 'mysql-connector-java', version: '8.0.11'

    //application.yml
    
    driverClassName: com.mysql.cj.jdbc.Driver
        url: jdbc:mysql://{ip}:3306/{db}?autoReconnect=true&useSSL=false&useUnicode=true&characterEncoding=utf8
        username:
        password: 
        schema: classpath:schema.sql
        data: classpath:data.sql
        initialization-mode: always

## SSL(Secure Sockets Layer) 이란?

로그인 할 때 여러 사이트에서 같은 아이디와 비밀번호를 사용하면, 한 사이트의 아이디와 비밀 번호만 알면 다른 사이트 해킹이 가능하다. 

각 사이트는 이런 특성을 알기 때문에 사이트마다 아이디와 비밀번호를 암호화시켜 개인정보를 보호하도록 하고 있다. 이를 도와주는 것이 바로 SSL이다. 

SSL은 또한 웹 서버 인증, 서버 인증이라고 불리는데, 클라이언트와 서버 간의 통신을 제 3자가 보증 해주는 전자화된 문서다. 클라이언트가 서버에 접속한 직후에 서버는 클라이언트에게 이 인증서 정보를 전달한다. 클라이언트는 이 인증서 정보가 신뢰할 수 있는 것인지 검증한 후에  다음 절차를 수행한다. 

 mysql의 쿼리를 날릴 때 SSL을 사용하지 않으면, 쿼리 문장이 노출된다. 이렇게 하면 로그인할 때 비밀번호가 들어간 쿼리도 노출된다! 

근데 SSL을 사용한다고 이렇게 적어 두면 알아서 SSL 인증을 해서 보내주는건가??