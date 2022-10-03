
# code-server 사용

  1. /data/code-server/config.yaml 파일에서 암호 변경.
     
  2. code-server 접속. 포트:9995  
     reverse proxy 사용시 code.도메인 주소
  3. 테마 설정 후 메뉴 - 파일 - 파일에서 작업영역 열기에서 workspace 선택.  
     도커 안에 개발 환경 파일을 포함함.

  ![](https://cdn.discordapp.com/attachments/631112094015815681/1026565099684647053/unknown.png)

  ![](https://cdn.discordapp.com/attachments/631112094015815681/1026565642154938418/unknown.png)

  4. /root/flaskfarm/export.sh 에서 `export DOCKER_NONSTOP="true"` 값을 true로 변경 후 도커 재시작.  
    메인 프로그램이 종료되어도 도커가 종료되지 않음.


  5. 확장에서 python과 korean 설치

  ![](https://media.discordapp.net/attachments/631112094015815681/1026566077829886023/unknown.png)


  6. CTRL + SHIFT + P  누른 후 python select interpreter 선택  
  Python 3.9.14 /bin/python 선택

  ![](https://media.discordapp.net/attachments/631112094015815681/1026566714651066439/unknown.png)

  ![](https://cdn.discordapp.com/attachments/631112094015815681/1026567324410581134/unknown.png)

  7. 메뉴 - 터미널 창을 열어서 flaskfarm.sh 실행 후 4번을 눌러 백그라운드, 서비스로 돌아가는 프로세스 중지

  8. F5로 디버깅 모드 시작. (디버깅 중지는 CTRL+F5)


  9. 첫화면 "Config 확인" 버튼 클릭시 lib/system/mod_home.py 에서 처리.  
  그림과 같이 34라인에서 F9로 Breakpoint를 설정하면 버튼 클릭시 중단.  
  왼쪽 조사식을 통하여 각종 변수값 확인 가능.

  ![](https://cdn.discordapp.com/attachments/631112094015815681/1026569483499868160/unknown.png)



# 기타

  - config.yaml 에서 `debug: true` / `use_reloader: true` 를 설정하면 소스 변경시 자동으로 다시 시작한다.
  - 파일 자동 저장 기능이 켜져 있는 경우 의도하지 않게 재시작 할 수 있으니 설정 변경이 필요하다.
  - flask debug모드에서는 메인 프로세스가 실행되고, fork 된 프로세스가 실행된다.   
    즉 처음에 두 번 실행되는게 맞다.  
    reload 될 경우 다시 fork하여 실행.  
  - `reload: true`인 경우 종료나, 재시작은 동작하지 않는다.
  - 실행영역에 celery 실행 환경도 있다.  
    celery task 개발시 Flask 실행, celery 실행을 각각 해야 한다.  
   `service redis start`로 redis를 계속 켜놓는다.
  - pylance 확장은 설치 되지 않는다.
    자동완성이나 사용하지 않고 import 된 것들 표시 같은 기능은 사용할 수 없기 때문에 code-server를 주 개발 IDE로 하기에는 부족하다.
  - 기존 플러그인 수정시 폴더를 변경하거나 git 동작을 하지 않도록 해야 한다.
  - 로딩 시간 단축을 위해 사용하는 플러그인들만 로딩하도록 config.yaml 을 설정한다.
  - config.yaml 파일 위치를 지정할 수 있고, 그 안에 데이터 경로, 실행 port 지정이 가능하기 때문에 앱 실행중에도 테스트 경로로 개발 할 수 있다.
    다만, celery의 경우 redis 를 추가로 실행 해야 하기 때문에 조금 더 설정이 필요하다.



