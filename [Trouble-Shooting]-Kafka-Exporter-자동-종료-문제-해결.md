### **Kafka Exporter 초기화 문제 및 트러블슈팅**

### **1. 문제 정의**

- **현상**: Kafka Exporter가 Kafka 브로커를 찾지 못해 **종료(Crash)** 되는 문제가 발생.
- **상황**: `docker-compose`의 `depends_on` 설정으로 Kafka와의 의존성을 정의했음에도 문제가 발생.
- **원인**: `depends_on`은 **컨테이너 실행 순서만 보장**할 뿐, Kafka 브로커가 실제로 준비(healthy)되었는지를 확인하지 않음.

---

### **2. 원인 분석**

- Kafka Exporter는 Kafka 브로커가 **완전히 초기화**되고 네트워크 통신이 가능한 상태에서만 정상적으로 동작.
- Kafka 브로커가 초기화되기 전에 Kafka Exporter가 시작되면서, 브로커를 찾지 못해 연결 실패 및 종료 발생.
- `depends_on` 설정은 컨테이너의 **실제 서비스 준비 상태**를 확인하지 못하므로 문제를 해결할 수 없었음.

---

### **3. 해결 방안: Healthcheck 설정 도입**

- Kafka 컨테이너에 **healthcheck**를 추가하여, 브로커가 준비된 상태(포트 열림 및 통신 가능 여부)를 주기적으로 확인.
- Kafka Exporter는 Kafka의 health 상태를 확인한 후에만 실행되도록 설정.

### Kafka Exporter만 컨디션 설정시 에러 발생 → 아래 처럼 에러발생

- Kafka Exporter 설정 코드
    
    ```jsx
      kafka-exporter:
        image: danielqsj/kafka-exporter:latest
        container_name: haot-kafka-exporter
        depends_on:
          kafka :
            condition: service_healthy
        healthcheck:
          test: ["CMD", "nc", "-z", "kafka", "9092"] # TCP 포트 상태 체크
          interval: 1m30s
          timeout: 10s
          retries: 3
          start_period: 40s
        ports:
          - "9308:9308"
        command:
          - "--kafka.server=kafka:9092"
        networks:
          - msa-network
    ```
    

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/517ba6ab-038c-40b6-b621-cb45e014640b/image.png)

### 에러가 났던 이유는? Kafka에도 healthcheck 상태를 설정해줘야 된다!!

- kafka healthcheck 설정 코드
    
    ```jsx
        healthcheck:
          test: [ "CMD", "nc", "-z", "localhost", "9092" ] # Kafka 포트가 열려 있는지 확인
          interval: 1m
          retries: 3
          timeout: 10s
          start_period: 40s
    ```
    

### Healthy상태 확인 되면 자동으로 Kafka exporter가 시작하는 것 확인

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/368d8586-60df-4285-bbf7-5423345ec22a/image.png)

### 해결 & 결과

- **문제 해결**: Kafka Exporter가 Kafka 브로커 초기화 완료 후 실행되도록 보장하여 연결 실패 및 종료 문제 해결.
- **시스템 안정성 향상**: 의존 컨테이너의 상태를 정확히 파악함으로써, Kafka Exporter와 Kafka 간의 **서비스 초기화 신뢰성** 강화.
- **트러블슈팅 경험**: Healthcheck 설정을 통해 `depends_on`의 한계를 극복하고, Kafka 및 관련 컨테이너 간의 실행 순서를 효율적으로 제어하는 방법 습득.