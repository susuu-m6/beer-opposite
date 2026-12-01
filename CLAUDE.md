# 정반대 맥주 추천기 — 웹사이트 작업 명세

경영경제데이터소프트웨어(경데솦) 팀 프로젝트 「맥주 정반대 추천」의 시연용 웹사이트다. 이 문서만 보고 처음부터 끝까지 만들 수 있게 썼다. 모르는 게 생기면 추측하지 말고 사용자에게 물어볼 것.

---

## 0. 작업 규칙 (반드시 지킬 것)

- **코드에 주석을 달지 않는다.** HTML, CSS, JS, Python 모두 해당된다.
- 화면 문구는 **한국어**로 쓴다. 맥주 이름과 스타일 이름은 영어 원문을 그대로 둔다.
- **빌드 도구, 프레임워크, npm 패키지는 쓰지 않는다.** `index.html` 하나에 HTML, CSS, JS를 다 넣는다. 데이터만 `data/` 폴더의 파일로 분리한다.
- 외부 리소스는 웹폰트 CDN만 허용한다. 지도와 그래프는 직접 SVG로 그린다.
- 추천 로직은 **4장의 파이썬 원본과 똑같이** 옮긴다. 결과를 "개선"하려고 로직을 바꾸지 않는다. 바꿀 이유가 보이면 사용자에게 먼저 묻는다.
- 단계마다 끝나면 무엇을 했는지 짧게 보고한다.

---

## 1. 프로젝트 배경 (화면 문구와 발표 맥락용)

- **주제**: 필터버블(개인화 추천이 비슷한 것만 보여줘서 취향이 한쪽으로 고립되는 현상)을 뒤집는 **"정반대 추천"**
- **데이터**: BeerAdvocate 리뷰 (2012년까지, 정제 후 리뷰 약 138만 건, 사용자 4,779명, 맥주 스타일 104개)
- **방법**: 사용자 기반 협업필터링. 나와 취향이 비슷한 사람이 아니라 **먼 사람들이 좋아한 스타일**을 추천한다. 먼 정도를 **강도 0~5**로 고른다.
- **웹의 역할**: 발표(12/9, 10분) 중 **1~2분 라이브 데모**와 청중 QR 체험. PPT PDF 제출(12/8)에 QR이 들어가야 하므로 **12/7까지 GitHub Pages 배포 완료**가 목표다.
- 팀원: 류수민(파트1 취향 지도, 웹), 서유진(파트2 추천 로직), 기태린(파트3 평가), 도튀즈엉(파트4 연관분석), 조혁후(파트5 사용자 유형·사례)

---

## 2. 폴더 구조

```
beer-opposite/
├─ CLAUDE.md
├─ index.html
├─ data/
│  ├─ web_data.json
│  ├─ style_map.csv
│  └─ seed_beers.json
├─ tools/
│  └─ verify_seeds.py
└─ qr.png
```

- `data/` 안의 세 파일은 **이미 들어 있다.** 없으면 작업을 멈추고 넣어 달라고 요청한다.
- `data/seed_beers.json`은 3.3과 같은 내용이다. 둘이 다르면 파일 쪽을 기준으로 한다.
- 로컬에서는 `fetch`가 `file://`에서 막히므로 `python -m http.server 8000` 또는 VS Code Live Server로 띄워서 확인한다.

---

## 3. 데이터

### 3.1 `web_data.json` (파트2 결과, 약 2.6MB, gzip 전송 시 약 1MB)

