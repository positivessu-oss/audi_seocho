# 아우디 서초 · 정안수 과장 상담 페이지

KCC오토리움 아우디 서초전시장 정안수 과장의 공개 상담 페이지입니다.
GitHub Pages로 서비스됩니다: <https://positivessu-oss.github.io/audi_seocho/>

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체(디자인·재고 목록·현금 견적기·견적서 요청·시승 신청·연락 링크). 파일 하나로 완결되며 인라인 재고 데이터를 함께 담고 있어, `inventory.json`을 못 불러와도 화면이 그대로 뜹니다. |
| `inventory.json` | 재고 데이터. 페이지가 열릴 때 `./inventory.json`을 먼저 불러와 이 파일 내용으로 화면을 다시 그립니다(캐시 방지 쿼리 포함). |
| `images/` | 차종별 이미지 10장 |
| `.nojekyll` | GitHub Pages가 파일을 가공 없이 그대로 올리도록 하는 표시 파일 |

## 재고 갱신 방법

`inventory.json` 한 파일만 바꿔서 `main`에 푸시하면 됩니다. `index.html`은 건드리지 않아도 됩니다.

```bash
# 1) CRM4U > 판매관리 > 재고차량관리 > 재고차량조회(신규)에서 내려받은 원본을
#    {"meta":{"asOf":"YYYY-MM-DD HH:MM","combos":건수,"assignable":배정가능합계},"items":[...]}
#    형태로 변환 (문의: 담당)
# 2) 파일 교체 후
git add inventory.json
git commit -m "재고 갱신 YYYY-MM-DD HH:MM"
git push origin main
```

푸시 후 GitHub Pages 반영까지 보통 30초~2분 걸립니다. 페이지 상단의 `CRM4U 재고 · … 기준 · 배정가능 …대` 문구가 `inventory.json`의 `meta` 값으로 표시되므로, 그 숫자가 바뀌었는지로 반영 여부를 확인할 수 있습니다.

## index.html 수정 방법

이 저장소의 `index.html`은 손으로 고치지 말고 미니앱 원본에서 다시 빌드합니다.

```bash
python3 ../gh-audi-seocho-tools/build_site.py /workspace/mini-apps/audi-seocho-ansu /workspace/work/gh-audi-seocho
```

`build_site.py`가 재고 실시간 로딩·OG 태그·"기준 시각" 표시를 패치해 넣습니다. 빌드 뒤 `git add index.html && git commit && git push origin main`.

## 견적서 요청

고객이 고른 차종·색상·현금 견적·대차·시승 항목은 `견적서 요청` 섹션에 쌓이고, `문자로 견적서 요청하기` 버튼이 `sms:01079138298?body=…`(iOS는 `&body=…`) 링크로 문자 앱을 본문과 함께 엽니다. PC에서는 `문자 복사`로 복사해 카톡·전화에 붙여넣습니다.

## inventory.json 형식

```json
{
  "meta": { "asOf": "2026-12-08 10:52", "combos": 52, "assignable": 142 },
  "items": [
    {
      "m": "A6",              // 모델 (RSQ8은 RS Q8로 표기)
      "t": "A6 40 TFSI Advanced (5.0%)",  // 트림 원문
      "r": 5.0,               // 개별소비세율 3.5 | 5.0
      "ext": "2YA2", "int": "FW",   // 외장/내장 코드
      "u": 3, "a": 3, "as": 0, "aw": 0,   // 보유/배정가능/배정완료/배정대기
      "p": 68800000,          // 소비자가(원)
      "loc": { "PDI": 3 },    // 보관 위치
      "rm": {}                // 특이사항(리콜작업필요 등)
    }
  ]
}
```
