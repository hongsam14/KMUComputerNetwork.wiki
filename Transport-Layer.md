# ARQ(Automatic Repeat Request)

## Stop-and-wait
sender 에서 통신정보를 보내면 receiver에서 ack or not ack를 보낸다.
1. packet loss, ack loss가 일어날 경우 ack, not ack만으로는 해결이 안됨. 그래서 타이머를 설정한다.
2. 소요시간을 고려하지 않고 timeout을 너무 짧게 설정하면 duplicate가 일어나게 됨.

## Pipelined protocols
Stop-and-wait 방식으로 패킷을 하나씩 보내는 것이 시간이 오래 걸리기 때문에 여러 패킷을 pipelining 하여 여러개(window 만큼) 보냄. (sliding window)

### Go-back-N
오류가 난 패킷부터 window size만큼 다시 보냄.
1. 전송한 패킷 중 ack가 되지 않은 가장 먼저 있는 패킷에 타이머를 걸어둔다.
2. receiver는 정상적으로 패킷을 못받을 경우, 해당 패킷이 올 때까지 받지 못한 직전의 패킷에 대한 ack을 보낸다.
(따라서 ack loss가 발생해도 패킷이 정상적으로 받은 것을 알 수 있다.)
3. receiver는 버퍼가 없다. 올바른 패킷이 오면 처리하는 구조이기 때문.

![스크린샷 2022-12-31 오후 9 37 19](https://user-images.githubusercontent.com/69339846/210136994-2f70c69f-1f1e-4da2-a5b4-2e6fcbf0b7e9.png)

![스크린샷 2022-12-31 오후 9 22 15](https://user-images.githubusercontent.com/69339846/210136602-edf5f55b-fe50-46dd-8a43-7bc3250e3490.png)

### Selective-Repeat
receiver에서 개별적인 패킷의 오류를 확인하고 ack를 보내줌.
1. sender에서 패킷별로 timeout을 관리함.
2. sender와 receiver 둘다 버퍼가 있음.
3. receiver에서는 패킷의 order를 관리한다.

![스크린샷 2022-12-31 오후 9 33 31](https://user-images.githubusercontent.com/69339846/210136914-e5b67e96-cc55-489d-b0cb-21c87950f4ea.png)

![스크린샷 2022-12-31 오후 9 33 44](https://user-images.githubusercontent.com/69339846/210136920-c62794b6-8fa0-4ca6-b971-4f5d86238bdf.png)

4. dilemma: window size < sequence number / 2 여야 한다.

# TCP Protocol

1. Full duplex data transfer: 데이터 통신을 할 때 양방향으로 데이터가 흐른다.
2. point-to-point: 하나의 sender는 하나의 receiver와 통신한다.
3. reliable, in-order byte stream: 데이터는 순서대로 넘겨지며, byte단위로 처리하기 때문에 application message를 신경쓰지 않는다.
4. pipelined: TCP congestion과 flow control이 window size를 결정한다.
5. connection-oriented: 통신을 하기 앞서 handshaking 과정을 통해 sender와 receiver의 상태를 확인한다.
6. flow controlled: sender는 receiver의 상태를 체크하며 전송량을 조절한다.

![스크린샷 2023-01-01 오후 4 24 50](https://user-images.githubusercontent.com/69339846/210163710-d0377f32-eb80-4163-9543-69ad3dd48a10.png)
