# 2026-11-29 Switch + PC 연결 ping테스트

## 구성 토폴로지

<img width="698" height="208" alt="image" src="https://github.com/user-attachments/assets/950752dc-5780-46d5-9c38-e61c1a0b9306" />



- Switch1에 PC1, PC2 연결
- PC1: 192.168.10.10/24
- PC2: 192.168.10.20/24
- PC1 -> PC2 ping 테스트 성공

## PC1 -> PC2 ping
<img width="432" height="98" alt="image" src="https://github.com/user-attachments/assets/92ab84a3-5384-41bd-8783-7078c440c6d5" />



## PC2 -> PC1 ping
<img width="434" height="82" alt="image" src="https://github.com/user-attachments/assets/d80e985e-6b0d-417b-8dc2-b71d21cf8eaa" />

## 트러블슈팅
- Cisco Packet Tracer는 `ip add [ip주소]` 명령어로 아이피를 넣지만 GNS3에서는 `ip [ip주소]`를 사용한다.

---
