## [네이버 코딩 컨벤션](https://naver.github.io/hackday-conventions-java/#_%ED%8C%8C%EC%9D%BC_%EA%B3%B5%ED%86%B5_%EC%9A%94%EA%B1%B4)

## 파일명 규칙 
```
프로젝트명-[도메인/목적]

homepick-proptech.md
realtime-stock-service.md
community-mapping-service.md

특징:

프로젝트의 비즈니스 도메인이나 목적이 명확히 드러남
실제 서비스임을 알 수 있음
SEO와 검색에 용이
```
---

# 🏠 HomePick - 실시간 아파트 매매가 분석 서비스

## 📋 프로젝트 개요
- **서비스 분야**: 프롭테크
- **서비스명**: HomePick (홈픽)
- **개발 기간**: 2024.01.15 ~ 2024.03.15
- **팀 구성**: 개인 프로젝트

## 🔧 주요 기술 스택
> [!IMPORTANT]  
> **Back-end**: Java 11, Spring Boot 2.7.1, Spring Data JPA  
> **Database**: MySQL 8.0, Redis 6.2  
> **Infrastructure**: AWS (EC2, RDS, ElastiCache)  
> **Tools**: Git, Docker, Jenkins  
> **Monitoring**: Prometheus, Grafana

## 💡 프로젝트 소개

### 1. 기획 의도 및 배경
- 부동산 실거래가 정보가 분산되어 있어 가격 비교가 어려움
- 실시간 시세 변동을 한눈에 파악하기 어려운 현재 시장 상황
- 정확한 데이터 기반의 의사결정 지원 필요성
- 공공 데이터 API의 한계(느린 응답속도, 제한된 조회 기능)를 극복하고자 함

### 2. 핵심 가치
- **실시간성**: Redis 캐싱으로 빠른 데이터 접근
- **정확성**: 공공데이터 API 연동으로 신뢰할 수 있는 정보 제공
- **편의성**: 직관적인 차트와 알림 서비스로 사용자 경험 개선
- **확장성**: MSA 설계로 새로운 기능 추가가 용이한 구조

### 3. 목표 사용자
- 30~60대 실구매자 및 투자자
- 부동산 중개인
- 시장 동향 분석가
![사용자 통계](https://user-images.githubusercontent.com/62507373/138710082-ae6a9e7e-ecd3-4c1d-bf51-591f0a14924f.png)

## 🛠 주요 기능

### 1. 핵심 비즈니스 기능
- **실시간 시세 분석**
  - WebFlux와 SSE를 활용한 실시간 가격 업데이트
  - 최근 12/6/3개월 상승률 순위 제공
  - 구현 코드:
  ```java
  @GetMapping(value = "/prices/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
  public Flux<PriceDto> streamPrices(@RequestParam String apartmentId) {
      return priceService.streamPriceUpdates(apartmentId)
          .map(price -> PriceDto.from(price))
          .doOnNext(price -> log.info("Price streamed: {}", price));
  }
  ```

- **맞춤형 가격 알림**
  - Redis Pub/Sub 기반 실시간 알림
  - 관심 지역 가격 변동 즉시 알림
  ```java
  @Service
  public class PriceAlertService {
      private final RedisTemplate<String, String> redisTemplate;
      
      public void sendPriceAlert(String userId, PriceAlert alert) {
          String channel = "price-alerts:" + userId;
          redisTemplate.convertAndSend(channel, alert.toString());
      }
  }
  ```

### 2. 기술적 도전 과제
- **대용량 데이터 처리**
  - 일 평균 100만건의 실거래 데이터 처리
  - Spring Batch와 Kafka를 활용한 데이터 파이프라인 구축
  - 분산 처리로 처리 시간 70% 단축

- **동시성 제어**
  - Redis Distributed Lock으로 동시 접근 제어
  - 낙관적 락으로 데이터 정합성 보장
  ```java
  @Slf4j
  @Component
  public class DistributedLockTemplate {
      private final RedissonClient redissonClient;
      
      public <T> T executeWithLock(String lockKey, long waitTime, long leaseTime, 
          Supplier<T> supplier) {
          RLock lock = redissonClient.getLock(lockKey);
          try {
              boolean isLocked = lock.tryLock(waitTime, leaseTime, TimeUnit.SECONDS);
              if (!isLocked) {
                  throw new RuntimeException("Failed to acquire lock");
              }
              return supplier.get();
          } catch (InterruptedException e) {
              Thread.currentThread().interrupt();
              throw new RuntimeException("Lock interrupted", e);
          } finally {
              lock.unlock();
          }
      }
  }
  ```

## 📊 프로젝트 아키텍처
```mermaid
graph TD
    A[Client] --> B[Nginx Load Balancer]
    B --> C[Spring Boot API Servers]
    C --> D[Redis Cache]
    C --> E[MySQL Master]
    E --> F[MySQL Slave]
    C --> G[Kafka]
    G --> H[Batch Processing]
    H --> E
```

## 🎯 성과 및 결과
- **성능 개선**
  - 평균 응답 시간: 2.5초 → 0.3초
  - 초당 처리 요청: 500 → 3000
  - 캐시 히트율: 95%

- **사용자 지표**
  - 일간 활성 사용자: 3000명
  - 알림 서비스 구독률: 65%
  - 사용자 피드백 평점: 4.5/5.0

## 📈 성능 개선 및 최적화
1. **캐싱 전략 최적화**
   - 지역별 데이터 파티셔닝
   - 캐시 갱신 주기 최적화
   - 메모리 사용량 30% 절감

2. **쿼리 성능 개선**
   - 인덱스 재설계
   - 쿼리 실행 계획 최적화
   - 조회 성능 50% 향상

## 🔍 핵심 문제 해결 과정
1. **실시간 데이터 동기화 문제**
   - 문제: 다중 서버 환경에서 데이터 불일치 발생
   - 해결: Redis Pub/Sub + 낙관적 락 도입
   - 결과: 데이터 정합성 99.99% 달성

2. **대용량 트래픽 처리**
   - 문제: 부하 테스트 시 병목 현상 발생
   - 해결: 
     - Connection Pool 최적화
     - Redis Cache 계층화
     - 비동기 처리 도입
   - 결과: 초당 3000 요청 처리 가능

## 📝 프로젝트 회고
### 기술적 성취
- MSA 설계 및 구현 경험
- 대용량 데이터 처리 파이프라인 구축
- 분산 환경에서의 동시성 제어 구현

### 아쉬운 점
- 테스트 커버리지 80%로 목표 90% 미달
- 배치 작업 모니터링 체계 미흡
- 일부 레거시 코드 리팩토링 미완료

### 향후 개선 계획
- 테스트 자동화 강화
- 모니터링 시스템 고도화
- 코드 품질 개선

## 🔗 관련 자료
- [기술 블로그 포스팅](https://techblog.example.com/homepick)
- [API 문서](https://api.example.com/docs)
- [프로젝트 위키](https://github.com/example/homepick/wiki)
- [데모 영상](https://youtube.com/example)

## 📞 연락처
- Email: dev@example.com
- Blog: https://devblog.example.com
- GitHub: https://github.com/developer