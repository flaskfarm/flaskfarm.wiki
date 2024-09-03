

## termux 설치
  https://f-droid.org/ko/packages/com.termux/   
  0.118.1 버전으로 테스트   
  apk 파일 기기에 복사 후 설치


## 스크립트 다운로드
```
# 다운로드
curl -fsSL -o ff.sh https://raw.githubusercontent.com/flaskfarm/flaskfarm_support/main/files/termux/ff.sh

# 권한설정
chmod 777 ff.sh

# 실행
./ff.sh
```
실행 후 Z를 눌러 스크립트 업데이트.  이후에는 ff로 실행

## 설치
<img src="https://i.imgur.com/BA1VoIv.png" width="20%" height="20%" />

- 0 입력. 권한 설정 및 중간에 엔터 한번 입력할 수 있음
- 1 입력. 20분~30분 정도 소요
- 32bit 커널은 설치 후 5번을 눌러서 32bit so 파일 적용되도록 설정.   


## 실행

- 초기 실행시에는 에러 로그를 확인하기 ff 메뉴에서 foreground로 실행.   
- 이후에는 termux 종료 후 재시작시 백그라운드로 실행.   
- 설정 - 시스템툴 - 비동기 작업(celery) - 시작시 celery 실행 Off로 변경 후 저장
- ddns 설정



## 활용

<img src="https://i.imgur.com/Dr1b47W.png" width="70%" height="70%" />

SinaPlayer, Topplay, Tivimate에서 http://localhost:9999/alive/api/m3u 으로 사용
