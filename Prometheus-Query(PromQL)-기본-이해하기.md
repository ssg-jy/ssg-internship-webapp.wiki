http://10.203.7.88:3000/d/9CHbCauWz/teseuteu-jeongyun
0. 프로메테우스 -> 그라파나 (그라파나 대시보드 구성)
1. 프로메테우스 쿼리(PromQL)
https://devthomas.tistory.com/15  

Data Model
먼저 Prometheus에서 metric을 출력하는 형태
<매트릭 이름>{<레이블 키>=<레이블 값>, <레이블 키>=<레이블 값> ...}<매트릭 값>[<timestamp>]

DataType Metric 값의 타입  
4가지로 분류  
* Instant vector - a set of time series containing a single sample for each time series, all sharing the same timestamp
* Range vector - a set of time series containing a range of data points over time for each time series
* Scalar - a simple numeric floating point value
* String - a simple string value; currently unused

**Selector**  
> item_error_count{url="http://local-po.ssgadm.com/cp/itemEdit/itemMain"}  
원하는 레이블 조건으로 instant vector 검색 가능.

> sum by (url, expMsg) (item_error_count)  
item_error_count를 url과 expMsg로 group by 하여 합산해 보여줍니다.


2. Vue.js
현재 itemMain.jsp 상품정보등록 화면에 vue.js 가 적용되어있다.  
vue 에러 모니터링 도구 rollbar가 뭔지 설명.  
https://rollbar.com/blog/error-tracking-vue-js/  
https://rollbar.com/error-tracking/javascript/  

Get exception & crash reports in real-time.  
Track & debug bugs in record time.  
Real-time error reporting

실시간 에러 모니터링이 가능하다.
