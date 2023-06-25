# 문제상황
- 프론트엔드와 통신하는 과정에서 프론트엔드는 Https 을 사용하고 백엔드에서는 Http를 사용하여 Error가 발생했었습니다
- Http -> Https로 변경할 필요가 있습니다

## 과정
### 1. 도메인주소 발급
- 무료로 https를 적용하는 `let's encrypt`을 사용하려고 합니다
- 이를 사용하기 위해서는 ec2의 임시도메인주소가 아닌 따로 발급받은 도메인 주소가 필요합니다
### 2. nginx 설치
- ec2 인스턴스에 접속하여 nginx를 설치합니다
```
sudo apt update
sudo apt install nginx
```
### 3. 서버 블록 설정
```
sudo mkdir -p /var/www/{도메인이름}/html
sudo chown -R $USER:$USER /var/www/{도메인이름}/html
sudo chmod -R 755 /var/www/{도메인이름}
sudo vi /etc/nginx/sites-available/{도메인이름}
```
- 백엔드로 요청이 들어오면 80번포트(기본)로 요청을 받는데, 이를 8080으로 전달해주는 코드를 아래와 같이 작성합니다
```
server {
        listen 80;
        listen [::]:80;

        root /var/www/example.com/html;
        index index.html index.htm index.nginx-debian.html;

        server_name example.com www.example.com;

				location / {
								#try_files $uri $uri/ =404; 주석처리
                proxy_pass http://localhost:8080;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
                proxy_set_header Host $http_host;
        }
}
```
- 위의 파일을 아래 폴더와 연결
```
sudo ln -s /etc/nginx/sites-available/{도메인이름} /etc/nginx/sites-enabled/
```
- nginx설정이 잘됐는지를 확인하고 실행합니다
```
sudo nginx -t
sudo service nginx restart
```
### 4. Certbot 설치
- Let’s Encrypt를 사용하여 SSL 인증서를 얻기 위해서는 우분투 서버에 Certbot 클라이언트를 설치해야 합니다.
```
sudo add-apt-repository ppa:certbot/certbot
sudo apt install python-certbot-nginx
```
### 5. SSL인증서가져오기
```
sudo certbot --nginx -d {도메인이름}
```
- 이메일 주소 입력하고, 서비스 약관에 동의해야하는 절차를 수행하면 됩니다.