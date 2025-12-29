# 🧪 전체 플로우 테스트 가이드

## 발견된 문제와 수정 내용

### 🐛 발견된 주요 문제들

1. **teacher-create.html**
   - ❌ classList 기본값에 불필요한 데이터 (`["1-1","1-2"...]`)
   - ❌ 학급 생성 시 classList에 추가하지 않음
   - ✅ 수정: 빈 배열로 시작, 생성 시 classList.push()

2. **teacher-class-list.html**
   - ❌ classList 기본값에 불필요한 데이터
   - ❌ createQuestion 함수에서 빈 unitData/chapterData 전달
   - ✅ 수정: 빈 배열로 시작, 실제 데이터 전달

3. **teacher-select-content.html**
   - ❌ unitData의 모든 키를 순회 (잘못된 로직)
   - ❌ 차시 데이터가 로드되지 않음
   - ✅ 수정: 선택된 교과서의 단원만 표시, 차시 로드 로직 수정

## ✅ 완전한 플로우 테스트

### 1단계: 초기화
```
1. F12 (개발자 도구) 열기
2. Console 탭에서 실행:
   localStorage.clear()
   sessionStorage.clear()
3. 새로고침
```

### 2단계: 학급 생성
```
1. index.html 열기
2. "👨‍🏫 교사" 클릭
3. teacher-create.html로 자동 이동
4. "🎉 환영합니다!" 메시지 확인
5. 학급 선택: 1-1 (또는 직접 추가)
6. 교과서 선택: 중학교 수학 1
7. "학급 생성하기" 클릭
8. teacher-select-content.html로 자동 이동 확인
```

### 3단계: 문제 출제
```
1. 📚 단원 선택 드롭다운 확인
   - 4개 단원 표시되어야 함:
     - I. 자연수의 성질
     - II. 정수와 유리수
     - III. 문자와 식
     - IV. 좌표평면과 그래프

2. "I. 자연수의 성질" 선택

3. 📖 차시 선택 드롭다운 확인 (활성화됨)
   - 3개 차시 표시되어야 함:
     - 1. 소인수분해
     - 2. 최대공약수와 최소공배수
     - 3. 정수와 유리수

4. "1. 소인수분해" 선택

5. 🎯 난이도 선택
   - "중" 클릭

6. "다음 단계: 학생 초대 →" 버튼 활성화 확인

7. 버튼 클릭

8. teacher-waiting-room.html로 이동 확인
```

### 4단계: 학생 입장 및 평가 시작
```
1. 세션 정보 확인:
   - 학급: 1학년 1반
   - 교과서: 중학교 수학 1
   - 범위: I. 자연수의 성질 > 1. 소인수분해
   - 난이도: 중

2. QR 코드 및 참여 코드 표시 확인

3. 학생 입장 시뮬레이션 대기 (3초마다 자동 추가)

4. "🚀 평가 시작하기" 버튼 활성화 확인 (학생 1명 이상)

5. 버튼 클릭

6. teacher-monitor.html로 즉시 이동 ✅
   (실시간 모니터링 화면)
```

## 🔍 개발자 도구로 확인하기

### localStorage 확인
```javascript
// Console에서 실행
console.log('classList:', JSON.parse(localStorage.getItem('classList')));
console.log('classDetails:', JSON.parse(localStorage.getItem('classDetails')));
```

### sessionStorage 확인
```javascript
// Console에서 실행
console.log('selectedClass:', JSON.parse(sessionStorage.getItem('selectedClass')));
console.log('selectedInfo:', JSON.parse(sessionStorage.getItem('selectedInfo')));
```

### 예상 결과
```javascript
// 학급 생성 후
classList: ["1-1"]

classDetails: {
  "1-1": {
    "textbook": "중학교 수학 1",
    "textbookCode": "middle1",
    "createdDate": "2024-12-29",
    "studentCount": 0,
    "sessionCount": 0,
    "avgScore": 0
  }
}

// 문제 출제 선택 후
selectedClass: {
  "classRoom": "1-1",
  "classText": "1학년 1반",
  "textbook": "middle1",
  "textbookText": "중학교 수학 1",
  "unitData": { "middle1": [...], "middle2": [...], ... },
  "chapterData": { "I. 자연수의 성질": [...], ... }
}

selectedInfo: {
  "classRoom": "1-1",
  "classText": "1학년 1반",
  "textbook": "middle1",
  "textbookText": "중학교 수학 1",
  "unit": "I. 자연수의 성질",
  "chapter": "1. 소인수분해",
  "difficulty": "medium",
  "unitData": {...},
  "chapterData": {...}
}
```

## ❓ 문제 발생 시 체크리스트

### 단원이 안 보이는 경우
1. Console에서 확인:
   ```javascript
   const sc = JSON.parse(sessionStorage.getItem('selectedClass'));
   console.log('unitData:', sc.unitData);
   console.log('textbook:', sc.textbook);
   console.log('units:', sc.unitData[sc.textbook]);
   ```
2. unitData가 비어있으면 → 학급 생성 다시 시도
3. textbook 값이 없으면 → localStorage.clear() 후 재시작

### 차시가 안 보이는 경우
1. Console에서 확인:
   ```javascript
   const sc = JSON.parse(sessionStorage.getItem('selectedClass'));
   console.log('chapterData:', sc.chapterData);
   console.log('선택한 단원:', 'I. 자연수의 성질');
   console.log('차시:', sc.chapterData['I. 자연수의 성질']);
   ```
2. chapterData가 비어있으면 → 학급 생성 다시 시도

### 버튼이 활성화되지 않는 경우
1. 단원, 차시, 난이도 모두 선택했는지 확인
2. Console에서 확인:
   ```javascript
   console.log('unit:', document.getElementById('unit').value);
   console.log('chapter:', document.getElementById('chapter').value);
   console.log('difficulty:', document.getElementById('difficulty').value);
   ```

## 🎯 최종 확인 사항

✅ 학급 생성 → 문제 출제 → 학생 초대 → 전체 플로우 완료
✅ 단원 선택 시 해당 교과서의 단원만 표시
✅ 차시 선택 시 해당 단원의 차시만 표시
✅ 난이도 선택 시 버튼 활성화
✅ 모든 데이터가 sessionStorage에 정확히 저장

---

**모든 단계가 정상적으로 작동하면 성공입니다! 🎉**
