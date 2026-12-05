# 민지네 꿀템 — 공식 링크 페이지

인스타그램 · 유튜브 프로필에 연결하는 쇼핑 링크 페이지입니다.

- `index.html` — 페이지 본체 (모바일 우선, 단일 파일)
- `thumbs/r008.jpg` ~ `thumbs/r012.jpg`, `thumbs/r014.jpg`·`thumbs/r014b.jpg` — 상품 카드 왼쪽 썸네일 (320×320 JPG)
- `profile.png` — 프로필 이미지
- `apple-touch-icon.png` — 홈 화면 추가용 아이콘

상품 링크를 바꾸려면 `index.html` **맨 위**(`<head>` 안)의 `PICKLOG_LINKS` 값을
쿠팡 파트너스 단축 주소로 바꾸면 됩니다. 키(`R008`~`R012`·`R014`·`R014B`)는 내부 관리용
상품번호로, 화면에는 표시되지 않습니다.

## 지금 올라가 있는 상품 (2026-12-05)

| 키 | 상품 | 링크 |
|---|---|---|
| R008 | 텔레신 마스터샷 3.5배 망원렌즈 그립킷 (아이폰 17 Pro / 16 Pro) | `link.coupang.com/a/i9V4Hqij0K` |
| R009 | 스테이지크 STAGEEK GX3 블랙잉크 젤펜 0.7mm (3색+리필 세트) | `link.coupang.com/a/i9WibKN6HY` (판매자 제한 → 검색결과 링크) |
| R010 | 나이키 NSW 테크플리스 하이웨스트 여성 와이드 팬츠 그레이 (FV8053-063) | `link.coupang.com/a/i9WdCBCU6S` |
| R011 | 산타 주전자 LED 불빛 조명 (크리스마스 야외 장식등) | `link.coupang.com/a/jaUOl61gMC` |
| R012 | 크록스 탈부착 털 내피 (겨울 클로그 방한 내피) | `link.coupang.com/a/jaUPlStEA0` |
| R014 | 7호 ① 신안 천일염 간수뺀 굵은소금 10kg (떡국 비법 재료) | `link.coupang.com/a/jcuo1OGKTQ` |
| R014B | 7호 ② 청정원 맛선생 참치액 560g (떡국 비법 재료) | `link.coupang.com/a/jcurjhK9V6` |

페이지에는 금액을 표기하지 않습니다(구성·가격은 쿠팡 상품 페이지에서 확인).
링크·상품 정보만 관리하고, 가격은 이 문서에도 적지 않습니다.

새 상품을 추가할 때는 `#cards` 안의 카드 하나를 복사해 `data-link`(링크 키),
`data-num`(상품번호), `data-cat`(카테고리), `data-keywords`(검색어)를 맞추고,
`PICKLOG_LINKS`에 같은 키의 단축 링크를 넣은 뒤 같은 이름의 썸네일을 `thumbs/`에
넣어 주세요. 카테고리 탭은 지금 `hidden` 상태이고, 검색창은 그대로 노출됩니다.
