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

## 종료하기
```bash
세미풀 종료
$ cd ~/zny-nomp/ && forever stop init.js
```

## (옵션) 비트제니 데몬 시작 및 종료: 안해도됨
```
비트제니데몬시작 (시간좀 걸림)
$ ~/bitzeny/src/bitzenyd -daemon

비트제니데몬 !!종료!! (시간 오래걸릴수도 있음) 가급적 종료하지 말것. 딱히 이유없음
$ killall bitzenyd
```