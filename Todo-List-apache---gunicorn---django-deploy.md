### cloud ubuntu server에 Nginx + gunicorn으로 배포하기

- 참고 : https://wikidocs.net/6601

- 가상환경 준비

  ```bash
  cd ~
  git clone https://github.com/SINHOLEE/todo-list-django.git
  cd todo-list-django
  python3 -m venv venv
  source venv/bin/activate
  (venv)
  ```

  

- 구니콘 소켓 전용 run 폴더 생성

  ```bash
  // 프로젝트 저장소 생성
  mkdir run
  sudo chown ubuntu:www-data run  // run이라는 폴더에는 www-data접근을 허용한다 뭐 이런의미
  
  ```

  

- 의존성 설치

  ```bash
  pip install -r requirement.txt
  pip install gunicorn
  ```

  

- migration

  ```bash
  python manage.py makemigrations
  python manage.py migrate
  ```

  

- `python manage.py --settings=config.settings.development` 매번 쓰기 귀찮을때 쓰는 설정

  ```bash
  export DJANGO_SETTINGS_MODULE=config.settings.development
  
  // 배포버전은 config.wsgi.py에서 config.settings.production 으로 바꾸면 된다.
  ```

  

- 구니콘 구동 테스트

  ```bash
  gunicorn --bind 0.0.0.0:8000 config.wsgi:application
  
  // 아래와 같은 로그나 나온다. 
  [2020-08-24 13:58:31 +0900] [14312] [INFO] Starting gunicorn 20.0.4
  [2020-08-24 13:58:31 +0900] [14312] [INFO] Listening at: http://0.0.0.0:8000 (14312)
  [2020-08-24 13:58:31 +0900] [14312] [INFO] Using worker: sync
  [2020-08-24 13:58:31 +0900] [14315] [INFO] Booting worker with pid: 14315
  
  // 테스트 종료를 원하면 컨트롤 + c키를 누르면 된다.
  // 왜 deactivate를 입력해도 취소가 되지 않지?
  ```



- 서비스 등록 스크립트 생성 

  - 이게 daemon으로 돌리기 위한 스크립트 인가? 

  ```bash
  sudo vi /etc/systemd/system/gunicorn.service
  
  // vi 안에서
  
  [Unit]
  Description=gunicorn daemon
  After=network.target
  
  [Service]
  User=ubuntu
  Group=www-data
  WorkingDirectory=/home/ubuntu/todo-list-django
  ExecStart=/home/ubuntu/todo-lost-django/venv/bin/gunicorn \
          --workers 3 \
          --bind unix:/home/ubuntu/todo-list-djnago/run/gunicorn.socket \
          config.wsgi:application
  
  [Install]
  WantedBy=multi-user.target
  
  ```

  - workers? 프로세스? 스레드? 뭔가 3개까지 돌리겠다는 뜻인가? 3가 무슨의미지
  - --bind는 `gunicorn --bind 0.0.0.0:8000 config.wsgi:application` 이걸로 봐서는 `route binding`에 관련된 선언같은데 잘 모르겠다.

- 구니콘 서비스 등록 및 서비스 구동 확인

  ```
  sudo systemctl start gunicorn
  sudo systemctl enable gunicorn
  systemctl status gunicorn
  
  // reload
  sudo systemctl daemon-reload
  sudo systemctl restart gunicorn
  ```

  

- 현재 gunicorn daemon실행시 아래와 같이 뜨는 이유 예상

  ```bash
   gunicorn.service - gunicorn daemon
     Loaded: loaded (/etc/systemd/system/gunicorn.service; enabled; vendor preset: enabled)
     Active: failed (Result: exit-code) since Mon 2020-08-24 15:11:10 KST; 47s ago
    Process: 2286 ExecStart=/home/ubuntu/django_todolist/venv/bin/gunicorn --workers 3 --bind unix:/home/ubuntu/django_tod
   Main PID: 2286 (code=exited, status=200/CHDIR)
  
  Aug 24 15:11:10 my-test-instance systemd[1]: Started gunicorn daemon.
  Aug 24 15:11:10 my-test-instance systemd[2286]: gunicorn.service: Changing to the requested working directory failed: No
  Aug 24 15:11:10 my-test-instance systemd[2286]: gunicorn.service: Failed at step CHDIR spawning /home/ubuntu/django_todo
  Aug 24 15:11:10 my-test-instance systemd[1]: gunicorn.service: Main process exited, code=exited, status=200/CHDIR
  Aug 24 15:11:10 my-test-instance systemd[1]: gunicorn.service: Failed with result 'exit-code'.
  ```

  1. dev, product 환경을 구분하면서 setting.development로 환경을 부여해야하는데 그게 꼬여버림
     - 하지만 `export DJANGO_SETTINGS_MODULE=config.settings.development` 명령을 준 상태로 실행하기도 해보고, config/wsgi.py에 `os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'config.settings.development')`설정을 주는것도 해보았지만 똑같이 문제.
  2. `gunicorn.service: Changing to the requested working directory failed: No such file or directory` 오류를 기반으로 프로젝트 디렉토리가 꼬였다고 가정해보았다. 결과론적으론 이 접근이 맞았다. 새로운 폴더에 클론을 하고, 한 뎁스를 낮추니 정상적으로 구니콘이 동작하였다.!!!

- Nginx 설치

  ```bash
  sudo apt-get update
  sudo apt-get install nginx
  ```

- Nginx - guicorm - django를 연결하기 위한 설정

  ```bash
  sudo vi /etc/nginx/sites-enabled/todo-list-django
  
  // bash 안
  
  server {
      listen 80;
      server_name 1.201.161.193;
  
      charset utf-8;
  
      location = /favicon.ico { access_log off; log_not_found off;}
  
      location /static/ {
          root /home/ubuntu/todo-list-django;
      }
  
      location / {
          include proxy_params;
          proxy_pass http://unix:/home/ubuntu/todo-list-django/run/gunicorn.socket;
  
      }
  }
  
  // 여기서 바로 socket/todolist로 설정하고 싶은데 어떻게 해야하지?
  ```

  설정은 https://wikidocs.net/6601와 https://soyoung-new-challenge.tistory.com/62를 참고함

- production버전으로 배포하려고 할때 문제

  - 현재 돌아가고 있는 db의 ip와, nginx가 잡고있는 ip가 같아서 충돌이 일어나는거로 판단됨

    근거: https://stackoverflow.com/questions/51525710/nginx-failed-to-start-a-high-performance-web-server-and-a-reverse-proxy-server 해당 url을 참고했던거로 기억하는데 아닌가? 여기선 port번호가 겹친다고만 하는데... 

    online-shopping web server 설정이 있었을때 똑같은 오류가 있었고, 그 설정을 지웠더니 문제가 사라졌던거로 기억.

  - 위의 문제 해결... 그냥 localhost/todolist를 해야하는데 debug=False여서 몰랐던거...ㅎㅎㅎㅎ



- /etc/nginx/sites-available/에도 똑같이 생성 왜??

  ```bash
  sudo ln -s /etc/nginx/sites-enabled/todo-list-django /etc/nginx/sites-available/
  ```

- nginx 설정 문법 검사 및 재기동

  ```
  sudo nginx -t
  sudo systemctl restart nginx
  
  ```

  

- 방화벽 해제

  ```
  sudo ufw delete allow 8000
  sudo ufw allow 'Nginx Full'
  
  // 이건 하긴 했는데 흠....
  ```

  