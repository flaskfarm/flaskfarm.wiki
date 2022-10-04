
VS Code를 통해 원격 서버에 ssh 접속 후 원격 서버에서 실행되고 있는 컨테이너에 접속하여 개발한다.

윈도우 기준 docker desktop 프로그램을 설치하고, VS Code에서는 Remote 개발 확장과 Docker 확장을 설치한다.


1. 도커가 실행되고 있는 호스트에 ssh 접속을 할 수 있도록 설정한다.  
   보통 `ssh -i key.pem ubuntu@mydns.com` 형태로 사용

2. CTRL+SHIFT+P -> ssh 입력 -> `원격-SSH:호스트에 연결` 선택  
   `SSH 호스트 구성` -> `.ssh\config` 선택

3. 본인 환경에 맞게 config 파일 설정 
```
  Host 표시이름
    HostName mydns.com
    User ubuntu
    IdentityFile C:\key.pem
```

4. 설정된 호스트에 연결해주면 새로운 VS Code 창이 뜨면서 SSH 접속이 완료된다.  
  이제 원격지에서 실행되고 있는 컨테이너에 접속한다.

![](https://cdn.discordapp.com/attachments/631112094015815681/1026699186344837181/unknown.png
)

![](https://cdn.discordapp.com/attachments/631112094015815681/1026699492965228654/unknown.png)


6. workspace 파일을 열어주고 container에서 python 확장을 설치하게 되면 code-server 환경과 동일해지면서 VS Code 전체 기능을 사용할 수 있게 된다.

![](https://cdn.discordapp.com/attachments/631112094015815681/1026704491573170196/unknown.png)



# 기타

  - pylance 확장을 설치하여 사용하는게 좋다.
  - 중단점에서 `Uncaught Exceptions` 체크해제한다.


컨테이너 선택


![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()


https://cdn.discordapp.com/attachments/631112094015815681/1026699186344837181/unknown.png


![](https://cdn.discordapp.com/attachments/631112094015815681/1026699186344837181/unknown.png)


