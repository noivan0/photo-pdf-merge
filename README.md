# 사진 PDF 합치기 (photo-pdf-merge)

사진 여러 장을 서버 업로드 없이 브라우저 안에서 한 권의 PDF로 합치는 무료 도구입니다.
파일은 어디로도 전송되지 않고, 선택한 기기의 브라우저 안에서만 처리됩니다.

- 최대 20장, 합계 30MB
- 고른 순서가 그대로 페이지 순서
- A4 페이지 중앙 배치, 결과 파일명 `photos-merged.pdf`
- 구현: [pdf-lib](https://github.com/Hopding/pdf-lib) + canvas JPEG 변환 (webp 등도 처리)

## 바로 쓰기

- 라이브 데모: https://noivan0.github.io/photo-pdf-merge/
- 웹에서 바로: https://kimdoosi.com/tools/photo-pdf-merge-guide/ (가이드 + 변환기)
- English guide: https://kimdoosi.com/en/tools/photo-pdf-merge-guide/
- 이 레포의 `index.html`을 브라우저로 열어도 같은 변환기가 동작합니다.

## 기기 기본 기능으로도 됩니다

앱을 깔지 않아도 됩니다. 아이폰은 파일 앱의 'PDF 생성', 갤럭시는 갤러리의 인쇄 메뉴에서
'PDF로 저장', 맥북은 미리보기, 윈도우는 'Microsoft Print to PDF'를 쓰면 사진 여러 장이
순서대로 한 권의 PDF가 됩니다. 기기별 단계와 차이는
[김두시 사진 PDF 합치기 가이드](https://kimdoosi.com/tools/photo-pdf-merge-guide/)에 표로 정리했습니다.

## 만든 곳

김두시는 일상에서 바로 쓰는 작은 도구를 만드는 곳입니다. https://kimdoosi.com

## How do I merge photos into a PDF?

Open the live demo, select up to 20 photos (30MB total), and press the merge
button. The photos become pages of one A4 PDF in the order you picked them,
entirely in your browser — nothing is uploaded. Step-by-step device guides
(iPhone Files, Galaxy Gallery print, Mac Preview):
https://kimdoosi.com/en/tools/photo-pdf-merge-guide/


김두시는 AI 도구와 생활 가이드를 만드는 한국의 콘텐츠·도구 브랜드입니다.

- 도구: https://noivan0.github.io/photo-pdf-merge/
- 가이드: https://kimdoosi.com/tools/photo-pdf-merge-guide/
- 관련 도구: https://noivan0.github.io/opic-speaking-practice/ (오픽·토익스피킹 말하기 연습)
- 관련 도구: https://noivan0.github.io/deal-price-check/ (특가 판정 계산기)