| 키 | 내용 |
|---|---|
| `styles` | 스타일 이름 104개. 평점표 열 순서이고 알파벳순이다 |
| `n_users` | 4779 |
| `matrix_b64` | 사용자 × 스타일 평점표. **float32 little-endian**을 행 우선으로 이어 붙인 뒤 base64로 인코딩했다. 값이 곧 **중심화 평점**이고, **NaN = 안 마셔봄(빈칸)** |
| `matrix_dtype` | `"float32le"` |
| `matrix_missing` | `"NaN"` |
| `bands` | `{"0": "top50", "1": [0.2, 0.4], "2": [0.4, 0.6], "3": [0.6, 0.8], "4": [0.8, 0.95], "5": [0.95, 1.0]}` |
| `seed_beers` | 파트2 노트북의 입력용 맥주 목록. **웹에서는 쓰지 않는다.** 웹은 `seed_beers.json`(팀 최종본 16개)을 읽는다 (3.3 참고) |
| `top_beers` | `{스타일: [{beer_name, brewery_name, abv, rating}, ...]}` 스타일별 대표 맥주 최대 3개 (리뷰 30개 이상 중 평점 순) |
| `style_info` | `{스타일: {n_review, rating, abv}}` |

디코딩:

```js
const bytes = Uint8Array.from(atob(d.matrix_b64), c => c.charCodeAt(0));
const m = new Float32Array(bytes.buffer);
```

`m[u * 104 + s]`가 사용자 `u`, 스타일 `s`의 값이다. 빈칸 판정은 `Number.isNaN(m[i])`으로 한다.

> 예전에는 int8(0.1 단위 반올림)이었다. 새 사용자 입력은 몇 개 스타일에만 값이 있어 코사인 유사도가 같은 사용자가 많고, 반올림 정도의 차이에도 이웃 구간 경계가 바뀌어 노트북·PPT 예시와 순위가 달라졌다. 그래서 float32로 바꿨다.

### 3.2 `style_map.csv` (파트1 결과, 취향 지도)

컬럼: `beer_style, x, y, cluster, cluster_name` (104행)

- **UTF-8 BOM이 붙어 있다.** 첫 줄을 파싱하기 전에 `﻿`를 제거한다.
- 스타일 이름에 쉼표는 없지만, 그래도 따옴표 처리는 안전하게 한다.
- `beer_style`은 `web_data.styles`와 같은 이름 집합이어야 한다. 로드할 때 일치하는지 확인하고, 다르면 콘솔 에러와 함께 화면에 경고를 띄운다.

군집 (지도 색과 범례에 그대로 쓴다):

| cluster | cluster_name | 대표 스타일 |
|---|---|---|
| 0 | 대중 라거·가향맥주계 | American Adjunct Lager, Light Lager, Euro Pale Lager |
| 1 | 클래식 에일계 | Witbier, Irish Dry Stout, English Pale Ale |
| 2 | 필스너·유럽 라거계 | German/Czech Pilsener, Munich Helles, Kölsch |
| 3 | 사워·와일드계 | Gueuze, Lambic, Flanders Red, Gose |
| 4 | 진한 크래프트계 | American IPA, Imperial Stout, Barleywine |
| 5 | 벨기에·밀맥주계 | Tripel, Quad, Saison, Hefeweizen |

지도 축 의미 (파트1 분석 결과):
- **x축**: 왼쪽 = 대중적·가벼움, 오른쪽 = 마니아·진함 (평점과 상관 0.84)
- **y축**: 위(+) = 깔끔·가벼움, 아래(−) = 묵직·몰트 (도수와 상관 −0.58)
- SVG는 y가 아래로 커지니 **y를 뒤집어서** 그린다. 축 끝에 위의 네 라벨을 작게 표시한다.

### 3.3 `seed_beers.json` (1단계 입력용 맥주)

팀 최종본 16개다. 파트2 초안 16개는 스타일이 10개뿐이고(카스·버드와이저·칭따오·코로나가 모두 American Adjunct Lager), **사워·와일드계와 진한 크래프트계가 하나도 없어서** IPA나 스타우트 취향을 입력할 수 없었다. 최종본은 겹치는 것을 줄이고 빈 군집을 채웠다. `web_data.json`의 `seed_beers`도 같은 16개다(`status` 필드만 없다). 추천 계산은 스타일 단위라서 이 목록을 바꿔도 평점표는 그대로 쓸 수 있다.

