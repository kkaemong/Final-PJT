
# 🥗 SSAIET

### 점심 선택 기반 개인 맞춤 저녁 추천 & 식단 관리 서비스

> 점심 한 끼 선택으로 오늘 하루의 식단 균형을 완성하다

---

## 👥 팀원 소개 및 역할

### 👑 팀장 | 황가연

**역할**

- GPT API 연동 및 프롬프트 설계
- 점심(Meal) · 저녁(Dinner) 도메인 FE · BE 구현
- PyTorch 기반 딥러닝 회귀 모델 개발
  - 체중 변화 예측
  - Rule-based → ML 전환 구조 설계

---

### 👤 팀원 | 진준영

**역할**

- Kakao Map API 연동 (주변 식당 탐색)
- Account / Community / Calendar 도메인 FE · BE 구현
- 인증, 게시글, 식단 기록 전체 사용자 흐름 설계 및 구현
- JWT 인증 · 권한 구조 설계

---

## 1. 프로젝트 개요

- **프로젝트명**: SSAIET
- **프로젝트 기간**: 2025.12.01 ~ 2025.12.26
- **서비스 성격**: 개인 맞춤 식단 관리 / 헬스케어 서비스
- **핵심 키워드**
  - 점심 선택 기반 추천
  - JWT 인증 & 권한 설계
  - 서버 중심 설계
  - 확장 가능한 데이터 구조

---

## 2. 기획 의도

- 회사 점심은 선택지가 명확하지만 저녁은 항상 고민
- 단순 메뉴 추천이 아닌**“오늘 내가 먹은 점심 + 내 몸 상태 + 목표”**를 반영한 추천 필요
- 선택 데이터를 축적해 **개인화와 확장**이 가능한 구조를 목표로 설계

---

## 3. 프로젝트 소개

- 멀티캠퍼스(20층) 식단 API 연동
- 사용자가 점심 메뉴를 선택하면:
  - 섭취한 영양 성분 분석
  - 남은 권장 칼로리·단백질 계산
  - AI 기반 맞춤 저녁 식단 추천
- 모든 기록은 DB에 저장되어:
  - 월간 캘린더
  - 일일 영양 상세
  - 목표 체중 진척도 및 30일 후 예측 제공

---

## 4. 활용 방안

- 직장인 식단 관리 서비스
- 사내 복지 플랫폼 연계
- 헬스케어 / 다이어트 서비스 확장
- 운동 기록, 웨어러블 데이터 연동 가능

---

## 5. 주요 기능

### 🍱 점심 식단 제공

- 멀티캠퍼스 식단 API 호출
- 메뉴 사진, 영양 정보, P-Score 제공
- 카드 UI 기반 직관적 선택

### 🍽 점심 선택 → 저녁 추천

- 점심 영양 기반 잔여 영양 계산
- 목표에 맞는 저녁 메뉴 자동 추천
- 추천 이유 및 예상 영양 제공

### 📊 식단 기록 & 통계

- 점심·저녁 식단 DB 저장
- 월간 캘린더 조회
- 일일 상세 영양 정보 제공

### 🎯 목표 관리 & 예측

- 목표 체중 대비 진척도 시각화
- 30일 후 체중 변화 예측
- Cold Start 대응 Rule-based 모델 적용

### 🗺 주변 식당 탐색

- Kakao Map API 연동
- 현재 위치 기준 주변 식당 조회
- 건강 태그 기반 식당 탐색

### 💬 커뮤니티

- 식당 추천 / 변화 후기 / Q&A / 자유 게시판
- 좋아요·댓글 기능
- SPA 환경에서도 안정적인 단건 조회 구조

---

## 6. 기술 스택

### Backend

- Python
- Django
- Django REST Framework
- JWT (SimpleJWT)
- SQLite (개발 단계)

### Frontend

- Vue.js
- Pinia
- SPA 구조

### AI / Data

- GPT 기반 저녁 추천
- PyTorch 기반 회귀 모델
- 영양 공식 기반 합성 데이터
- Rule-based → 실데이터 전환 구조

---

## 7. 기능 화면

### 🔐 로그인 / 회원가입

| 로그인                  | 회원가입                  |
| ----------------------- | ------------------------- |
| ![login](./pic/login.PNG) | ![signup](./pic/signup.PNG) |

---

### 🏠 메인 페이지 (점심 메뉴)

| 메인                   | 점심 상세              |
| ---------------------- | ---------------------- |
| ![main1](./pic/main.PNG) | ![main2](./pic/meal.PNG) |

---

### 🍽 저녁 추천

| 추천 결과                  |
| -------------------------- |
| ![dinner1](./pic/dinner.PNG) |

---

### 📅 캘린더 & 기록

