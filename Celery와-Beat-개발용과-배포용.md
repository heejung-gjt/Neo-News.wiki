#### 적용한 부분

- 일반 회원가입 이메일 인증에 화면 로딩을 최소화하기 위해 사용(__celery__)
- 비밀번호 찾기 인증번호 발송(__celery__)
- 일정 시간에 기사 스크래핑 작업 위해 사용(__beat__)

<br>

celery를 사용할땐 __개발용__ 과 __배포용__ 으로 나눌 수 있다   

#### 1. 개발용

RabbitMQ설치
```python
sudo apt-get install rabbitmq-server
```
로컬에서 rabbitmq 구동시키기
```python
rabbitmq-server
```

celery 인스턴스 생성
```config > celery.py```   
```python
import os
from celery import Celery
from __future__ import absolute_import, unicode_literals


os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'config.settings')
app = Celery('config', broker='amqp://', backend='rpc://', include=['user.tasks'])
app.config_from_object('django.conf:settings', namespace='CELERY')
app.autodiscover_tasks()

@app.task(bind=True)
def debug_task(self):
    print('Request: {0!r}'.format(self.request))
```

로컬에서 celery worker 실행하기
```python
celery -A config worker -l info
```

<br>

#### 2. 배포용
[docs.celeryproject.org](https://docs.celeryproject.org/en/stable/userguide/daemonizing.html#daemonizing)   
데몬으로 돌리기 위해 즉 터미널에서 직접 실행시키지 않아도 알아서 돌아가게 하기 위해서 몇가지의 파일을 작성해야 한다    

- celery가 사용할 설정 파일 
- 데몬으로 실행하기 위한 service파일     

__celery 설정 파일__     
주의할점: concurrency=8이 default값이지만 ec2 프리티어에서는 작동 안하는 무시한 상황이 벌어짐..    

```/etc/conf.d/celery```
```bash
CELERYD_NODES="w1"
CELERY_BIN="/home/ubuntu/myvenv/bin/celery"
CELERY_APP="config"
CELERYD_MULTI="multi"
CELERYD_OPTS="--time-limit=1400 --concurrency=2"

# - %n will be replaced with the first part of the nodename.
# - %I will be replaced with the current child process index
#   and is important when using the prefork pool to avoid race conditions.
CELERYD_PID_FILE="/var/run/celery/%n.pid"
CELERYD_LOG_FILE="/var/log/celery/%n%I.log"
CELERYD_LOG_LEVEL="INFO"

# you may wish to add these options for Celery Beat
CELERYBEAT_PID_FILE="/var/run/celery/beat.pid"
CELERYBEAT_LOG_FILE="/var/log/celery/beat.log"                                               
```

<br>
 
__services__ 파일     
```/etc/systemd/system/celery.service```   
```bash
[Unit]
Description=Celery Service
After=network.target

[Service]
Type=forking
User=ubuntu
Group=ubuntu
EnvironmentFile=/etc/conf.d/celery
WorkingDirectory=/srv/Neo-News
ExecStart=/bin/sh -c '${CELERY_BIN} multi start ${CELERYD_NODES} \
-A ${CELERY_APP} --pidfile=${CELERYD_PID_FILE} \
--logfile=${CELERYD_LOG_FILE} --loglevel=${CELERYD_LOG_LEVEL} ${CELERYD_OPTS}'
ExecStop=/bin/sh -c '${CELERY_BIN} multi stopwait ${CELERYD_NODES} \
--pidfile=${CELERYD_PID_FILE}'
ExecReload=/bin/sh -c '${CELERY_BIN} multi restart ${CELERYD_NODES} \
-A ${CELERY_APP} --pidfile=${CELERYD_PID_FILE} \
--logfile=${CELERYD_LOG_FILE} --loglevel=${CELERYD_LOG_LEVEL} ${CELERYD_OPTS}'
[Install]
WantedBy=multi-user.target
```

```/etc/systemd/system/celerybeat.service```   
```bash
[Unit]
Description=Celery Beat Service
After=network.target

[Service]
Type=simple
User=ubuntu
Group=ubuntu
EnvironmentFile=/etc/conf.d/celery
WorkingDirectory=/srv/Neo-News
ExecStart=/bin/sh -c '${CELERY_BIN} -A ${CELERY_APP} beat --pidfile=${CELERYBEAT_PID_FILE} --logfile=${CELERYBEAT_LOG_FILE} --loglevel=${CELERYD_LOG_LEVEL}'
Restart=always
[Install]
WantedBy=multi-user.target
```

```/lib/systemd/system/rabbitmq-server.service```   
```bash
[Unit]
Description=RabbitMQ Messaging Server
After=network.target epmd@0.0.0.0.socket
Wants=network.target epmd@0.0.0.0.socket

[Service]
Type=notify
User=rabbitmq
SyslogIdentifier=rabbitmq
NotifyAccess=all
TimeoutStartSec=3600
LimitNOFILE=65536
TimeoutStartSec=600
Restart=on-failure
RestartSec=10
ExecStart=/usr/sbin/rabbitmq-server
ExecStop=/usr/sbin/rabbitmqctl stop

[Install]
WantedBy=multi-user.target

```

#### service파일 구동
- sudo systemctl restart celery.service   # service파일 재시작
- sudo systemctl start celery.service # service파일 시작
- sudo systemctl status celery.service # service 상태
- sudo systemctl stop celery.service # service 중지   

<br>

#### 실제로 Celery가 돌아가면 동작되는 log를 볼 수 있다    
```/var/log/celery/```   

beat가 돌아간 함수, 시간, 날짜를 볼 수 있다    
```bash
cat beat.log
```

worker가 돌아간 함수, 시간, 날짜를 볼 수 있다. __beat가 돌아가는 함수와 worker를 공유해서 쓰기 때문에 스크래핑 되는 로그와 이메일 인증시 동작되는 로그가 함께 보인다.__
```bash
cat w1-1.log
```