```json
[
  {"id": 8750, "kr": "카스", "en": "Cass Fresh", "style": "American Adjunct Lager", "status": "verified"},
  {"id": 3981, "kr": "하이트", "en": "Hite", "style": "Euro Pale Lager", "status": "verified"},
  {"id": 246, "kr": "하이네켄", "en": "Heineken Lager Beer", "style": "Euro Pale Lager", "status": "verified"},
  {"id": 2779, "kr": "아사히 슈퍼드라이", "en": "Asahi Super Dry", "style": "Japanese Rice Lager", "status": "verified"},
  {"id": 429, "kr": "필스너 우르켈", "en": "Pilsner Urquell", "style": "Czech Pilsener", "status": "verified"},
  {"id": 276, "kr": "시에라네바다 페일에일", "en": "Sierra Nevada Pale Ale", "style": "American Pale Ale (APA)", "status": "verified"},
  {"id": 754, "kr": "기네스", "en": "Guinness Draught", "style": "Irish Dry Stout", "status": "verified"},
  {"id": 248, "kr": "호가든", "en": "Hoegaarden Original White Ale", "style": "Witbier", "status": "verified"},
  {"id": 1212, "kr": "블루문", "en": "Blue Moon Belgian White", "style": "Witbier", "status": "verified"},
  {"id": 1256, "kr": "파울라너 헤페바이스", "en": "Paulaner Hefe-Weissbier Naturtrüb", "style": "Hefeweizen", "status": "verified"},
  {"id": 2137, "kr": "레페 블론드", "en": "Leffe Blonde", "style": "Belgian Pale Ale", "status": "verified"},
  {"id": 695, "kr": "듀벨", "en": "Duvel", "style": "Belgian Strong Pale Ale", "status": "verified"},
  {"id": 916, "kr": "라구니타스 IPA", "en": "Lagunitas IPA", "style": "American IPA", "status": "verified"},
  {"id": 11757, "kr": "파운더스 브렉퍼스트 스타우트", "en": "Founders Breakfast Stout", "style": "American Double / Imperial Stout", "status": "verified"},
  {"id": 599, "kr": "린데만스 프람부아즈", "en": "Lindemans Framboise", "style": "Lambic - Fruit", "status": "verified"},
  {"id": 1745, "kr": "두체스 드 부르고뉴", "en": "Duchesse De Bourgogne", "style": "Flanders Red Ale", "status": "verified"}
]
```

- 16개 모두 `verified`(파트2 데이터에서 확인된 맥주)다.
- 같은 스타일이 두 쌍 있다: 하이트·하이네켄(Euro Pale Lager), 호가든·블루문(Witbier). 한쪽을 좋아요, 다른 쪽을 별로로 고르면 벡터가 상쇄되어 "좋아요와 별로가 서로 상쇄돼서 취향을 알 수 없어요."가 뜬다.
- 맥주를 바꿀 때 실제 스타일이 이미 목록에 있으면 같은 군집의 다른 맥주로 바꿔야 하니 사용자에게 묻는다.
- 군집 커버리지: 0(카스·하이트·하이네켄·아사히), 1(기네스·호가든·블루문), 2(필스너 우르켈·시에라네바다), 3(린데만스·두체스 드 부르고뉴), 4(라구니타스·파운더스 브렉퍼스트 스타우트), 5(파울라너·레페·듀벨)

---

## 4. 추천 로직 (파트2 `recommend_new`를 그대로 옮긴다)

### 4.1 파이썬 원본

```python
def score_styles(nb_idx, min_n=5):
    sub = MV[nb_idx]
    cnt = (~np.isnan(sub)).sum(axis=0)
    score = np.nanmean(sub, axis=0)
    return np.where(cnt >= min_n, score, np.nan), cnt

def recommend_new(liked, disliked=(), level=0, k=5):
    v = np.zeros(len(STYLES))
    for b in liked:
        v[sidx[style_of(b)]] += 1
    for b in disliked:
        v[sidx[style_of(b)]] -= 1
    sim = cosine_similarity(v.reshape(1, -1), X)[0]
    order = np.argsort(-sim)
    n = len(order)
    base, _ = score_styles(order[:50])
    if level == 0:
        score = base
    else:
        lo, hi = BANDS[level]
        score, _ = score_styles(order[int(round(lo * n)):int(round(hi * n))])
        score = score - np.nan_to_num(base)
    for b in list(liked) + list(disliked):
        score[sidx[style_of(b)]] = np.nan
    top = [j for j in np.argsort(-np.nan_to_num(score, nan=-np.inf))[:k] if not np.isnan(score[j])]
    return top
```

