https://multicloud.tistory.com/m/84
### Push vs. Pull
InfluxDB는 Push 기반 시스템. 실행중인 응용프로그램이 데이터를 모니터링 시스템에 push.  
Prometheus는 Pull 기반 시스템. 주기적으로 실행중인 응용 프로그램에서 메트릭 값을 가져온다.

Prometheus로 pulling하는 방법을 중앙에서 제어 가능. Prometheus 서버의 구성을 조정하는 것만으로 매분마다 풀링 전환 가능.  
InfluxDB를 사용하면 메트릭을 얼마나 자주 Push해야하는지에 대한 변경으로 모든 애플리케이션 재배포해야.  
또한, Prometheus Pull 메서드를 사용하면 Prometheus가 응용 프로그램의 실행 여부를 모니터링하는 합성 "UP" 메트릭을 만들고 제공가능. 수명이 짧은 애플리케이션의 경우 Prometheus에는 푸시게이트웨이가 있다.

### 데이터 저장소
InfluxDB는 메트릭 값과 인덱스 모두에 대해 모놀리식 데이터베이스 사용.  
Prometheus는 지표에 대해 LevelDB를 사용하지만 각 측정 항목은 자체 파일에 저장된다.

둘 다 키 / 값 데이터 저장소를 사용하지만 키 스토어를 사용하는 방법은 매우 다르며 제품의 성능에 영향을 미친다. InfluxDB가 더 느림! Prometheus보다 훨씬 많은 디스크 공간 차지!  

**업데이트**: Prometheus는 몇 초만에 시작, 반면 InfluxDB는 색인을 유효화하거나 다시 작성하는 동안 정기적으로 5분이 걸리고 전체 프로세스 중에 데이터를 수집하지 않는 등 시작 시간에 관한 또 다른 데이터 저장소 관련 문제가 있음.

### CPU
아마도 데이터 저장소의 효율성과 밀접한 관련이 있는 InfluxDB는 실행중인 서버를 최대한으로 늘려가고 있었지만 Prometheus는 동일한 인스턴스에서 최대 0.2개의 로드를 넘었다.

### 검색어 언어
InfluxDB는 SQL의 변형 사용. Prometheus는 실질적으로 보다 간단하고 직접적인 쿼리 모델 사용!  
예  
InfluxDB: SELECT * FROM "cpu_load_short" WHERE "value" > 0.9  
Prometheus: cpu_load_short > 0.9

### 설정
InfluxDB: 설정파일 & SQL 명령 혼합  
Prometheus: 텍스트 파일 사용  

Prometheus 설정은 간단히 YAML 파일이며, 전체 설정은 파일을 통해 이루어진다. InfluxDB를 사용하면 예를 들어 메트릭스를 저장할 명명된 데이터베이스를 생성하는 등의 구성 중 일부가 실제로 수행되는 것을 우려해야 한다. 또한, Prometheus는 15일 동안만 데이터를 저장하는 것이 기본이고, InfluxDB는 모든 데이터를 영구적으로 저장하는 것이 기본이며, 모든 데이터를 영구적으로 저장하지 않으려면 데이터가 보존되는 방법을 제어하기 위해 서버로 전송하는 SQL 명령 생성해야 한다.