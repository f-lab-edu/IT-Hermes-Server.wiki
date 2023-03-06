### Redis 도입하기

#### Redis를 도입하게 된 계기
SpringSecurity를 도입할 때, RefreshToken 처리를 고민하고, 영구적으로 저장하는 공간에 두는게 맞다고 판단하여 MySQL에서 관리하도록 했다. 리펙토링을 할 때, Redis를 쓰기로 결정했고, 결정한 이유는 다음과 같다.

- DB가 여러개가 있는 환경에 대응
- 지금은 적은 유저를 통해 관리하지만, 유저가 수십만명이 있을 경우 Map으로 관리하는 Radis 특징을 이용하는게 트랜잭션 처리속도의 이슈가 있을거라 판단
- 로드밸런싱 시 공통으로 가지고 있어야할 캐시 데이터(Refresh Token 등) 관리





#### Redis를 도입한 후 
* Redis 적용전 로그아웃 처리시간
![E271565B-7450-4372-9CFD-CE1AA712E770_4_5005_c](https://user-images.githubusercontent.com/70764912/223069244-900e9acd-eb8c-4132-82a6-5464d0aae0b8.jpeg)

* Redis 적용후 로그아웃 처리시간
<img width="1577" alt="CBBCE891-0FD5-4425-9C2A-BB694620B948" src="https://user-images.githubusercontent.com/70764912/223069292-f5c61dd0-8c09-445e-a2c7-a35d32d04d97.png">