- `MV`: 평점표 (float32 값 그대로, 빈칸은 NaN)
- `X`: `MV`의 NaN을 0으로 채운 것
- `sidx`: 스타일 이름 → 열 번호

### 4.2 JS로 옮길 때 지킬 것

1. **벡터 `v`**: 좋아요 맥주의 스타일 +1, 별로 맥주의 스타일 −1. 같은 스타일 맥주를 여러 개 고르면 누적된다.
2. **코사인 유사도**: `sim_u = (X_u · v) / (|X_u| · |v|)`. `|X_u| = 0`인 사용자는 sim = 0. 사용자별 `|X_u|`는 로드할 때 한 번만 계산해 둔다.
3. **`|v| = 0`** (좋아요 없음, 또는 좋아요와 별로가 같은 스타일에서 상쇄됨)이면 계산하지 않는다. "좋아요를 하나 이상 골라주세요" 또는 "좋아요와 별로가 서로 상쇄돼서 취향을 알 수 없어요"를 보여준다.
4. **정렬**: sim 내림차순. 동점이면 원래 인덱스 순서를 유지한다(안정 정렬, JS `sort`는 안정 정렬이다).
5. **이웃 구간**: `n = 4779`. 강도 0은 상위 50명이다. 강도 1~5는 `order.slice(Math.round(lo*n), Math.round(hi*n))`이다 (956, 1912, 2867, 3823, 4540, 4779. 0.5 경계는 없어서 `Math.round`와 파이썬 `round`가 같다).
6. **그룹 점수**: 이웃 중 그 스타일 값이 있는(NaN 아닌) 사람들의 평균이다. 그런 사람이 5명 미만이면 NaN이다.
7. **강도 1~5 = 대비 점수**: `구간 그룹 점수 − (상위 50명 그룹 점수, NaN이면 0)`. 구간 점수가 NaN이면 결과도 NaN이다.
8. 좋아요·별로를 누른 스타일은 NaN으로 빼고, 점수 내림차순 상위 5개를 고른다(NaN 제외, 동점은 인덱스 순). 5개가 안 되면 있는 만큼만 보여준다.
9. 강도 0~5 결과는 입력이 바뀔 때 **6개를 한 번에 계산해서 캐시**하고, 슬라이더는 캐시만 바꿔 보여준다.

### 4.3 검증 값 (반드시 통과)

위 로직을 `web_data.json`의 **float32 평점표**로 파이썬에서 돌린 결과(안정 정렬)다. 파트2 노트북·PPT 예시와 같다.

**테스트 A**: 좋아요 = American Adjunct Lager, Euro Pale Lager / 별로 = Irish Dry Stout (카스·하이네켄 좋아요, 기네스 별로)

| 강도 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 0 | Flanders Oud Bruin (0.407) | Dortmunder / Export Lager (0.346) | California Common / Steam Beer (0.291) | Gueuze (0.241) | English Bitter (0.232) |
| 3 | Keller Bier / Zwickel Bier (0.560) | Rauchbier (0.499) | Kristalweizen (0.416) | Belgian Strong Dark Ale (0.352) | English Barleywine (0.351) |
| 5 | Keller Bier / Zwickel Bier (0.445) | Rauchbier (0.426) | English Barleywine (0.394) | Chile Beer (0.383) | Bière de Champagne / Bière Brut (0.378) |

**테스트 C**: 좋아요 = American Adjunct Lager, Euro Pale Lager / 별로 없음 (카스·하이트 좋아요, 13번 슬라이드 예시)

