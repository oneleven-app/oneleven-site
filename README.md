# oneleven-site

(주)원일레븐 회사 소개 페이지. 정적 HTML — 빌드 과정 없음.

## 구조
```
index.html          단일 페이지 (인라인 CSS)
img/                로고·제품 이미지
favicon.png
```

## 배포
ops VM(nginx)에서 git pull 방식으로 서빙한다. scp 사용 금지.

```bash
ssh eleven-gcp-ops
cd /var/www/oneleven && git pull
```

## 수정 시 주의
- 지표(가입자·대여 건수 등)는 실제 DB 기준 값이다. 갱신 시 근거를 남길 것.
- 퀀트 섹션의 수치는 백테스트 검증 결과이며, 투자 권유로 읽히지 않도록 문구를 유지할 것.
