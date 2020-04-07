### Mac
- install : `brew install nginx`
- 시작 : nginx 
- 중지 : nginx -s stop
- 재시작 : nginx -s reload
- 환경 설정 : vi /usr/local/etc/nginx/nginx.conf
```
   server {
        listen       80;
        server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        location / {
             proxy_pass http://localhost:8080;
             proxy_set_header X-Real-IP $remote_addr;
             proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
             proxy_set_header Host $http_host;
        }
```


### ubuntu
- 설치 : `sudo yum install nginx`
- 시작 : `sudo service nginx start`
- 재시작 : `sudo service nginx restart`
- 확인 : `ps -ef | grep nginx`
- 환경설정 : `sudo vi /etc/nginx/nginx.conf`
  - 위 설정된 server 이하 환경설정 복사해서 사용하기


### Reverse Proxy?
![](https://media.vlpt.us/images/minholee_93/post/f495f2ed-97eb-480c-9fa4-41f649107026/image.png)
- 현 프로젝트에서는 클라이언트의 요청을 nginx(웹서버) 80번 포트로 받아서 Springboot가 작동하는 8080포트로 넘겨주는 것을 의미하는 듯.
- mac에서 위 설정을 거쳐도 왜 8080포트 요청을 받는지 의문.

> 참고
- https://nhj12311.tistory.com/44
- https://jojoldu.tistory.com/267
- https://velog.io/@minholee_93/Nginx-Reverse-Proxy
-https://kamang-it.tistory.com/entry/WebServernginxroot%EB%94%94%EB%A0%89%ED%84%B0%EB%A6%AC-%EB%B3%80%EA%B2%BD%ED%95%98%EA%B8%B0-2
- https://joinc.co.kr/w/man/12/proxy
- https://gaumala.com/posts/2018-12-22-using-nginx-as-a-reverse-proxy-and-static-file-server.html