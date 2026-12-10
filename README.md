# 아우디 서초 · 정안수 과장 상담 페이지

KCC오토리움 아우디 서초전시장 정안수 과장의 공개 상담 페이지입니다.
GitHub Pages로 서비스됩니다: <https://positivessu-oss.github.io/audi_seocho/>

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체(디자인·차종 카탈로그·현금 견적기·견적서 요청·시승 신청·연락 링크). 파일 하나로 완결되며 인라인 카탈로그 데이터를 함께 담고 있어, `inventory.json`을 못 불러와도 화면이 그대로 뜹니다. |
| `inventory.json` | 차종·트림·색상·소비자가 카탈로그. 페이지가 열릴 때 `./inventory.json`을 먼저 불러와 이 파일 내용으로 화면을 다시 그립니다(캐시 방지 쿼리 포함). |
| `images/` | 차종별 이미지 10장 |
| `.nojekyll` | GitHub Pages가 파일을 가공 없이 그대로 올리도록 하는 표시 파일 |

## 재고 대수는 싣지 않습니다

2026-12-10부터 이 페이지는 **차량 대수·보관 위치·CRM 연동 문구를 공개하지 않습니다.**
고객 화면의 차량 대수 자리에는 `재고문의`만 나오고, 실제 재고는 상담에서 확인합니다.
`index.html`과 `inventory.json` 어디에도 대수 숫자를 다시 넣지 마세요.

## 카탈로그 갱신 방법

`inventory.json` 한 파일만 바꿔서 `main`에 푸시하면 됩니다. `index.html`은 건드리지 않아도 됩니다.
모든 소비자가는 개별소비세 정상 세율 5.0% 기준 하나로만 표시합니다.

```bash
# 1) CRM4U > 판매관리 > 재고차량관리 > 재고차량조회(신규)에서 내려받은 원본을
#    {"items":[{"m","t","r","ext","int","p"}]} 형태로 변환
#    python3 ../gh-audi-seocho-tools/make_inventory.py <crm-export.json> .
#    (make_inventory.py가 대수·위치·특이사항을 빼고 가격·트림·색상만 남깁니다)
# 2) 파일 교체 후
git add inventory.json
git commit -m "재고 카탈로그 갱신 YYYY-MM-DD HH:MM"
git push origin main
```

푸시 후 GitHub Pages 반영까지 보통 30초~2분 걸립니다. 페이지의 차종 카드에 새 트림·가격이 보이면 반영된 것입니다.

## index.html 수정 방법

이 저장소의 공개 `index.html`은 미니앱 원본(`mini-apps/audi-seocho-ansu/index.html`)과 같은 내용을 쓰되, 페이지 상단 주행 영상(`assets/concept-c-hero.mp4`)과 링크 미리보기(OG) 태그, `inventory.json` 실시간 로딩만 더 들어 있습니다. 문구나 기능을 고칠 때는 두 파일을 함께 고치고, 필요하면 아래 빌드로 OG 태그·로더를 다시 넣습니다.

```bash
python3 ../gh-audi-seocho-tools/build_site.py /workspace/mini-apps/audi-seocho-ansu /workspace/work/gh-audi-seocho
```

빌드 뒤 `git add index.html && git commit && git push origin main`.
(빌드는 상단 영상 히어로를 넣지 않으므로, 영상이 필요한 경우 `index.html`의 히어로 부분을 확인하세요.)

## 견적서 요청

`내 차 시세 · 대차 상담` 폼은 차량번호·현재 차종·연식·주행거리에 더해 외장/내장 색상과 사고 유무(무사고 / 단순 교환 / 사고 이력 + 사고 내용)를 받고, 담을 때 `색상(외/내)`·`사고 유무` 줄로 카드와 문자 본문에 들어갑니다. 비워 둔 색상 줄은 문자에서 빠집니다.

고객이 고른 차종·색상·현금 견적·대차·시승 항목은 `견적서 요청` 섹션에 쌓이고, `문자로 견적서 요청하기` 버튼이 `sms:01079138298?body=…`(iOS는 `&body=…`) 링크로 문자 앱을 본문과 함께 엽니다. PC에서는 `문자 복사`로 복사해 카톡·전화에 붙여넣습니다.

## inventory.json 형식

```json
{
  "items": [
    {
      "m": "A6",              // 모델 (RSQ8은 RS Q8로 표기)
      "t": "A6 40 TFSI Advanced",  // 트림명 — 세율 꼬리표((3.5%) 등)는 붙이지 않는다
      "r": 5.0,               // 세율은 항상 5.0 (개별소비세 정상 세율 단일 기준)
      "ext": "2YA2", "int": "FW",   // 외장/내장 코드
      "p": 68800000           // 소비자가(원) — 개별소비세 5.0% 정상 세율 기준
    }
  ]
}
```

대수(`u`·`a`·`as`·`aw`), 보관 위치(`loc`), 특이사항(`rm`), 기준 시각(`meta`)은 공개 파일에 쓰지 않습니다.
CRM 원본은 `downloads/crm-inventory-latest.json`에만 두고, 공개용 변환은 `make_inventory.py`가 합니다.

같은 트림·외장·내장 조합은 한 줄로 합칩니다. 예전 형식처럼
트림명에 `(3.5%)` / `(5.0%)` 꼬리표가 붙어 있거나 감면 세율 가격이 섞여 들어와도,
페이지와 `make_inventory.py`(`normalize_inventory.py`)가 트림별 정상 세율 5.0% 가격 하나로
맞춰 그리므로 차종 카드와 현금 견적기의 금액이 어긋나지 않습니다.
