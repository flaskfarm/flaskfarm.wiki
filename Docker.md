# 버전

  https://hub.docker.com/repository/docker/flaskfarm/flaskfarm


  도커는 일반 버전과, 개발(용) 버전 두 개가 있다.  
  개발 버전은 일반 버전에 code-server, rclone, ffmpeg 와 같은 일부 툴들이 추가로 설치된 버전으로 nginx reverse proxy를 이용하여 연결되는 상황을 가정하여 만들어졌다.

  일반 버전으로도 설치스크립트를 통해 개발용과 동일하게 만들 수 있으니 굳이 더 크고 code-server, nginx 등이 상시 로딩되어 메모리를 더 차지하는 개발 버전을 사용할 필요는 없다.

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
flaskfarm/flaskfarm:4.0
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
flaskfarm/flaskfarm:4.0
```

  보통 `-p` 옵션으로 포트를 매핑하여 사용하는 브릿지 모드와 `--network host` 옵션으로 사용하는 호스트 모드를 많이 사용한다.

  호스트 모드는 도커 포트 그대로 호스트가 사용하기 때문에 동일한 컨테이너는 포트가 동일하기 때문에 하나씩만 호스트 모드로 사용해야 한다.
  

# Dockerfile
  * 일반

```
FROM ubuntu:22.04
LABEL maintainer="flaskfarm <flaskfarm@gmail.com>"

ARG DEBIAN_FRONTEND=noninteractive
ENV TZ                  Asia/Seoul
ENV RUNNING_TYPE   docker
COPY ./flaskfarm.sh /root
RUN chmod +x /root/flaskfarm.sh \
    && bash /root/flaskfarm.sh prepare \
    && bash /root/flaskfarm.sh install
RUN rm /root/flaskfarm.sh
    
ENV LANG                ko_KR.UTF-8
ENV LANGUAGE            ko_KR.UTF-8
ENV LC_ALL              ko_KR.UTF-8
WORKDIR /root/flaskfarm
EXPOSE 9999
ENTRYPOINT [ "/root/flaskfarm/run.sh" ]
```

  * 개발
```
FROM ubuntu:22.04
LABEL maintainer="flaskfarm <flaskfarm@gmail.com>"

ARG DEBIAN_FRONTEND=noninteractive
ENV TZ                  Asia/Seoul
ENV RUNNING_TYPE   docker
COPY ./flaskfarm.sh /root
RUN chmod +x /root/flaskfarm.sh \
    && bash /root/flaskfarm.sh prepare \
    && bash /root/flaskfarm.sh install
RUN bash /root/flaskfarm.sh install_tool
RUN rm /root/flaskfarm.sh
COPY .vscode /root/flaskfarm/.vscode
    
ENV LANG                ko_KR.UTF-8
ENV LANGUAGE            ko_KR.UTF-8
ENV LC_ALL              ko_KR.UTF-8
WORKDIR /root/flaskfarm
EXPOSE 9999
ENTRYPOINT [ "/root/flaskfarm/run.sh" ]
```


## lets

```
certbot certonly -d mydns.com -d *.mydns.com --manual --preferred-challenges dns --server https://acme-v02.api.letsencrypt.org/directory
```