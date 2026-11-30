# 2026-11-30 Vlan 나누기

## 구성 토폴로지

<img width="427" height="245" alt="image" src="https://github.com/user-attachments/assets/7e8a64c6-ba77-4058-8db0-8e286578e676" />

영업부와 개발부를 나누기 위해 반대편 pc를 추가했다.

## 아이피 구성
PC	| VLAN |	IP
----| -----| --------------
PC1	| 10	| 192.168.10.10
PC2	| 10	| 192.168.10.20
PC3	| 20	| 192.168.20.10
PC4	| 20	| 192.168.20.20

## Vlan
<img width="691" height="488" alt="image" src="https://github.com/user-attachments/assets/4216be03-8be0-4d64-abbc-198d31b8495b" />

## Vlan간 핑 테스트
## 같은 Vlan

### PC1 --> PC2
<img width="435" height="143" alt="image" src="https://github.com/user-attachments/assets/86632041-14f3-42ca-9d34-d7692b14dfad" />

### PC3 --> PC4
<img width="460" height="150" alt="image" src="https://github.com/user-attachments/assets/ae946b98-4d55-413c-9fb5-bf453126d186" />


## 다른 Vlan

### PC1 --> PC3, PC4
<img width="307" height="123" alt="image" src="https://github.com/user-attachments/assets/ad4f5df0-5996-4d91-b7a6-a451e2980014" />

### PC3 --> PC1, PC2
<img width="344" height="122" alt="image" src="https://github.com/user-attachments/assets/287fb8f1-d424-45ec-8f0a-02517d4f12bc" />

# 트러블슈팅
- Cisco Packet Tracer와 달리 명령어가 아니라 스위치의 Configuration에서 vlan 을 직접 나눠야 하는 점이 헷갈렸다.
- vlan간 핑 테스트시 `no gwteway found`는 서로 연결해 줄 라우터가 존재하지 않기 때문에 발생한 결과이다.

