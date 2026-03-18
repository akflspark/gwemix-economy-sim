# HTML 템플릿 구조

gWEMIX 경제 시뮬레이션 HTML 리포트의 전체 구조 레퍼런스.

## 필수 외부 의존성

```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.7/dist/chart.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/html-to-image@1.11.11/dist/html-to-image.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
```

## CSS 변수 체계

```css
html.theme-dark {
  --bg: #0A0A0A;
  --surface: #141414;
  --surface-hover: #1C1C1C;
  --border: rgba(255,255,255,0.06);
  --text: #EDEDED;
  --text-secondary: #888;
  --accent: #3b82f6;         /* 파란색 - B 시나리오 */
  --accent-secondary: #8b5cf6; /* 보라색 - D 시나리오 */
  --positive: #10b981;        /* 초록색 - 긍정 */
  --negative: #f43f5e;        /* 빨간색 - A 시나리오, 부정 */
  --warning: #f59e0b;         /* 주황색 - C 시나리오, 경고 */
}
html.theme-light {
  --bg: #FAFAF9;
  --surface: #FFFFFF;
  --surface-hover: #F5F5F4;
  --border: rgba(0,0,0,0.08);
  --text: #0f172a;
  --text-secondary: #64748b;
  --accent: #2563eb;
  --accent-secondary: #7c3aed;
  --positive: #059669;
  --negative: #e11d48;
  --warning: #d97706;
}
```

## 시나리오 색상 매핑

| 시나리오 | CSS 변수 | 용도 |
|---------|----------|------|
| A. 현행 유지 | `--negative` (빨간) | 위험/기각 |
| B. 반감기+50%환원 | `--accent` (파란) | 기본안 |
| C. B+이벤트 | `--warning` (주황) | 단기 효과 |
| D. 합성 업데이트 | `--accent-secondary` (보라) | 권장 |

## 핵심 CSS 클래스

```css
.card        /* 카드 컨테이너 */
.kpi-grid    /* KPI 그리드 레이아웃 */
.kpi-card    /* KPI 카드 */
.chart-container /* 차트 래퍼 */
.formula-box /* 공식/코드 박스 */
.impact-table /* 데이터 테이블 */
.insight     /* 인사이트 박스 (insight-danger, insight-warning, insight-success, insight-info, insight-purple) */
.idea-card   /* 아이디어 제안 카드 */
.tag         /* 태그 (tag-positive, tag-negative, tag-warning, tag-accent, tag-purple) */
.two-col     /* 2열 그리드 */
.three-col   /* 3열 그리드 */
```

## 셀 스타일 클래스

```css
.positive-cell  /* 긍정 수치 (초록) */
.negative-cell  /* 부정 수치 (빨간) */
.warning-cell   /* 경고 수치 (주황) */
.accent-cell    /* 강조 수치 (파란) */
```

## 메뉴 기능

우상단 고정 메뉴:
- 다크/라이트 테마 전환
- PNG 다운로드 (html-to-image)
- 인쇄/PDF

## 시뮬레이션 엔진 패턴

### 시나리오 D 시뮬레이션

```javascript
var FEE_BASE = 18046;
var CON_BASE = 66500;
var FEE_D = Math.round(FEE_BASE * 1.75); // 31,581
var CON_D = Math.round(CON_BASE * 1.3);   // 86,450
var RECYCLE_RATE = 0.50;

var scenD = { circ: [], net: [], distrib: [], mined: [] };
(function() {
  var unmined = 0, circ = 549000, prevCon = CON_BASE;
  // week 19 초기화
  circ += FEE_BASE - CON_BASE;

  for (var i = 0; i < WEEKS.length; i++) {
    var w = WEEKS[i];
    var fee, con, halving;
    if (w <= 21) { fee = FEE_BASE; con = CON_BASE; halving = false; }
    else { fee = FEE_D; con = CON_D; halving = true; }
    var recycled = prevCon * RECYCLE_RATE;
    var distrib = unmined + fee + recycled;
    var mined = halving ? Math.round(distrib * 0.5) : Math.round(distrib);
    unmined = halving ? Math.round(distrib * 0.5) : 0;
    circ += mined - con;
    scenD.circ.push(Math.round(circ));
    scenD.net.push(Math.round(mined - con));
    scenD.distrib.push(Math.round(distrib));
    scenD.mined.push(Math.round(mined));
    prevCon = con;
  }
})();
```

### 소비 성장 시뮬레이션

```javascript
var GROWTH_RATES = [0, 0.02, 0.03, 0.04];

GROWTH_RATES.forEach(function(gr) {
  var cons = [];
  for (var i = 0; i < WEEKS.length; i++) {
    cons.push(Math.round(CON_BASE * Math.pow(1 + gr, WEEKS[i] - 19)));
  }

  // B 시나리오에 성장 적용
  var unmined = 0, circ = 549000, prevCon = CON_BASE;
  circ += FEE_BASE - CON_BASE;

  for (var j = 0; j < WEEKS.length; j++) {
    var con = cons[j];
    var feeGrowth = Math.pow(1 + gr * 0.5, WEEKS[j] - 19);
    var fee = Math.round(FEE_BASE * feeGrowth);
    var recycled = prevCon * RECYCLE_RATE;
    var halving = (WEEKS[j] >= 22);
    var distrib = unmined + fee + recycled;
    var mined = halving ? Math.round(distrib * 0.5) : Math.round(distrib);
    unmined = halving ? Math.round(distrib * 0.5) : 0;
    circ += mined - con;
    // store results...
    prevCon = con;
  }
});
```

### 균형 환원율 계산

```javascript
// 고정 소비 기준
var reqR_fixed = 1 - (FEE_BASE + external_injection) / CON_BASE;

// 성장 소비 기준 (30주차)
var con30 = Math.round(CON_BASE * Math.pow(1.03, 11)); // ~92,051
var reqR_growth = 1 - (FEE_BASE + external_injection) / con30;
```

## 차트 설정 패턴

### Chart.js 공통 옵션

```javascript
{
  responsive: true,
  maintainAspectRatio: false,
  animation: false,
  plugins: {
    tooltip: { mode: 'index', intersect: false, padding: 12, cornerRadius: 8 },
    legend: { position: 'top', labels: { usePointStyle: true, padding: 16 } }
  },
  scales: {
    y: {
      ticks: { callback: function(v) { return (v/1000).toFixed(0) + 'K'; } }
    }
  }
}
```

## 반응형 브레이크포인트

```css
@media(max-width:768px) {
  .kpi-grid { grid-template-columns: repeat(2, 1fr); }
  .two-col, .three-col { grid-template-columns: 1fr; }
  .chart-container { height: 300px; }
}
@media(max-width:375px) {
  .kpi-grid { grid-template-columns: 1fr; }
}
```