| 강도 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 0 | Kölsch (0.570) | Flanders Red Ale (0.356) | Wheatwine (0.267) | Berliner Weissbier (0.243) | English Bitter (0.227) |
| 5 | Chile Beer (1.107) | Smoked Beer (0.386) | Old Ale (0.353) | English Strong Ale (0.349) | American Strong Ale (0.313) |

**테스트 D**: 좋아요 = American IPA, American Double / Imperial IPA, English India Pale Ale (IPA), Belgian IPA / 별로 없음 (파트5 IPA파 예시, 15번 슬라이드. 스타일 단위 함수로 직접 호출)

| 강도 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 5 | Low Alcohol Beer (1.192) | Light Lager (0.431) | American Adjunct Lager (0.392) | Bière de Garde (0.348) | English Dark Mild Ale (0.320) |

- 추천 함수는 **맥주가 아니라 스타일 이름 배열**을 받도록 만든다 (`recommendStyles(likedStyles, dislikedStyles, level)`). 그래야 테스트 D처럼 바로 검증할 수 있다.
- `index.html?test=1`로 열면 세 테스트(A·C·D)를 돌려서 콘솔에 PASS/FAIL과 차이를 출력한다. 점수는 소수 셋째 자리 반올림으로 비교한다. 평소에는 테스트 코드가 실행되지 않게 한다.
- 순위 4~5위가 동점 근처(예: 테스트 A 강도 3의 0.352와 0.351)라서 순서만 다르면, 정렬 안정성과 부동소수 합산 순서부터 점검한다.

---

## 5. 화면 구성

모바일 우선(청중이 QR로 접속)으로 만들고, 발표 화면(노트북 1440px 프로젝터)에서도 보기 좋아야 한다. 본문 최대 폭은 약 760px로 가운데 정렬한다.

### 5.0 히어로
- 작은 라벨: `경영경제데이터소프트웨어 팀 프로젝트`
- 제목: `정반대 맥주 추천기`
- 질문 문구 (PPT 도입부와 연결): `늘 같은 메뉴만 고르고 있지는 않나요?`
- 한 줄 설명: 마셔본 맥주 몇 개를 고르면, 나와 취향이 먼 사람들이 좋아한 맥주를 찾아준다는 내용
- 버튼: `내 반대편 찾기` → 1단계로 스크롤

### 5.1 1단계: 마셔본 맥주 고르기
- `seed_beers.json`의 맥주를 카드 그리드로 보여준다 (모바일 2열, 데스크톱 3~4열).
- 카드 내용: 한글 이름(크게), 영문 이름(작게), 스타일, **군집 색 점 + 군집 이름**
- 버튼 두 개 `좋아요` / `별로`. 한 번 더 누르면 해제된다. 둘 중 하나만 선택된다.
- 안내: `좋아요를 하나 이상 고르면 추천이 시작돼요. 별로는 선택이에요.`
- `초기화` 버튼

### 5.2 2단계: 취향 지도와 추천
**강도 슬라이더** (0~5, 단계마다 이름 표시. 파트2 `LEVEL_NAME`):

| 강도 | 이름 |
|---|---|
| 0 | 평소 취향 |
| 1 | 살짝 옆길 |
| 2 | 낯선 동네 |
| 3 | 반대편 입구 |
| 4 | 거의 정반대 |
| 5 | 완전 정반대 |

**취향 지도 (SVG)**:
- 104개 스타일을 점으로 찍고 군집 색으로 칠한다. 아래에 범례를 둔다.
- 점에 마우스를 올리거나 탭하면 스타일 이름, 군집, 평균 평점, 리뷰 수를 툴팁으로 보여준다.
- **내 위치**: 좋아요 스타일 좌표의 평균(같은 스타일 좋아요가 여러 번이면 그만큼 가중)이다. 별 모양 마커와 `나` 라벨로 표시한다.
- 별로 스타일은 작은 × 표시를 한다.
- **추천 스타일 표시**: 현재 강도의 추천 5개 점을 크게 키우고 순위 숫자를 붙인다. **내 위치에서 각 추천 점까지 점선**을 긋는다. 나머지 점은 흐리게 한다.
- 강도를 바꾸면 선과 강조가 부드럽게(약 300ms) 전환된다.
- 축 라벨 네 개(3.2 참고)를 표시한다.

