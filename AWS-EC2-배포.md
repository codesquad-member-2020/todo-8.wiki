### EC2 기본 설정

- EC2, ubuntu 18.04 사용
  - Amazon ubuntu는 조금 특이..?
- Nginx 설치
- reverse proxy 설정 (From Dion)
  ```
       location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        location /api/ {
                rewrite ^/api(/.*)$ $1 break; # url에서 api 뒤에 있는 URL을 전부 그대로 사용.
                # ip/api/blahblah로 들어온 요청은 ip/blahblah로 Spring에 전달됩니다.
                proxy_pass http://localhost:8080;
        }
  ```
- git clone -b master --single-branch... ./gradlew build, nohup java -jar.. &
  - 가능하면 이부분 스크립트로 만들어보기
- 해당 유저로 local에서 연결해보기 (datagrip사용)

### MySQL
- character set UTF-8 세팅
- database todo 생성
- 우선 root 유저로 사용하자
- https://github.com/jojoldu/springboot-webservice/blob/master/tutorial/8_%EC%9A%B4%EC%98%81%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95.md

> 참고
- https://daddyprogrammer.org/post/2348/aws-ec2-install-nginx-mariadb/
- https://gist.github.com/sshymko/63ee4e9bc685c59a6ff548f1573b9c74
- https://jojoldu.tistory.com/261
- https://wlsufld.tistory.com/22
- https://www.lesstif.com/dbms/mysql/mysql-rhel-centos-ubuntu
- https://hongsii.github.io/2017/10/15/mysql-%ED%95%9C%EA%B8%80-%EA%B9%A8%EC%A7%90-%EB%AC%B8%EC%A0%9C/
