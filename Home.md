Welcome to the zny-nomp wiki!

공용서버 사용방법

공동개발서버
http://149.28.30.155:8080/

세미풀 로케이션
```
~/zny-nomp/website
```

## 시작하기
```bash
세미풀 시작
$ cd ~/zny-nomp/ && forever start init.js
```
다음과같이 시작됨
```
warn:    --minUptime not set. Defaulting to: 1000ms
warn:    --spinSleepTime not set. Your script will exit if it does not stay up for at least 1000ms
info:    Forever processing file: init.js
```

## 종료하기
```bash
세미풀 종료
$ cd ~/zny-nomp/ && forever stop init.js
```

다음과같이 종료됨
```
info:    Forever stopped process:
    uid  command                                         script  forever pid   id logfile                       uptime       
[0] HxZb /home/share/.nvm/versions/node/v8.11.1/bin/node init.js 20285   20291    /home/share/.forever/HxZb.log 0:0:0:17.789
```

## (옵션) 세미풀 로그확인
자동로그파일명확인 
```
$ forever list
```

다음과같이 출력된다. `파일명.log` 경로 및 파일명 확인
```js
info:    Forever processes running
data:        uid  command                                         script  forever pid   id logfile                       uptime      
data:    [0] KhYF /home/share/.nvm/versions/node/v8.11.1/bin/node init.js 20425   20431    /home/share/.forever/파일명.log 0:0:9:25.41
```

로그출력: 상황종료는 `Ctrl+C`로 안전하게 탈출가능
```bash
$ tail -f /home/share/.forever/파일명.log
```

## (옵션) 비트제니 데몬 시작 및 종료: 안해도됨
```
비트제니데몬시작 (시간좀 걸림)
$ ~/bitzeny/src/bitzenyd -daemon

비트제니데몬 !!종료!! (시간 오래걸릴수도 있음) 가급적 종료하지 말것. 딱히 이유없음
$ killall bitzenyd
```