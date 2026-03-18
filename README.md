# gWEMIX 경제 시뮬레이션 스킬

gWEMIX 주화 경제의 시나리오별 비교 분석 HTML 리포트를 생성하는 Claude Code 스킬입니다.

## 기능

- **4개 시나리오 비교** (A: 현행 유지 / B: 반감기+50%환원 / C: B+이벤트 / D: 합성 업데이트)
- **Chart.js 인터랙티브 차트** (유통량 추이, 주간 순유입, 분배/채굴 비교)
- **소비 자연 성장 분석** (BI 통계 기반 2%/3%/4% 성장률 시뮬레이션)
- **외부 주입 균형 분석** (NFT 수수료, 유료상품 매출 환원)
- **다크/라이트 테마**, PNG 다운로드, 인쇄/PDF 지원
- **한국어** 전체

## 설치 방법

### 방법 1: .skill 파일로 설치

```bash
# 1. .skill 파일 다운로드
curl -LO https://github.com/akflspark/gwemix-economy-sim/raw/main/gwemix-economy-sim.skill

# 2. Claude Code에서 설치
/install-skill gwemix-economy-sim.skill
```

### 방법 2: 레포 클론 후 설치

```bash
# 1. 클론
git clone https://github.com/akflspark/gwemix-economy-sim.git

# 2. Claude Code에서 스킬 폴더 지정
/install-skill gwemix-economy-sim/
```

## 사용법

Claude Code에서 다음과 같이 요청하면 자동 트리거됩니다:

- "gWEMIX 경제 시뮬레이션 만들어줘"
- "시나리오별 유통량 비교 분석"
- "주화 경제 리포트 생성"
- BI 통계 엑셀 파일을 첨부하며 "분석해줘"

## 시뮬레이션 파라미터

| 파라미터 | 기본값 | 설명 |
|---------|--------|------|
| 기본 수수료 | 18,046/주 | 주간 수수료 수입 |
| 기본 소비 | 66,500/주 | 주간 소비·소각량 |
| 초기 유통량 | 549,000 | 시뮬레이션 시작점 |
| 환원율 | 50% | 소비량 중 정산풀 환원 비율 |
| 수수료율 | 19.49% | 고정 제약 |

## 파일 구조

```
gwemix-economy-sim/
├── SKILL.md                    # 스킬 정의 및 가이드
├── references/
│   └── html-template.md        # HTML 구조 레퍼런스
├── assets/
│   └── gwemix-scenario-comparison.html  # 완성된 리포트 샘플
├── gwemix-economy-sim.skill    # 패키지된 스킬 파일
└── README.md
```

## 라이선스

MIT
