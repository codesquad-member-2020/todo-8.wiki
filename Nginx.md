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


> 참고
- https://nhj12311.tistory.com/44
- https://jojoldu.tistory.com/267