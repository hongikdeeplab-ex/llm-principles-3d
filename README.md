# LLM의 원리

LLM이 답을 만드는 과정을 네 겹(Interface, System Prompt, Model, Training)으로 보여 주는 Three.js 3D 웹 페이지입니다.

- `index.html` — 페이지 전체 (Three.js, 설명 패널, 원리·사례 재생, 연구 보기)
- `data.js` — 성찰·학습 지원 LLM 연구 목록. 페이지가 읽는 원본
- `data/studies.csv` — 같은 목록을 엑셀에서 열 수 있게 내보낸 파일
- `lib/` — Three.js 0.170과 애드온

## 연구 데이터 열
제목, 저자·연도, 바꾼 겹(T Training · M Model · P System Prompt · U Interface), 바꾼 것, 평가 방식(yes 사람이 써 보고 평가 · role 역할 참여자 · sim LLM 시뮬레이션 · none 사용자 없음 · unk 확인 불가), 하위 단계, DOI

분류는 초록 기준이며 원문 확인 전입니다.

## 로컬 실행
```
python3 -m http.server 8765
```
