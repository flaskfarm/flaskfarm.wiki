


  * python 3.9 & pip 설치
  * virtualenv 패키지 설치  
  * 가상환경에서 flaskfarm 설치 및 실행


```
c:\work\FF>python --version
Python 3.9.13

c:\work\FF>pip install virtualenv
Requirement already satisfied: virtualenv in c:\users\soju6\appdata\local\programs\python\python39\lib\site-packages (20.16.5)
Requirement already satisfied: distlib<1,>=0.3.5 in c:\users\soju6\appdata\local\programs\python\python39\lib\site-packages (from virtualenv) (0.3.6)
Requirement already satisfied: platformdirs<3,>=2.4 in c:\users\soju6\appdata\local\programs\python\python39\lib\site-packages (from virtualenv) (2.5.2)
Requirement already satisfied: filelock<4,>=3.4.1 in c:\users\soju6\appdata\local\programs\python\python39\lib\site-packages (from virtualenv) (3.8.0)

c:\work\FF>virtualenv .venv
created virtual environment CPython3.9.13.final.0-64 in 1303ms
  creator CPython3Windows(dest=C:\work\FF\.venv, clear=False, no_vcs_ignore=False, global=False)
  seeder FromAppData(download=False, pip=bundle, setuptools=bundle, wheel=bundle, via=copy, app_data_dir=C:\Users\soju6\AppData\Local\pypa\virtualenv)
    added seed packages: pip==22.2.2, setuptools==65.3.0, wheel==0.37.1
  activators BashActivator,BatchActivator,FishActivator,NushellActivator,PowerShellActivator,PythonActivator

c:\work\FF>.venv\Scripts\activate

(.venv) c:\work\FF>pip install --upgrade FlaskFarm
Collecting FlaskFarm
  Downloading FlaskFarm-0.0.2.1-py3-none-any.whl (657 kB)
    ...........
Collecting importlib-metadata>=4.4
  Downloading importlib_metadata-5.0.0-py3-none-any.whl (21 kB)
Collecting zipp>=0.5
  Using cached zipp-3.8.1-py3-none-any.whl (5.6 kB)
Installing collected packages: pytz, zipp, Werkzeug, urllib3, tzdata, Six, pyyaml, pycryptodome, markupsafe, itsdangerous, idna, greenlet, colorama, charset-normalizer, certifi, SQLAlchemy, requests, pytz-deprecation-shim, python-engineio, Jinja2, importlib-metadata, click, tzlocal, python-socketio, markdown, Flask, discord-webhook, Flask-SQLAlchemy, Flask-SocketIO, Flask-Markdown, Flask-Login, Flask-Cors, apscheduler, FlaskFarm
Successfully installed Flask-1.1.1 Flask-Cors-3.0.8 Flask-Login-0.4.1 Flask-Markdown-0.3 Flask-SQLAlchemy-2.5.1 Flask-SocketIO-4.3.1 FlaskFarm-0.0.2.1 Jinja2-2.10.1 SQLAlchemy-1.4.41 Six-1.16.0 Werkzeug-0.16.1 apscheduler-3.9.1 certifi-2022.9.24 charset-normalizer-2.0.12 click-8.1.3 colorama-0.4.5 discord-webhook-0.17.0 greenlet-1.1.3 idna-3.4 importlib-metadata-5.0.0 itsdangerous-2.0.1 markdown-3.4.1 markupsafe-2.0.1 pycryptodome-3.15.0 python-engineio-3.13.2 python-socketio-4.6.0 pytz-2022.4 pytz-deprecation-shim-0.1.0.post0 pyyaml-6.0 requests-2.26.0 tzdata-2022.4 tzlocal-4.2 urllib3-1.26.12 zipp-3.8.1

python -m flaskfarm --config c:\work\ff\config.yaml
[MAIN] gevent not installed!!
[2022-10-04 16:38:18,151|INFO|framework|C:\work\FF\.venv\lib\site-packages\flaskfarm\lib\framework\scheduler.py:28] SCHEDULER start..
[2022-10-04 16:38:18,155|ERROR|framework|C:\work\FF\.venv\lib\site-packages\flaskfarm\lib\framework\init_main.py:130] CELERY!!!
[2022-10-04 16:38:18,155|ERROR|framework|C:\work\FF\.venv\lib\site-packages\flaskfarm\lib\framework\init_main.py:131] Exception:No module named 'celery'
[2022-10-04 16:38:18,156|ERROR|framework|C:\work\FF\.venv\lib\site-packages\flaskfarm\lib\framework\init_main.py:132] Traceback (most recent call last):
  File "C:\work\FF\.venv\lib\site-packages\flaskfarm\lib\framework\init_main.py", line 95, in __init_celery
    from celery import Celery
ModuleNotFoundError: No module named 'celery'

C:\work\FF\.venv\lib\site-packages\apscheduler\util.py:436: PytzUsageWarning: The localize method is no longer necessary, as this time zone supports the fold attribute (PEP 495). For more details on migrating to a PEP 495-compliant implementation, see https://pytz-deprecation-shim.readthedocs.io/en/latest/migration.html
  return tzinfo.localize(dt)
[2022-10-04 16:38:18,397|DEBUG|framework|C:\work\FF\.venv\lib\site-packages\flaskfarm\lib\framework\init_plugin.py:97] []
[2022-10-04 16:38:18,397|DEBUG|framework|C:\work\FF\.venv\lib\site-packages\flaskfarm\lib\framework\init_plugin.py:189] mod plugin_load error!!
[2022-10-04 16:38:18,398|DEBUG|framework|C:\work\FF\.venv\lib\site-packages\flaskfarm\lib\framework\init_plugin.py:265] ### plugin_load threading all start.. : 0
[2022-10-04 16:38:18,407|INFO|framework|C:\work\FF\.venv\lib\site-packages\flaskfarm\lib\framework\init_main.py:191] ### LAST
[2022-10-04 16:38:18,407|INFO|framework|C:\work\FF\.venv\lib\site-packages\flaskfarm\lib\framework\init_main.py:192] ### PORT: 9999
[2022-10-04 16:38:18,407|INFO|framework|C:\work\FF\.venv\lib\site-packages\flaskfarm\lib\framework\init_main.py:193] ### Now you can access App by webbrowser!!
 * Serving Flask app "framework.init_main" (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
```

설정된 포트로 웹 접속

# 기타

  * 최소 패키지만 설치된다.  
    보통 termux, entware 등 제한된 환경에서도 제공되는 패키지만 포함된다.
  * 추가 패키지는 아래 명령으로 설치해준다.  
  `pip install -r C:\work\FF\.venv\lib\site-packages\flaskfarm\files\requirements_major.txt` 
  * celery 실행은 새창에서 아래 명령을 수정하여 사용  
  `celery -A flaskfarm.main.celery worker -l info -P gevent --config_filepath=C:\work\FF\config.yaml --running_type=native`  
  config.yaml 에서 `use_celery=true`로 설정

  * 업데이트도 pip로 수행  
  `pip install --upgrade FlaskFarm'
  