# 작성중
---
# Docker_Overlay_Network
Docker Swarm을 활용한 오버레이 네트워크 구축


## 트러블슈팅 🔧💥

### Worker Node가 Token 수신 실패 ⚠️
<img width="677" height="148" alt="image" src="https://github.com/user-attachments/assets/71abd1a7-325f-498a-ad51-4490cf2ff173" />

<br><br>

### 원인추론 ⛅
```bash
curl -v http://10.0.2.31:8080/worker_token.txt
# → Connection timed out
```

Manager Node에서 busybox httpd는 정상적으로 8080 포트에서 리슨 중 <br>
ufw status 확인 결과 8080/tcp 규칙이 없어서 Woker Node에서 Manager Node의 8080 포트 접근이 차단됨 <br>
Manager Node의 방화벽이 token 전달을 막고 있었음 <br>
<br>

### 해결 🌞

server1에서 8080 포트를 열어줌:
```bash
sudo ufw allow 8080/tcp
sudo ufw reload
sudo ufw status
```

정상 확인:

```bash
# local
curl http://127.0.0.1:8080/worker_token.txt

# worker node
curl http://10.0.2.31:8080/worker_token.txt
```

Worker Node에서 token이 정상 출력되면 worker.sh 실행 시 조인 성공<br>
manager.sh 의 자동 포트 차단 로직이 Worker Node가 합류하기 전에 실행됨
