# 기본
```
docker run -d \
  --name flaskfarm \
  -p 8080:9999 \
  -v /home/ff:/data \
flaskfarm/flaskfarm:4.0
```


# 권장
```
docker run -d \
--name ff \
-p 9991-9999:9991-9999 \
-v /home/ff:/data \
-v /:/host \
-v /mnt:/mnt \
--privileged \
flaskfarm/flaskfarm:4.0-dev
```

  * -v /:/host   
    호스트 파일에 접근할 경우가 생기는데 볼륨 매핑이 되어 있지 않으면 도커를 다시 생성 해야 한다.   
    미리 매핑해 놓는 게 여러모로 편하다.

  * -v /mnt:/mnt  
    호스트 마운트 폴더를 같은 경로로 사용한다.  
    /host/mnt 로 사용 가능하지만 파일처리 같은 경우 동일한 경로로 처리하는 게 좋다.

  * --privileged  
    시스템 자원에 접근할 경우 필요하다.


# 호스트 모드
```
docker run -d \
--name ff \
--network host \
-v /home/ff:/data \
-v /:/host \
-v /mnt:/mnt \
--privileged \
flaskfarm/flaskfarm:4.0-dev
```

  보통 `-p` 옵션으로 포트를 매핑하여 사용하는 브릿지 모드와 `--network host` 옵션으로 사용하는 호스트 모드를 많이 사용한다.

  호스트 모드는 도커 포트 그대로 호스트가 사용하기 때문에 동일한 컨테이너는 포트가 동일하기 때문에 하나씩만 호스트 모드로 사용해야 한다.
  

