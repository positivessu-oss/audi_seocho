# 아우디 서초 · 정안수 과장 상담 페이지

KCC오토리움 아우디 서초전시장 정안수 과장의 공개 상담 페이지입니다.
GitHub Pages로 서비스됩니다: <https://positivessu-oss.github.io/audi_seocho/>

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체(디자인·차종 카탈로그·현금견적서 요청·견적서 요청·시승 신청·연락 링크). 파일 하나로 완결되며 인라인 카탈로그 데이터를 함께 담고 있어, `inventory.json`을 못 불러와도 화면이 그대로 뜹니다. |
| `inventory.json` | 차종·트림·색상·소비자가 카탈로그. 페이지가 열릴 때 `./inventory.json`을 먼저 불러와 이 파일 내용으로 화면을 다시 그립니다(캐시 방지 쿼리 포함). 재고 목록에 없는 공식 판매 트림도 `gh-audi-seocho-tools/lineup.json`에서 합쳐 넣어, 차종 카드·상세 모달·현금견적서 요청의 트림 선택에 모든 트림이 나옵니다(색상 코드 없는 트림은 0대). |
| `inventory-live.enc.json` | 딜러 전용 실시간 재고(업데이트 시각·배정가능·가용)를 비밀코드로 AES-256-GCM 암호화한 파일(`{v,salt,iv,ct}`). 비밀코드는 이 저장소 어디에도 적지 않습니다. |
| `images/` | 차종별 이미지 10장 + 히어로 포스터 |
| `.nojekyll` | GitHub Pages가 파일을 가공 없이 그대로 올리도록 하는 표시 파일 |

## 재고 대수는 공개 화면에 싣지 않습니다

이 페이지는 **일반 방문자에게 차량 대수·보관 위치·CRM 연동 문구를 공개하지 않습니다.**
고객 화면의 차량 대수 자리에는 `재고문의`만 나오고, 실제 재고는 상담에서 확인합니다.
`index.html`과 `inventory.json` 어디에도 대수 숫자를 넣지 마세요.

딜러가 페이지 푸터의 `🔒 딜러 전용` 버튼을 눌러 비밀코드를 입력하면(또는 `?code=...`로 접속하면)
브라우저에서 `inventory-live.enc.json`을 복호화해 배정가능 대수·가용 재고·업데이트 시각만 보여 주고,
`다시 잠그기`로 언제든 일반 화면으로 돌아갑니다. 비밀코드 평문과 복호화 키는 `index.html`에 없습니다.

## 카탈로그·실시간 재고 갱신 방법

`inventory.json`과 `inventory-live.enc.json` 두 파일만 바꿔서 `main`에 푸시하면 됩니다. `index.html`은 건드리지 않아도 됩니다.
모든 소비자가는 개별소비세 정상 세율 5.0% 기준 하나로만 표시합니다.

```bash
# 1) CRM4U > 판매관리 > 재고차량관리 > 재고차량조회(신규)에서 조회한 원본(json)을
#    INVENTORY_SECRET 환경변수(비밀코드는 저장소 밖에서만 관리)와 함께 변환
#    INVENTORY_SECRET=... python3 ../gh-audi-seocho-tools/make_inventory.py <crm-export.json> .
#    (inventory.json에는 가격·트림·색상만, inventory-live.enc.json에는 암호화된 배정가능·가용·업데이트 시각만)
# 2) 파일 교체 후
git add inventory.json inventory-live.enc.json
git commit -m "재고 카탈로그 갱신 YYYY-MM-DD HH:MM"
git push origin main
```

푸시 후 GitHub Pages 반영까지 보통 30초~2분 걸립니다. 페이지의 차종 카드에 새 트림·가격이 보이면 반영된 것입니다.

## index.html 수정 방법

이 저장소의 공개 `index.html`은 미니앱 원본(`mini-apps/audi-seocho-ansu/index.html`)과 같은 내용을 쓰되, 페이지 상단 주행 영상(`assets/concept-c-hero.mp4`)과 링크 미리보기(OG) 태그, `inventory.json` 실시간 로딩만 더 들어 있습니다. 문구나 기능을 고칠 때는 미니앱 원본을 고치고 아래 빌드로 공개본을 다시 만듭니다.

```bash
python3 ../gh-audi-seocho-tools/build_site.py /workspace/mini-apps/audi-seocho-ansu /workspace/work/gh-audi-seocho
```

빌드 뒤 `git add index.html && git commit && git push origin main`.
(빌드가 상단 영상 히어로·OG 태그·로더를 함께 넣습니다.)

## 현금견적서 요청

`현금견적서 요청` 섹션은 현금 일시불 견적서를 바로 요청하는 화면입니다(계산기·할인 입력 없음).차종 → 트림 → 등록 지역(17개 시·도)을 고르면 `현금견적서 요청 (문자)` 버튼이 고른 조건 그대로 `sms:01079138298?body=…` 링크를 열고, `카톡 1:1로 요청` 버튼은 요청 내용을 복사한 뒤 오픈채팅을 엽니다. 트림 목록은 재고와 관계없이 아우디 코리아 공식 판매 트림 전체입니다.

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

대수(`u`·`a`·`as`·`aw`), 보관 위치(`loc`), 특이사항(`rm`), 기준 시각(`meta`)은 `inventory.json`에 쓰지 않습니다.
대수는 `inventory-live.enc.json`에만 비밀코드로 암호화해 넣습니다(배정가능·가용·업데이트 시각만, 보관 위치·특이사항·배정완료·배정대기는 암호문에도 넣지 않음).
CRM 원본은 `downloads/crm-inventory-latest.json`에만 두고, 공개용 변환은 `make_inventory.py`가 합니다.

같은 트림·외장·내장 조합은 한 줄로 합칩니다. 예전 형식처럼
트림명에 `(3.5%)` / `(5.0%)` 꼬리표가 붙어 있거나 감면 세율 가격이 섞여 들어와도,
페이지와 `make_inventory.py`(`normalize_inventory.py`)가 트림별 정상 세율 5.0% 가격 하나로
맞춰 그리므로 차종 카드와 현금견적서 요청의 금액이 어긋나지 않습니다.