**추천 목록** (지도 아래):
- 순위, 스타일 이름, 군집 태그(색), 내 위치에서 지도상 거리
- 스타일별 대표 맥주 최대 3개: 이름, 양조장, 도수, 평점 (`top_beers`). 비어 있으면 "대표 맥주 정보 없음"
- 강도 0일 때 제목은 "당신 취향의 맥주", 1~5일 때는 "당신의 반대편에서 온 맥주"

### 5.3 푸터
- 데이터 출처: `BeerAdvocate 리뷰 데이터 (McAuley et al., SNAP Stanford / Kaggle 공개본), 비상업·학습 목적으로 사용`
- 한계: `2012년까지의 데이터 · 미국 크래프트 맥주 중심 · 실제 사용자 반응은 검증하지 않은 시연용`
- 방법 한 줄: `사용자 기반 협업필터링 · 코사인 유사도 · 강도 1~5는 대비 점수(먼 그룹 점수 − 비슷한 50명 점수)`
- 팀원 이름

---

## 6. 디자인 (팀 PPT와 맞춘다)

PPT는 **빈티지 맥줏집 메뉴판** 톤이다. 머스터드 배경, 짙은 갈색 글자, 크림색 액자 패널, 판화풍 홉·맥주잔 일러스트를 쓴다. 웹도 같은 인상을 주되 단순하게 만든다.

### 6.1 색 (PPT에서 추출)

| 역할 | 값 | 용도 |
|---|---|---|
| 머스터드 (메인 배경) | `#EEB027` | 페이지 배경, 히어로 |
| 크림 (패널) | `#FBDC97` | 카드, 지도 배경, 액자 안쪽 |
| 연한 크림 | `#FDF3DC` | 지도 플롯 영역, 입력 카드 기본 |
| 짙은 갈색 (글자·선) | `#553320` | 본문, 제목, 테두리 |
| 중간 갈색 | `#81603F` | 보조 글자, 비활성 |
| 다크 섹션 | `#2A1A10` | 강조 섹션 배경(선택) |

- 대비 (계산값): `#553320`은 머스터드 5.8:1, 크림 8.4:1, 연한 크림 10.1:1로 모두 AA를 통과한다. `#81603F`는 머스터드 3.0:1, 크림 4.3:1이라 **작은 글자는 연한 크림(5.2:1) 위에서만** 쓴다. 머스터드 위 보조 글자는 `#553320`에 투명도를 주지 말고 크기와 굵기로 위계를 나눈다.
- 좋아요 선택 상태: 갈색 배경 + 크림 글자. 별로 선택 상태: 크림 배경 + 갈색 테두리 + × 아이콘

### 6.2 군집 색 (지도)
머스터드·크림 톤 안에서 6개가 확실히 구분되도록 한다. 크림 배경(`#FDF3DC`) 위에서 서로 구분이 안 되면 조정해도 된다.

| cluster | 색 |
|---|---|
| 0 대중 라거·가향맥주계 | `#4A2C17` 짙은 갈색 |
| 1 클래식 에일계 | `#E9AE2A` 황금 |
| 2 필스너·유럽 라거계 | `#B5502B` 적갈색 |
| 3 사워·와일드계 | `#7A8B3A` 올리브 |
| 4 진한 크래프트계 | `#8E5A9B` 보라 |
| 5 벨기에·밀맥주계 | `#3B6EA5` 파랑 |

- 팀 노트북 팔레트(PPT 그래프와 동일). 지도에서는 군집마다 점 모양(원·사각·삼각·마름모·역삼각·육각)을 달리해 색과 함께 구분한다.

- 색만으로 구분하지 않도록 범례에 이름을 쓰고, 툴팁에도 군집 이름을 넣는다.

