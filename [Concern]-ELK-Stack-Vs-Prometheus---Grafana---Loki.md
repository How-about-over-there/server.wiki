### **ELK Stack (Elasticsearch, Logstash, Kibana)**

### **장점**:

1. **로그 중심 모니터링**:
    - ELK는 주로 **로그 데이터를 처리하고 분석하는 데 강력**합니다. Kafka consumer의 **로그 데이터를 수집하고, 검색 및 분석하는 데 유리**
    - Kafka consumer의 lag이 기록된 로그 메시지나 오류 메시지를 Kibana에서 **직관적으로 시각화가능**
    - Kafka consumer의 lag이 기록된 로그 메시지나 오류 메시지를 Kibana에서 **직관적으로 시각화**

### **단점**:

1. **실시간 성능**:
    - ELK는 실시간 모니터링보다는 **로그 분석에 더 적합해** Kafka consumer lag을 실시간으로 모니터링하려면 로그의 빈도가 높아야 하는데, 이는 성능 저하를 유발할 수 있는 단점이 있습니다.
2. **구성 및 관리 복잡성**:
    - ELK의 구성 및 관리가 복잡하고, **리소스 소모**가 크고, **스케일링에 어려움**이 있을 수 있습니다.

### **Prometheus + Grafana + Loki**

### **장점**:

1. **실시간 모니터링**:
    - **Prometheus는 시계열 데이터(Time-series data)를 효과적으로 수집, 저장, 쿼리**할 수 있어 실시간 모니터링에 좋고 Kafka consumer lag는 **지속적으로 발생하는 이벤트**로, Prometheus는 이를 **효율적으로 수집하고 모니터링**할 수 있기에 선택하였습니다.
    - Grafana와 결합하여 실시간 **대시보드를 생성**하고 **즉각적인 경고**를 받을 수 있게 설정하기 위해 선택
2. **효율적인 시계열 데이터 처리**:
    - Prometheus는 Kafka consumer의 **lag 메트릭을 시계열 데이터로 저장**하기 때문에, **long-term trend**나 **변동 패턴**을 파악하기 용이합니다.
    - Kafka exporter를 사용하여 Prometheus가 Kafka consumer의 **lag, 메시지 처리 시간, consumer group 상태** 등을 실시간으로 추적할 수 있습니다.
3. **경량화된 구성**:
    - Prometheus와 Grafana는 **경량화된 구성**을 제공하며, **쉽게 스케일링**이 가능하고, 시스템 리소스에 효율적입니다.

### **단점**:

1. **초기 설정 및 구성**:
    - Kafka Exporter와 Prometheus 설정이 찾기 어려웠고, **메트릭 수집 및 저장**에 대한 경험이 필요!!
2. **로그와 메트릭을 따로 관리**:
    - Prometheus는 **시계열 데이터**에 강하지만, **로그 데이터를 수집**하려면 Loki와 같은 별도의 시스템을 사용해야 하므로, 로그와 메트릭을 따로 관리하는 번거로움이 있을 수 있습니다.

### **Prometheus + Grafana + Loki** 선택 이유

<aside>
💡

**Prometheus + Grafana + Loki를 선택한 이유는 쿠폰 발급 API를 개발하며** 현재 Consumer lag를 실시간으로 시각화 한 것을 통해 모니터링하고 성능 최적화를 하고 있기에 선택하였습니다.

</aside>

### **Kafka Consumer Lag 모니터링에 Prometheus와 Grafana 사용의 장점**:

1. **실시간으로 lag 상태 추적**:
    - Kafka consumer lag은 실시간으로 추적하는 것이 중요하며, **Prometheus는 시계열 데이터를 효율적으로 처리**하여 **빠르게 상태를 파악**할 수 있습니다.
    - Grafana 대시보드를 사용하면 **visualization**이 쉬워지고, **consumer lag의 변화를 직관적으로 볼 수 있습니다.**
- **Kafka consumer lag을 실시간으로 추적**하려면 **Prometheus + Grafana**가 **효율적이라고 판단하였고** Kafka Exporter를 통해 메트릭을 수집하고, Grafana에서 이를 시각화하며, 실시간 알림 기능을 통해 **문제를 빠르게 파악할 수 있게 설정 하려고 합니다**
- **ELK는 로그 기반 모니터링에 강점**이 있지만, 현재 로그보다는 **실시간 모니터링과 경고 시스템**이 필요해 Prometheus와 Grafana가 **더 적합한 것 같아 선택하였습니다.**