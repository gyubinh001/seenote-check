# seenote-check — SeeNote Check

「SeeNote Check」 · MVP 3호

**Live:** https://gyubinh001.github.io/seenote-check/

계약서 · 영수증 · 약관을 붙여넣으면 위험한 문장만 형광펜처럼 1초에 표시하고, 탭하면 쉬운 해석과 '수정 요청 멘트'를 보여 주는 로컬 규칙 기반 체크 데모입니다.
단일 `index.html` 파일로 동작하며 외부 서버 · 외부 AI · API · 실제 결제가 없습니다.

## 구성
- `index.html` — 앱 본체 (단일 파일, 로컬 규칙 엔진 내장)
- `privacy.html` — 개인정보처리방침
- `terms.html` — 이용약관
- `og-image.png` — 카카오톡 · SNS 공유 미리보기 이미지 (1200×630)

## 링크
- 이용약관: https://gyubinh001.github.io/seenote-check/terms.html
- 개인정보처리방침: https://gyubinh001.github.io/seenote-check/privacy.html
- 문의: [GitHub Issues](https://github.com/gyubinh001/seenote-check/issues)

## 안내
- **법률 자문이 아닌 참고용 체크리스트입니다.** 분석 결과는 일반 참고 정보이며 법적 효력이나 분쟁 결과를 보장하지 않습니다. 중요한 계약 · 결제는 변호사 · 공인중개사 등 전문가와 상담하세요.
- 화면의 요금제(건당 1,900원 / 월 5,900원 / Global $4.99/mo)는 준비 중인 목업이며 실제 결제가 일어나지 않습니다.
- 입력한 텍스트는 브라우저 안에서만 처리되며 어디에도 전송 · 저장되지 않습니다 (`localStorage`조차 사용하지 않습니다).
