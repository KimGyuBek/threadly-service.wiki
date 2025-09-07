# 서비스 추가로 인한 서버 다운

## 문제 상황

### 기존 환경

- AWS EC2 인스턴스: **t3.small** (2 vCPU, 2GB RAM)
- 서비스 구성: threadly-service + Kafka + Zookeeper 등
- 배포 방식: blue-green 방식의 무중단 배포

### 발생한 문제

1. Kafka, Zookeeper 추가 후 서버 부하 급증
2. blue-green 배포 시 두 개의 threadly-service 컨테이너 실행으로 메모리 부족
3. 서버 응답 없음 및 시스템 멈춤 현상

## 해결 과정

### 1단계: Docker Compose 메모리 제한 설정

#### 메모리 사용량 비교 (Before vs After)

**Before (메모리 제한 없음):**
![Before](images/trouble-shooting/deployment-resource-overloaded/before.png)

- kafka: 943.8MiB 사용 (제한 없음)
- zookeeper: 814.6MiB 사용 (제한 없음)
- 기타 컨테이너들도 메모리 제한 없이 동작
- 총 메모리 사용량이 시스템 한계 초과

**After (메모리 제한 적용):**
![After](images/trouble-shooting/deployment-resource-overloaded/after.png)

- kafka: 209.7MiB 사용 (900MiB 제한)
- zookeeper: 67.7MiB 사용 (350MiB 제한)
- loki: 82.2MiB 사용 (512MiB 제한)
- 각 컨테이너별 메모리 사용량이 안정적으로 제한됨

#### 적용된 메모리 제한 설정

**Threadly Service 컨테이너:**

```yaml
# infra/compose/prod/app/docker-compose.blue.yml & docker-compose.green.yml
services:
  app:
    image: kimgyubek/threadly-app:${IMAGE_TAG}
    environment:
      JAVA_TOOL_OPTIONS: "-Xms256m -Xmx512m -XX:+UseG1GC -XX:MaxGCPauseMillis=200"
    mem_limit: 600m      # 메모리 제한
    cpus: 0.8           # CPU 제한
```

**Kafka & Zookeeper 컨테이너:**

```yaml
# infra/compose/prod/kafka/docker-compose.yml
services:
  kafka:
    environment:
      KAFKA_HEAP_OPTS: "-Xms512m -Xmx512m"
    mem_limit: 900m
    cpus: 0.9

  zookeeper:
    environment:
      KAFKA_HEAP_OPTS: "-Xms256m -Xmx256m"
    mem_limit: 350m
    cpus: 0.3
```

#### 총 메모리 사용량 분석

- **Before**: 메모리 제한 없음 → OOM 발생으로 시스템 멈춤
- **After**: 총 제한 메모리 약 2.45GB (blue-green 배포 시 약 3.05GB)
    - threadly-service: 600m × 2 = 1,200m (배포 시)
    - kafka: 900m
    - zookeeper: 350m
    - 시스템 예약: ~500m

### 2단계: 인스턴스 업그레이드

**t3.small → m5.large**로 업그레이드하여 근본적인 해결

**m5.large 환경에서의 안정화 결과:**
![After m5.large](images/trouble-shooting/deployment-resource-overloaded/after-2.png)

- **blue-green 배포 진행 중**: 두 개의 threadly-service 컨테이너 동시 실행
    - app-green: 371.3MiB / 600MiB (61.89% 사용)
    - app-blue: 416.6MiB / 600MiB (69.43% 사용)
- **kafka**: 5.246MiB / 900MiB (0.58% 사용) - 매우 안정적
- **zookeeper**: 86.84MiB / 160MiB (54.28% 사용)
- **총 메모리 여유도**: 8GB 중 약 1.2GB만 사용하여 충분한 여유 공간 확보

## AWS 인스턴스 비교 분석

### t3.small vs m5.large 스펙 비교

| 구분      | t3.small     | m5.large      |
|---------|--------------|---------------|
| vCPU    | 2            | 2             |
| 메모리     | 2GB          | 8GB           |
| 네트워크 성능 | 최대 5 Gigabit | 최대 10 Gigabit |
| EBS 최적화 | 기본 제공        | 기본 제공         |
| 가격      | 낮음           | 높음            |

### 버스트 크레딧 차이점

#### t3.small (버스트 가능 인스턴스)

- **기본 성능**: CPU 사용률 20% 기준선
- **버스트 크레딧**: CPU 성능이 필요할 때 일시적으로 100% 사용 가능
- **크레딧 소진 시**: 기준선 성능(20%)으로 제한됨
- **문제점**: Java 애플리케이션 시작, Kafka 처리 등 CPU 집약적 작업 시 크레딧 빠르게 소진

#### m5.large (고정 성능 인스턴스)

- **일정한 성능**: 항상 100% CPU 사용 가능
- **버스트 크레딧 없음**: 성능 제한 없이 안정적
- **예측 가능한 성능**: 워크로드에 관계없이 일관된 성능 제공

## Blue-Green 배포 스크립트 분석

### 현재 배포 과정

```bash
# infra/scripts/blue-green-deploy.sh
1. 현재 실행 중인 버전 확인 (blue/green)
2. 다음 버전 컨테이너 실행
3. Health Check (최대 10번 재시도)
4. Nginx 포트 전환
5. 기존 버전 종료
```

