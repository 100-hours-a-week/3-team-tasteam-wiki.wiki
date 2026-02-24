```
// migration-load-test.js
// 마이그레이션 중 부하 테스트: 검색 70% + 리뷰 작성 30%
// 사용법: k6 run migration-load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Counter } from 'k6/metrics';

// ============================================================
// 설정 — 실행 전 반드시 수정할 것
// ============================================================
const BASE_URL = 'https://staging.tasteam.kr';
// const ACCESS_TOKEN = '__CHANGE_ME__'; // 만료 안 된 토큰으로 교체
const ACCESS_TOKEN = 'eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIzNTIiLCJyb2xlIjoiVVNFUiIsInR5cGUiOiJhY2Nlc3MiLCJpYXQiOjE3NzEwNTcyMTYsImV4cCI6MTc3MTIzNzIxNn0.Y8-WOi6H-NqYrHPwES4DRPUIpqmNGPestWomi5_45Ac'; // 만료 안 된 토큰으로 교체

// 리뷰 작성에 사용할 값들 (Step 0-5에서 생성한 테스트 데이터 기준)
const RESTAURANT_IDS = [900001];         // 테스트용 음식점 ID
const GROUP_ID = 900001;                 // 테스트용 그룹 ID
const SUBGROUP_ID = null;               // subgroup 없음
const KEYWORD_IDS = [7110];                  // 키워드 없이 작성

// ============================================================
// 부하 시나리오
// ============================================================
export const options = {
  stages: [
    { duration: '30s', target: 30 },   // 워밍업: 30초 동안 10 VU까지
    { duration: '2m',  target: 100 },   // 본 부하: 5분 동안 30 VU 유지
    { duration: '30s', target: 0 },    // 쿨다운: 30초 동안 0으로
  ],
  thresholds: {
    'http_req_duration': ['p(95)<5000'], // 95% 요청이 5초 이내
  },
  gracefulStop: '5s',
};

// 커스텀 카운터 — 검색/리뷰 각각 몇 건 보냈는지 추적
const searchCount = new Counter('search_requests');
const reviewCount = new Counter('review_requests');

// 리뷰 순번 카운터 — VU 간 공유되는 원자적 카운터
// k6는 VU 간 공유 변수를 직접 지원하지 않으므로, 테스트 시작 시각 + VU별 카운터로 고유 식별
const TEST_START_TIME = Date.now();

// ============================================================
// 헬퍼
// ============================================================
const headers = {
  'Authorization': `Bearer ${ACCESS_TOKEN}`,
};

const jsonHeaders = {
  'Authorization': `Bearer ${ACCESS_TOKEN}`,
  'Content-Type': 'application/json',
};

function randomItem(arr) {
  return arr[Math.floor(Math.random() * arr.length)];
}

// ============================================================
// 검색 요청 (70%)
// ============================================================
function doSearch() {
  const keywords = ['카', '치킨', '파스타', '김치', '라멘', '초밥', '피자', '국밥', '떡볶이', '삼겹살'];
  const keyword = randomItem(keywords);

  const res = http.post(
    `${BASE_URL}/api/v1/search`,
    `keyword=${encodeURIComponent(keyword)}&size=20`,
    {
      headers: Object.assign({}, headers, { 'Content-Type': 'application/x-www-form-urlencoded' }),
      timeout: '60s',
    }
  );

  check(res, {
    '[검색] status 200': (r) => r.status === 200,
  });

  searchCount.add(1);
}

// ============================================================
// 리뷰 작성 (30%)
// — content에 VU번호_iteration번호_타임스탬프를 넣어서 고유 식별 가능하게 함
// — 마이그레이션 후 이 리뷰들이 RDS에도 존재하는지 검증 용도
// ============================================================
// VU별 리뷰 카운터
let vuReviewSeq = 0;

function doReviewWrite() {
  const restaurantId = randomItem(RESTAURANT_IDS);
  vuReviewSeq++;
  const tag = `migration-test-${TEST_START_TIME}-vu${__VU}-${vuReviewSeq}`;

  const body = JSON.stringify({
    groupId: GROUP_ID,
    subgroupId: SUBGROUP_ID,
    content: tag,
    isRecommended: true,
    keywordIds: KEYWORD_IDS,
    imageIds: [],
  });

  const res = http.post(
    `${BASE_URL}/api/v1/restaurants/${restaurantId}/reviews`,
    body,
    {
      headers: jsonHeaders,
      timeout: '60s',
    }
  );

  check(res, {
    '[리뷰] status 2xx': (r) => r.status >= 200 && r.status < 300,
  });

  reviewCount.add(1);
}

// ============================================================
// 메인 — 70% 검색, 30% 리뷰
// ============================================================
export default function () {
  const roll = Math.random();

  if (roll < 0.7) {
    doSearch();
  } else {
    doReviewWrite();
  }

  // 요청 간 0.5~1.5초 랜덤 대기 (실제 유저 패턴 모사)
  sleep(0.5 + Math.random());
}

```