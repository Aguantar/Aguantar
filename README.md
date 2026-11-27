<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:1a1b2e&height=200&section=header&text=이준서&fontSize=42&fontColor=ffffff&fontAlignY=35&desc=Data%20Engineering%20%7C%20Operations&descSize=16&descColor=8b949e&descAlignY=55" width="100%"/>

<br/>

거래소 시세를 미니 PC 한 대에서 284일 상시 수집하고, 받은 값이 맞는지 거래소 캔들과 매일 대조했습니다.
<br/>
그 기간의 측정값으로 2026년 11월에 더 작은 구성으로 다시 만들었습니다. 사고가 나면 원인과 복구를 보고서로 남깁니다.

<br/><br/>

[![Blog](https://img.shields.io/badge/Blog-calme.tistory.com-ffffff?style=for-the-badge&logo=tistory&logoColor=white&labelColor=0d1117)](https://calme.tistory.com)
&nbsp;
[![PyPI](https://img.shields.io/badge/PyPI-Aguantar-3775A9?style=for-the-badge&logo=pypi&logoColor=white&labelColor=0d1117)](https://pypi.org/user/Aguantar/)

</div>

<br/>

## <img src="./assets/icons/zap.svg" width="24" /> 시세 파이프라인 v1 (2026-02 ~ 11-23) → v2 (2026-11-23 ~)

<table>
<tr>
<td width="55%">

### v1 `crypto-cdc-pipeline`

Upbit KRW 전 마켓(299)과 Binance USDT 전 심볼의 체결·호가를 MySQL, Debezium, Kafka, Flink, ClickHouse 로 받았습니다. 적재된 값은 거래소가 공개한 시간 캔들과 마켓 × 시간 셀 단위로 매일 대조했습니다. 2026-10-25 기준 ClickHouse 11.6억 행.

| 한 일 | 결과 |
|:--|:--|
| 유실은 대조로 찾았다 | 전체 비율 99.3% 안에 한 마켓 한 시간 50% 가 숨어 있던 것을 셀 대조로 발견 |
| 병목은 재서 특정했다 | 녹화 재생 부하 실험 500 ~ 10,000 rows/s. 병목은 Kafka 가 아니라 동기 JDBC 싱크였고 배치 1,000 으로 정체 0 |
| 구성은 실측 뒤 줄였다 | 브로커 3 → 1, Flink 잡 4 → 3. 둘 다 정지 실험과 병행 실험 뒤 |
| 사고는 보고서로 남겼다 | 46시간 20분 무인 장애, 16일 동안 안 돈 품질 표, 7일 침묵한 백업. 보고서 8편 공개 |

### 2026-11-20 정전

87분 정전 뒤 컨테이너 23개는 자동 복귀했습니다. ClickHouse 는 0바이트 파트 116개 때문에 재시작을 반복했고, Flink 는 HA 가 없어 잡 4개가 사라졌습니다. 복구까지 3시간 36분, 사람이 손댄 시간은 1시간 10분이었습니다. 재처리하면 결과가 달라지는 잡 2개도 이때 확인했습니다.

평균 수백 events/s 규모에서 Kafka, Flink, Debezium 이 한 일은 24시간 버퍼와 그 집계였고, 비용은 메모리 5GB 와 이 복구 시간이었습니다. 11-23 에 종료하고 다시 만들었습니다.

</td>
<td width="45%">

### v2 `market-pipeline-v2`

```
Upbit, Binance 웹소켓
 -> 수집기 4개 (파싱하지 않고 원문을 봉투에 담아 두 곳에 기록)
    -> 불변 파일 JSONL.gz        (원본. fsync 뒤 rename)
    -> ClickHouse Null 표 -> MV 파싱 -> raw (ReplacingMergeTree)
       -> dbt: 1분 집계, 거래소 대조, 품질
       -> 00:20 파일 -> Parquet -> 라이브와 셀 대조
       -> 01:20 Oracle 로 rsync, SHA256 대조
```

| 원칙 | 실측 |
|:--|:--|
| 파일이 1순위 | 하루치 5,300만 행을 파일에서 다시 만들어 라이브와 27,117셀 전부 일치. 23분 17초 |
| 파서는 한 곳 | SQL 파서가 단일 출처. 파이썬 참조 파서와 동치 테스트 |
| 모든 표는 멱등 | 자연키 ReplacingMergeTree 와 일 파티션 교체. 재투입, 중복, 재접속 공백이 있던 날도 셀 일치 |
| 관찰이 설계를 고친다 | 7일 무변경 관찰 중 결함 10건 발견, 9건 수정. null 한 행이 적재를 79분 막은 것, 알림 함수의 KeyError 등 |

컨테이너 23 → 8, DAG 11 → 8, 운영 스크립트 47 → 4. 같은 하루치 재파싱을 Spark 로도 1회 재서 ClickHouse 13.5분, Spark 87.9분. 이 규모에서는 넣지 않기로 하고 조건을 문서에 적었습니다.

[![v2](https://img.shields.io/badge/v2-market--pipeline--v2-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)](https://github.com/Aguantar/market-pipeline-v2)
[![v1](https://img.shields.io/badge/v1-crypto--cdc--pipeline-E6526F?style=flat-square&logo=apacheflink&logoColor=white)](https://github.com/Aguantar/crypto-cdc-pipeline)

</td>
</tr>
</table>

<br/>

---

<br/>

## <img src="./assets/icons/wrench.svg" width="24" /> 운영 자동화

<table>
<tr>
<td width="50%">

| 장치 | 역할 |
|:--|:--|
| 외부 감시자 (Oracle, 5분 heartbeat) | 미니 PC 가 죽으면 밖에서 안다. 정전 때 14분 뒤 Slack |
| 알림 카나리 (매일 1건, 26시간 없으면 경보) | 알림을 보내는 코드가 죽은 것을 감시자가 안다 |
| pull 방식 CD (Go, 표준 라이브러리) | GHCR digest 가 바뀌면 수집기만 pull 과 up. 75초 뒤 검증, 실패하면 이전 이미지로 롤백 |
| 백업 3겹 | 원문 파일(미니 PC), 컬럼형 Parquet(Oracle, 라이브와 셀 대조 뒤 전송), 호스트 DB·설정 덤프. rsync dry-run 0 과 SHA256 으로 매일 확인. 복원 리허설 기록 |
| Ansible 2노드 | ARM 과 x86. `--check` changed=0 으로 코드와 서버가 같은지 확인 |

</td>
<td width="50%">

```
미니 PC (N100, 집)                Oracle A1 (Always Free)
  수집기 4, ClickHouse               감시자, 알림 카나리 판정
  Airflow 8 DAG, dbt                 오프사이트 백업 (블록 볼륨)
  관측기 5분, 일일 요약               게임 API 2, Postgres, Caddy
  CD 배포기 (Go)                     ELK SIEM
        +------ WireGuard ------+   SSH 는 터널 안에서만
```

사고 보고서: 정전 복구(v1 docs/58), 백업 7일 침묵(docs/51), 백업 볼륨 100%(docs/57), 16일 안 돈 품질 표(docs/44), 관찰 중 결함 10건(v2 docs/02).

</td>
</tr>
</table>

<br/>

---

<br/>

## <img src="./assets/icons/shield-check.svg" width="24" /> ELK 보안 SIEM

<table>
<tr>
<td width="55%">

인터넷에 노출된 두 서버(미니 PC x86, Oracle ARM)의 SSH 와 웹 공격 로그 10만 건 이상을 Filebeat 로 모아 Elasticsearch 에 넣고, Kibana 대시보드와 탐지 규칙(5분 20회)에서 Slack 으로 보냈습니다.

v2 에서 AbuseIPDB 로 공격자 IP 를 태깅했습니다. 상위 공격자의 50% 가 다른 곳에도 신고된 IP 였고 27% 는 미신고였습니다.

두 노드는 Ansible 플레이북 하나로 관리합니다. 서버에서 손으로 바꾼 설정이 코드와 어긋났던 것을 `--check --diff` 로 찾아 맞췄습니다(changed=0).

</td>
<td width="45%">

```
journald, Caddy 로그 (2 노드)
 -> Filebeat
 -> Elasticsearch (grok, GeoIP, ASN, AbuseIPDB enrich)
 -> Kibana 대시보드, 탐지 규칙
 -> Slack
```

[![Repo](https://img.shields.io/badge/Repo-elk--security--siem-005571?style=flat-square&logo=elastic&logoColor=white)](https://github.com/Aguantar/elk-security-siem)

</td>
</tr>
</table>

<br/>

---

<br/>

## <img src="./assets/icons/gamepad-2.svg" width="24" /> 운영 중인 서비스

<table>
<tr>
<td width="55%">

Circuit Connect 는 회로를 연결해 전구를 켜는 퍼즐입니다. 앱인토스(Toss 미니앱)와 원스토어에 배포했고 유저 428명입니다(2026-11-27).

IcePush 는 빙판 밀기 퍼즐입니다. 앱인토스에 배포했고 스토리 190판, 하드 95판, 러너 모드 랭킹이 있습니다. 이벤트 25,907건, 유저 606명입니다(2026-11-27).

두 게임의 이벤트는 2026-11-23 부터 Oracle 의 Postgres(JSONB)에 바로 적재합니다. 그 전에는 Kafka, Flink, ClickHouse 를 거쳤는데 하루 수천 건에 맞는 구성이 아니어서 파이프라인 v2 와 같은 날 종료했습니다. 도메인과 인증서를 그대로 옮겨 사용자 쪽 변화는 없었습니다.

IcePush 는 이벤트 스키마를 `events.yaml` 한 곳에서 관리하고, Circuit Connect 는 cityHash64 분배로 A/B 실험을 했습니다. 지표는 dbt 로 만듭니다.

</td>
<td width="45%">

```
클라이언트 (React, TypeScript)
 -> FastAPI (/events, 검증과 멱등 insert)
 -> Postgres (JSONB 이벤트, 리더보드)
 -> dbt 지표, A/B 실험
```

[![Play](https://img.shields.io/badge/Play-circuit.calmee.store-2ea44f?style=flat-square&logo=googlechrome&logoColor=white)](https://circuit.calmee.store)
[![Play](https://img.shields.io/badge/Play-icepush.calmee.store-2ea44f?style=flat-square&logo=googlechrome&logoColor=white)](https://icepush.calmee.store)
[![Repo](https://img.shields.io/badge/Frontend-circuit--connect-61DAFB?style=flat-square&logo=react&logoColor=white)](https://github.com/Aguantar/circuit-connect)

</td>
</tr>
</table>

<br/>

---

<br/>

## <img src="./assets/icons/layers.svg" width="24" /> MCP 서버, Skills, VibeScan

<table>
<tr>
<td width="50%">

파이프라인을 운영하며 반복한 진단 절차를 Claude Code 의 MCP 서버(도구)와 Skills(매뉴얼)로 옮겼습니다. ClickHouse 8도구, Kafka 4도구, VibeScan 2도구, Skills 6개, Commands 4개. PyPI 와 MCP Registry 에 올려 두었습니다.

```bash
pip install clickhouse-dataops-mcp kafka-dataops-mcp
```

</td>
<td width="50%">

VibeScan 은 바이브코딩으로 만든 프로젝트를 배포 전에 점검하는 CLI 보안 스캐너입니다. 코드는 밖으로 나가지 않고 로컬에서만 돕니다.

```bash
pip install vibescan && vibescan scan ./my-project
```

</td>
</tr>
</table>

<div align="center">

[![CH MCP](https://img.shields.io/badge/ClickHouse_MCP-8_tools-818cf8?style=flat-square)](https://github.com/Aguantar/clickhouse-mcp-server)
&nbsp;
[![Kafka MCP](https://img.shields.io/badge/Kafka_MCP-4_tools-3b82f6?style=flat-square)](https://github.com/Aguantar/kafka-mcp-server)
&nbsp;
[![Skills](https://img.shields.io/badge/Skills-6_skills,_4_commands-10b981?style=flat-square)](https://github.com/Aguantar/dataops-skills)
&nbsp;
[![VibeScan](https://img.shields.io/badge/VibeScan-CLI_+_MCP-a855f7?style=flat-square)](https://github.com/Aguantar/vibescan)

</div>

<br/>

---

<br/>

## <img src="./assets/icons/layout-grid.svg" width="24" /> 실무, 기타

| 구분 | 내용 |
|:--|:--|
| 실무 (2026-05 ~) | 데이터브릿지. B2B 의료 마케팅 SaaS Mediboost 의 풀스택 개발과 런칭, OLTP 스키마와 이벤트 로깅 설계, 결제·보안 하드닝, AI 기능 커스터마이징 담당 |
| [tossinvest-api-lab](https://github.com/Aguantar/tossinvest-api-lab) | 토스증권 Open API 8일 실측. 한도, 유니버스, 1분봉 구조, 웹소켓 유실 대조. 데이터 없이 측정 기록만 |
| [fds-pipeline-lab](https://github.com/Aguantar/fds-pipeline-lab) | Redis 큐 이상거래 파이프라인. 배치 INSERT 와 비동기 풀로 TPS 70 → 17,500 |
| [hotel](https://github.com/Aguantar/hotel) | 호텔 예약 플랫폼. Vue 3, Spring Boot 3 |
| [seoul-auction-prediction](https://github.com/Aguantar/seoul-auction-prediction) | 서울 부동산 경매가 예측. 16,368건, MAE 49.1% 개선 |

<br/>

---

<br/>

## Tech Stack

<div align="center">

**Data** &nbsp;&nbsp;
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Flink](https://img.shields.io/badge/Flink-E6526F?style=flat-square&logo=apacheflink&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)

**Ops** &nbsp;&nbsp;
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?style=flat-square&logo=oracle&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white)
![Elastic](https://img.shields.io/badge/Elastic-005571?style=flat-square&logo=elastic&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

**Languages** &nbsp;&nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

**Database** &nbsp;&nbsp;
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

</div>

<br/>

---

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:1a1b2e&height=100&section=footer" width="100%"/>