### 메모리 사용량 패턴

#### t3.small 환경 (문제 상황)

- **배포 초기**: 두 개의 threadly-service 컨테이너 동시 실행 시 시스템 멈춤
- **메모리 부족**: 2GB 한계로 인한 OOM 발생

#### m5.large 환경 (개선 후)

- **배포 초기**: 두 개의 threadly-service 컨테이너 안정적 동시 실행
    - app-green: 371.3MiB, app-blue: 416.6MiB (총 787.9MiB)
- **전환 완료 후**: 한 개의 threadly-service 컨테이너만 실행 (약 400MiB)
- **시스템 안정성**: 8GB 중 15% 미만 사용으로 충분한 여유도 확보

## 다중 서비스 배포 시 고려사항

### notification-service 추가 배포 시 문제점

- **동시 배포 시**: Java 앱 최대 4개 동시 실행
    - threadly-service: 2개 (blue-green)
    - notification-service: 2개 (blue-green)
    - 총 메모리 요구량: 2,400m + Kafka/Zookeeper

### 해결 방안

#### 1. 순차적 배포 방식

```bash
# 서비스 배포 순서 정의
1. threadly-service 배포 및 health check 완료 대기
2. notification-service 배포 시작
```

#### 2. systemctl 기반 순차 배포 스크립트

```bash
# /home/ubuntu/scripts/sequential-deploy.sh
#!/bin/bash

# 1. threadly-service 배포
echo "Starting threadly-service deployment..."
/home/ubuntu/threadly/scripts/blue-green-deploy.sh

# Health check 완료까지 대기
while ! curl -fs http://localhost:8080/actuator/health > /dev/null; do
    echo "Waiting for threadly-service health check..."
    sleep 10
done

# 2. notification-service 배포 (향후)
echo "Starting notification-service deployment..."
# /home/ubuntu/notification/scripts/blue-green-deploy.sh
```

#### 3. systemctl 서비스 설정 방안

```ini
# /etc/systemd/system/threadly-services.service
[Unit]
Description=Threadly Services Sequential Deployment
After=network.target docker.service

[Service]
Type=oneshot
ExecStart=/home/ubuntu/scripts/sequential-deploy.sh
RemainAfterExit=yes
TimeoutStartSec=1800

[Install]
WantedBy=multi-user.target
```

## 권장 사항

### 1. 배포 전 점검사항

- 현재 메모리 사용량 확인
- 다른 서비스 배포 중이 아닌지 확인
- Health check endpoint 응답 확인
- 로그 파일 디스크 용량 확인

### 2. 향후 서비스 확장 시 고려사항

- **인스턴스 추가 업그레이드**: m5.xlarge (4 vCPU, 16GB) 검토
- **서비스별 전용 인스턴스**: 마이크로서비스 아키텍처 고려
- **컨테이너 오케스트레이션**: ECS/EKS 도입 검토
- **메모리 프로파일링**: JVM 메모리 최적화

## systemd 서비스 최적화

### 추가 발견 문제

#### 기존 systemd 서비스 문제점

- systemd 서비스에서 `blue-green-deploy.sh` 직접 사용
- 서버 부팅 시 불필요하게 무중단 배포 로직 실행
- nginx 포트 전환, 기존 컨테이너 종료 등 부팅 시 불필요한 작업 수행
- 리소스 낭비 및 부팅 시간 지연

### 해결 방안

#### systemd 전용 스크립트 분리

**새로운 파일: `/infra/scripts/start-threadly.sh`**

- systemd 서비스 부팅 시에만 사용하는 경량화된 스크립트
- nginx 설정에서 현재 포트를 읽어 해당 슬롯(blue/green)만 실행
- 포트 전환 및 컨테이너 교체 로직 제거
- 단순 서비스 시작에 최적화

```bash
# 핵심 로직 (start-threadly.sh)
CURRENT_PORT="$(parse_current_port)"
case "$CURRENT_PORT" in
  8080) SLOT="blue" ;;
  8081) SLOT="green" ;;
  *)    error "지원하지 않는 포트: $CURRENT_PORT"; exit 1;;
esac

compose_up "$SLOT"
health_check "$CURRENT_PORT"
```

### 개선 효과

- **부팅 시간 단축**: 불필요한 배포 로직 제거로 빠른 서비스 시작
- **리소스 절약**: 컨테이너 교체 작업 없이 필요한 컨테이너만 실행
- **안정성 향상**: 부팅 시 예측 가능한 동작으로 시스템 안정성 확보
- **책임 분리**: 부팅용과 배포용 스크립트 명확한 역할 분담

## 결론

1. **즉시 해결**: Docker Compose 메모리 제한으로 OOM 방지
2. **근본 해결**: m5.large 인스턴스로 업그레이드하여 안정성 확보
3. **확장성 확보**: 순차적 배포 방식으로 다중 서비스 배포 대응
4. **모니터링 강화**: 리소스 사용량 지속적인 모니터링 필요
5. **시스템 최적화**: systemd 전용 스크립트 분리로 부팅 시간 단축 및 리소스 효율성 향상