# 🧪 YBM 수학 문제은행 - 테스트 가이드

## ⚠️ 중요: 반드시 개발자 도구를 열고 테스트하세요!

### 1단계: 파일 압축 풀기
```
ybm-math-prototype.zip 압축 해제
```

### 2단계: 브라우저에서 열기
```
index.html을 Chrome이나 Edge 브라우저로 열기
```

### 3단계: 개발자 도구 열기 (필수!)
```
F12 키 누르기 (또는 우클릭 > 검사)
```

### 4단계: Console 탭 확인
```
하단에 "Console" 탭 클릭
```

---

## 📝 페이지별 테스트

### 1. index.html
- [교사] 버튼 클릭
- Console 확인: 아무 메시지 없어야 정상

### 2. teacher-class-list.html (학급 목록)
**예상 화면:**
- 5개 학급 카드 표시 (1-1, 1-2, 2-1, 2-3, 3-2)
- 각 카드에 학생 수, 평가 횟수 표시

**Console 확인:**
```
아무 에러 없어야 정상
```

**만약 학급이 안 보이면:**
1. F12 > Console 탭
2. 다음 입력하고 Enter:
```javascript
localStorage.clear();
location.reload();
```

### 3. teacher-select-content.html (문제 출제)
**예상 화면:**
- 단원 선택 드롭다운에 4개 항목:
  - I. 자연수의 성질
  - II. 정수와 유리수
  - III. 문자와 식
  - IV. 좌표평면과 그래프

**Console 확인 (매우 중요!):**
```
📚 단원 데이터 로드: (4) ['I. 자연수의 성질', 'II. 정수와 유리수', ...]
✅ 단원 옵션 추가 완료: 4 개
```

**만약 단원이 안 보이면:**
1. Console에 다음 입력:
```javascript
sessionStorage.clear();
location.reload();
```

2. 여전히 안 보이면 Console에서 에러 메시지 확인:
   - `❌ 단원 select 요소를 찾을 수 없거나...` 메시지 확인
   - 스크린샷 찍어서 보내주세요

### 4. teacher-result.html (상세 결과 분석)
**예상 화면:**
- 학생별 성적 테이블: 15명
- 문제별 정답률 분석: 6개 문제

**Console 확인:**
```
문제 데이터: (6) [{…}, {…}, {…}, {…}, {…}, {…}]
학생 데이터: (15) [{…}, {…}, {…}, ...]
✅ 문제 렌더링 완료: 6 개
✅ 학생 렌더링 완료: 15 명
```

**만약 데이터가 안 보이면:**
Console에서 에러 메시지 확인:
- `❌ problemAnalysis 요소를 찾을 수 없습니다`
- `❌ studentResults 요소를 찾을 수 없습니다`

---

## 🐛 문제 해결

### 문제: "단원 선택"이 비어있어요
**해결:**
1. F12 > Console 탭 열기
2. 다음 입력:
```javascript
sessionStorage.clear();
location.reload();
```

### 문제: "학급 목록"이 비어있어요
**해결:**
1. F12 > Console 탭 열기
2. 다음 입력:
```javascript
localStorage.clear();
location.reload();
```

### 문제: Console에 에러가 많아요
**해결:**
1. Console 상단의 🗑️ (Clear console) 클릭
2. 페이지 새로고침 (F5)
3. 에러 메시지 스크린샷 보내주기

### 문제: Console이 뭔지 모르겠어요
**해결:**
1. 브라우저에서 F12 키 누르기
2. 하단에 나타나는 패널에서 "Console" 탭 클릭
3. 거기에 메시지가 나옵니다

---

## ✅ 정상 작동 확인

### teacher-select-content.html
```
✅ 단원 드롭다운에 4개 항목
✅ Console: "✅ 단원 옵션 추가 완료: 4 개"
```

### teacher-result.html  
```
✅ 학생 15명 테이블 표시
✅ 문제 6개 카드 표시
✅ Console: "✅ 학생 렌더링 완료: 15 명"
```

---

## 📸 문제 발생 시
다음 정보를 보내주세요:
1. Console 탭 스크린샷 (F12 > Console)
2. 어떤 페이지에서 문제 발생했는지
3. Console에 나온 에러 메시지

**Console 스크린샷 찍는 법:**
1. F12 눌러서 개발자 도구 열기
2. Console 탭 클릭
3. 전체 화면 스크린샷