| 캘린더                          | 캘린더 상세                     |
| ------------------------------- | ------------------------------- |
| ![calendar1](./pic/calendar2.PNG) | ![calendar2](./pic/calendar1.PNG) |

---

### 🗺 주변 식당

| 지도 보기                  |
| -------------------------- |
| ![map1](./pic/nearstore.PNG) |

---

### ⚖ 체중 예측

| 진척도                     |
| -------------------------- |
| ![weight1](./pic/weight.PNG) |

---

### 💬 커뮤니티

| 게시글 목록                      |
| -------------------------------- |
| ![community1](./pic/community.PNG) |

---

## 8. 문제 해결 사례

### 1️⃣ JWT 인증 파이프라인 흐름 제어 및 권한 우회(IDOR) 차단

**문제**
- 사용자가 회원가입을 마친 직후 필수 신체 스펙(키, 몸무게)을 입력하는 온보딩 단계로 진입해야 했으나, 비정상적 라우팅 혹은 직접 URL 접근 시 토큰만 발급받은 채 메인 화면으로 진입할 수 있는 인증 흐름 제어 오류 발생.
- API 통신 시 Request Body의 `user_id` 파라미터 값만 변조하여 전송하면, 타인의 신체 스펙이나 게시글/댓글을 마음대로 삭제·수정할 수 있는 IDOR(Insecure Direct Object Reference) 수평/수직 권한 상승 취약점 노출.

**해결**
- **클라이언트 단 (Vue)**: Pinia 전용 Auth 스토어와 Vue-Router의 Navigation Guard를 긴밀하게 통합. '신체 스펙 미입력(프로필 미완성)'으로 식별된 토큰 소유 유저가 다른 탭으로의 탐색을 감지하면, 즉각적으로 `/onboarding` 라우트로 강제 강제 리다이렉트 처리하는 엄격한 온보딩 워크플로우 통제 확보.
- **서버 단 (Django DRF)**: 클라이언트 측에서 제공하는 바디 파라미터(`user_id`) 데이터를 신뢰 데이터로 취급하지 않도록 수정. DRF의 `IsAuthenticated` 퍼미션을 전면 적용하고, SimpleJWT가 해독 및 보증한 `request.user` 인스턴스를 무결한 진실의 원천으로 고정. 데이터 수정 및 삭제 시 해당 인스턴스의 ID와 레코드의 소유자(Owner) ID를 교차 대조하는 권한 체크 시큐어 코딩 전면 도입.

```python
# accounts/views.py
@api_view(['PUT'])
@permission_classes([IsAuthenticated])
def update_body_info(request):
    # JWT 복호화로 무결성이 신뢰되는 request.user만 사용하여 IDOR 방지
    user = request.user
    user.height = request.data.get('height')
    user.weight = request.data.get('weight')
    user.save()
    return Response({"message": "신체 정보가 안전하게 업데이트되었습니다."})
```

---

### 2️⃣ 다형성(Polymorphic) 관계의 Writable Nested Serializer 오버라이딩

**문제**
- 커뮤니티 도메인에서 게시글 작성 시 카테고리(식당추천, 변화후기, Q&A)에 따라 상세 JSON 구조가 중첩되어(Nested) 인입되는 1:1 관계의 다형성 데이터 구조 차용.
- 하지만 Django DRF의 기본 `ModelSerializer`는 다형성 자식 객체를 역직렬화하여 저장할 수 없기 때문에, 중첩 데이터 인입 시 `TypeError: Direct assignment to the reverse side of a related set is prohibited.` 예외가 터지며 트랜잭션이 중단되는 데이터 아키텍처 제약 문제에 직면.

**해결**
- `CommunityPostSerializer` 내부의 `create()` 및 `update()` 라이프사이클 메서드를 커스텀 오버라이딩하여 복합 구조 생성 로직을 수동으로 통합.
- 데이터 적재 전 `validated_data.pop()` 메서드를 호출하여 중첩 형태의 하위 데이터인 `restaurant_info`, `review_info` 딕셔너리를 선제적으로 안전하게 추출하여 메모리 상에 보존.
- 순수 게시글 정보로 정제된 `validated_data`만을 바탕으로 부모 엔티티(`CommunityPost`)를 우선 데이터베이스 상에 적재. 부모 레코드의 성공적 락 및 커밋 상태를 확보한 뒤, 카테고리 분기문을 가동하여 부모 ID가 맵핑된 연쇄 자식 엔티티 테이블에 데이터를 나누어 인서트하는 다형성 캡슐화 파이프라인 구현.