### 6.3 글꼴
- 한글 본문·제목: **Pretendard** (CDN: `https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css`). 제목 ExtraBold, 본문 Regular
- 영문 대문자 제목 (PPT는 Glacial Indifference): 웹폰트가 없으니 Google Fonts **Questrial**로 대체한다. 대문자, 자간 `0.12em`. 예: 섹션 위 작은 라벨 `STEP 1`, `TASTE MAP`
- PPT에 손글씨체(교보손글씨 2020)도 있다. 웹에서는 쓰지 않는다.

### 6.4 모양
- **액자 패널**: PPT의 "모서리가 안으로 파인 이중 테두리" 액자를 따라 한다. 바깥 2px 갈색 테두리 + 6px 안쪽 1px 갈색 테두리, 네 모서리는 오목하게 깎는다 (`radial-gradient` 마스크나 SVG 테두리로 구현). 히어로 제목 박스와 섹션 패널에 쓴다. 카드에는 쓰지 말고 단순한 1px 테두리에 radius 12px를 쓴다.
- 제목 아래에 PPT처럼 **양 끝에 점이 있는 가로선** 장식을 둔다.
- 일러스트는 넣지 않는다. 필요하면 단색 갈색 SVG로 간단한 홉이나 맥주잔 아이콘 정도만 쓴다. 외부 이미지는 쓰지 않는다.
- 그림자는 쓰지 않거나 아주 약하게 한다. 평면적인 인쇄물 느낌을 유지한다.

---

## 7. 작업 순서

1. **데이터 확인**
   - `data/web_data.json`, `data/style_map.csv`, `data/seed_beers.json`이 있는지 확인한다.
   - `tools/verify_seeds.py`를 작성한다. `beer_reviews_clean.csv` 경로를 인자로 받아 `pending` 맥주 이름으로 검색하고, 상위 3개 후보의 `beer_beerid, beer_name, brewery_name, beer_style, 리뷰 수`를 출력한다.
   - 사용자에게 CSV(팀 드라이브 `prep/beer_reviews_clean.csv`, 약 180MB)가 로컬에 있는지 물어본다. 있으면 실행해서 `id`, `en`, `style`을 채우고 `status`를 `verified`로 바꾼다. 없으면 `pending`인 채로 진행하고 마지막에 다시 알린다.
2. **로직 먼저**: 데이터 로드, 디코딩, `recommendStyles`, `?test=1` 자체 테스트를 만든다. **테스트 A·B가 PASS할 때까지 UI를 만들지 않는다.**
3. **1단계 입력 UI**
4. **지도 + 슬라이더 + 추천 목록**
5. **디자인 적용** (6장)
6. **점검**: 모바일 폭 375px, 데스크톱 1440px. 좋아요 0개, 좋아요·별로 상쇄, 추천 5개 미만인 경우. 콘솔 에러 0개
7. **배포**: GitHub Pages (사용자 GitHub `susuu-m6`, 레포 이름은 사용자에게 묻는다). `main` 브랜치 루트 배포. 배포 URL이 열리고 데이터가 로드되는지 확인한다.
8. **QR**: 배포 URL로 `qr.png`(1000px 이상, 여백 포함, 갈색 `#553320` 전경 + 흰 배경)를 만든다. 파이썬 `qrcode` 패키지를 써도 된다. PPT 마지막 장에 넣을 용도다.

---

## 8. 완료 기준

- [ ] `?test=1`에서 테스트 A·B 모두 PASS
- [ ] 6개 군집이 모두 입력 카드에 있다 (`pending`이 남아 있으면 사용자에게 보고)
- [ ] 좋아요 1개만 골라도 강도 0~5 추천이 다 나온다
- [ ] 슬라이더를 움직이면 지도 강조·점선·목록이 같이 바뀐다
- [ ] 모바일에서 가로 스크롤이 없다
- [ ] 첫 로드부터 추천 표시까지 3초 이내 (모바일 LTE 기준 체감)
- [ ] 콘솔 에러 0개, 코드 주석 0개
- [ ] GitHub Pages URL과 `qr.png` 전달
