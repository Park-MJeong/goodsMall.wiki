**Choreography Saga 선택 이유**
- 중앙에서 트랜잭션을 관리하는 Orchestrator 방식과 달리, 서비스 간 이벤트를 통해 분산적으로 트랜잭션을 관리하여 서비스 간 느슨한 결합을 가집니다
- 약한 의존성을 기반으로 확장성이 뛰어나며, 새로운 서비스가 추가될 경우 기존 구조에 영향을 최소화합니다.

**상품 주문**
![Kafka](https://github.com/user-attachments/assets/2de76b2c-8f30-400d-86fa-89357db0b6f4)
**결제 시도 및 결제 성공**
![kafka](https://github.com/user-attachments/assets/0185fc6f-adcb-437d-9245-bf6426e09e90)
**결제 시도 및 결제 실패**
![kafka](https://github.com/user-attachments/assets/c8d78db3-d60c-488a-82d5-589f2fd9ba9d)