```python
# community/serializers.py
class CommunityPostSerializer(serializers.ModelSerializer):
    # ... 중첩 Serializer 설정 완료 ...

    def create(self, validated_data):
        # ❌ TypeError 방지를 위해 중첩된 하위 상세 데이터들을 먼저 pop 처리
        restaurant_data = validated_data.pop('restaurant_info', None)
        review_data = validated_data.pop('review_info', None)
        
        # ✅ 부모 엔티티(CommunityPost) 먼저 세이브
        post = CommunityPost.objects.create(**validated_data)
        
        # ✅ 카테고리 분기에 맞추어 하위 자식 테이블에 연동 레코드 적재
        if post.category == 'RESTAURANT' and restaurant_data:
            RestaurantRecommendation.objects.create(post=post, **restaurant_data)
        elif post.category == 'REVIEW' and review_data:
            ChangeReview.objects.create(post=post, **review_data)
            
        return post
```

---

### 3️⃣ SPA 환경의 카카오맵 비동기 렌더링 동기화 및 메모리 누수 방어

**문제**
- 단일 페이지 애플리케이션(SPA) 특유의 화면 마운트 생명주기와 비동기 네트워크 동작의 간극으로 인해, 외부 카카오 지도 SDK 스크립트가 브라우저에 완전 히 다운로드되기 전 Vue 컴포넌트 마운트(`onMounted`) 훅이 트리거되어 `kakao is not defined` 등의 비동기 동기화 꼬임(Race Condition) 런타임 예러가 무작위로 빈발.
- 지도의 음식점 카테고리 필터링이나 사용자의 키워드 검색 갱신이 누적됨에 따라, 메모리에서 해제되어야 할 기존 마커(Marker) 객체들이 DOM 및 VRAM(그래픽 버퍼)에서 회수되지 못하고 가비지 형태로 고착되어 페이지 랙과 탭 전체의 느린 응답 성능을 유발하는 메모리 누수(Memory Leak) 유발.

**해결**
- **동적 비동기 렌더링 스크립팅**: `index.html` 전역에서 스크립트를 정적으로 다운로드받지 않고, 지도 기능을 요청하는 카카오맵 전용 컴포넌트 마운트 생명주기로 SDK 바인딩 시점을 완전히 격리. 쿼리 스트링에 `autoload=false`를 주입하고, 동적으로 스크립트 요소를 생성 및 헤드부에 부착. 로드 상태가 무결히 완료되었음을 보증하는 `script.onload` 콜백 스케줄 내에 `window.kakao.maps.load()`를 바인딩하여 타이밍 레이스 컨디션을 완벽 차단.
- **Garbage Collection 수동 강제**: 새로운 지도 렌더링 요건이 도래할 때마다 마커 메모리를 정화하는 `clearMarkers()` 전처리 함수를 구현. 전용 내부 markers 배열을 루프 돌며 `setMap(null)` 메서드를 강제로 적용하여 이전 뷰포트에 종속된 카카오 마커 리소스를 브라우저 가비지 컬렉터(GC)에 적극 반환 처리하여 메모리 안정성 확보.

```javascript
// KakaoMap.vue
// ❌ 마커 리렌더링 시 기존 GPU 버퍼 비우기 (Garbage Collection 강제)
const clearMarkers = () => {
  markers.forEach(m => m.setMap(null));
  markers = [];
};

// ✅ Vue 라이프사이클 마운트 훅에서 비동기 SDK 스크립트 완벽 동기화
onMounted(() => {
  const script = document.createElement("script");
  script.src = `https://dapi.kakao.com/v2/maps/sdk.js?appkey=${APP_KEY}&autoload=false&libraries=services`;
  
  script.onload = () => {
    // 브라우저에 SDK 완벽 주입을 보장한 뒤 맵 생성 트리거
    window.kakao.maps.load(() => {
      map = new kakao.maps.Map(document.getElementById("map"), {
        center: new kakao.maps.LatLng(CAMPUS.lat, CAMPUS.lng),
        level: 3
      });
      ps = new kakao.maps.services.Places(map);
      filterByCategory("FD6"); # 초기 리스트 렌더링
    });
  };
  document.head.appendChild(script);
});
```

---

## 9. 성과

- JWT 인증 + 권한 검증 설계 경험
- DB 제약 조건을 활용한 정책 보장
- 서버 중심 SPA 설계
- AI 연동 및 에러 디버깅 경험
- 확장 가능한 추천 구조 설계

---

## 10. 느낀 점

- 인증은 로그인 문제가 아니라 권한 설계 문제
- 상태는 캐시, 진실의 원천은 서버
- 비즈니스 룰은 코드보다 DB가 강하다
- 작은 설계 차이가 개인화 품질을 결정한다

---

## 🚀 향후 확장

- 아침·저녁 자동 추천
- 개인별 식단 패턴 학습
- 운동 기록 연계
- 알레르기 자동 필터링 고도화

