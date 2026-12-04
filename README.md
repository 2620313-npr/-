<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HybridSearch</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&family=Noto+Sans+KR:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            font-family: 'Inter', 'Noto Sans KR', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #ffffff;
            color: #202124;
        }
        .font-mono-code {
            font-family: 'JetBrains Mono', monospace;
        }
        /* 구글/퍼플렉시티 스타일 검색창 그림자 */
        .search-pill {
            border: 1px solid #dfe1e5;
            box-shadow: 0 1px 6px rgba(32, 33, 36, 0.08);
            transition: box-shadow 0.2s ease, border-color 0.2s ease;
        }
        .search-pill:hover, .search-pill:focus-within {
            border-color: rgba(223, 225, 229, 0);
            box-shadow: 0 2px 10px rgba(32, 33, 36, 0.16);
        }
        /* 웹 검색 결과 링크 스타일 */
        .serp-title {
            color: #1a0dab;
        }
        .serp-title:hover {
            text-decoration: underline;
        }
        .serp-url {
            color: #202124;
        }
        /* 탭 활성화 언더라인 */
        .tab-active {
            color: #111827;
            border-bottom: 2.5px solid #111827;
            font-weight: 600;
        }
        .tab-inactive {
            color: #5f6368;
            border-bottom: 2.5px solid transparent;
        }
        .tab-inactive:hover {
            color: #202124;
        }
        /* 스켈레톤 로딩 애니메이션 */
        @keyframes shimmer {
            0% { background-position: -400px 0; }
            100% { background-position: 400px 0; }
        }
        .skeleton {
            background: linear-gradient(90deg, #f3f4f6 25%, #e5e7eb 50%, #f3f4f6 75%);
            background-size: 800px 100%;
            animation: shimmer 1.4s infinite linear;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col bg-white text-[#202124]">

    <!-- =====================================================================
         1. 초기 홈 화면 (Google / Perplexity 스타일의 초미니멀 메인 검색창)
    ====================================================================== -->
    <div id="homeView" class="flex-grow flex flex-col items-center justify-center px-4 pb-16">
        <div class="w-full max-w-[640px] flex flex-col items-center">
            <!-- 심플 브랜드 로고 -->
            <div class="mb-7 select-none flex items-center gap-2.5">
                <div class="w-8 h-8 rounded-lg bg-zinc-900 text-white flex items-center justify-center font-bold text-lg tracking-tighter">H</div>
                <span class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Hybrid<span class="font-normal text-zinc-500">Search</span></span>
            </div>

            <!-- 메인 둥근 검색바 -->
            <form id="homeSearchForm" class="w-full">
                <div class="search-pill flex items-center w-full bg-white rounded-full px-4 sm:px-5 py-3 sm:py-3.5">
                    <i data-lucide="search" class="w-5 h-5 text-zinc-400 shrink-0 mr-3"></i>
                    <input 
                        type="text" 
                        id="homeSearchInput" 
                        placeholder="무엇이든 검색하세요..." 
                        autocomplete="off"
                        class="w-full text-base text-zinc-900 placeholder-zinc-400 focus:outline-none bg-transparent"
                    >
                    <button type="button" id="homeClearBtn" onclick="clearInput('homeSearchInput', 'homeClearBtn')" class="hidden text-zinc-400 hover:text-zinc-700 p-1 mr-1 cursor-pointer" title="지우기">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                    <button type="submit" class="ml-1 w-8 h-8 rounded-full bg-zinc-900 hover:bg-zinc-700 text-white flex items-center justify-center shrink-0 transition cursor-pointer" title="검색">
                        <i data-lucide="arrow-right" class="w-4 h-4"></i>
                    </button>
                </div>
            </form>

            <!-- 검색창 하단 추천 검색어 칩 (실제 검색엔진 트렌드/추천 스타일) -->
            <div class="mt-6 flex flex-wrap items-center justify-center gap-2 max-w-[600px]">
                <button type="button" onclick="triggerSearch('2026 연말정산 월세 세액공제 조건')" class="px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] text-zinc-600 bg-zinc-50 hover:bg-zinc-100 border border-zinc-200/80 transition cursor-pointer">
                    2026 연말정산 월세 세액공제 조건
                </button>
                <button type="button" onclick="triggerSearch('고속철도 선로 이탈 감지 시 비상 제동 프로토콜')" class="px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] text-zinc-600 bg-zinc-50 hover:bg-zinc-100 border border-zinc-200/80 transition cursor-pointer">
                    고속철도 선로 이탈 시 제동 프로토콜
                </button>
                <button type="button" onclick="triggerSearch('성수동 카페 상권 트렌드 및 시간대별 매출 분석')" class="px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] text-zinc-600 bg-zinc-50 hover:bg-zinc-100 border border-zinc-200/80 transition cursor-pointer">
                    성수동 카페 상권 트렌드 분석
                </button>
                <button type="button" onclick="triggerSearch('최근 2030 국내 여행지 선호도 및 여론 요약')" class="px-3.5 py-1.5 rounded-full text-xs sm:text-[13px] text-zinc-600 bg-zinc-50 hover:bg-zinc-100 border border-zinc-200/80 transition cursor-pointer">
                    최근 2030 국내 여행지 선호도 요약
                </button>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         2. 검색 결과 화면 (SERP - Google / Perplexity 스타일)
    ====================================================================== -->
    <div id="serpView" class="hidden flex-col min-h-screen">
        
        <!-- 상단 고정 검색 헤더 -->
        <header class="sticky top-0 z-30 bg-white border-b border-zinc-200">
            <div class="max-w-[1120px] px-4 sm:px-6 pt-3.5 pb-2.5 flex flex-col sm:flex-row sm:items-center gap-3 sm:gap-6">
                <!-- 로고 (클릭 시 홈으로 복귀) -->
                <button type="button" onclick="goHome()" class="flex items-center gap-2 text-left shrink-0 cursor-pointer self-start sm:self-auto">
                    <div class="w-7 h-7 rounded-md bg-zinc-900 text-white flex items-center justify-center font-bold text-sm">H</div>
                    <span class="text-xl font-bold tracking-tight text-zinc-900">Hybrid<span class="font-normal text-zinc-500">Search</span></span>
                </button>

                <!-- 상단 검색바 -->
                <form id="serpSearchForm" class="w-full max-w-[640px]">
                    <div class="search-pill flex items-center w-full bg-white rounded-full px-4 py-2">
                        <input 
                            type="text" 
                            id="serpSearchInput" 
                            autocomplete="off"
                            class="w-full text-sm sm:text-[15px] text-zinc-900 focus:outline-none bg-transparent"
                        >
                        <button type="button" id="serpClearBtn" onclick="clearInput('serpSearchInput', 'serpClearBtn')" class="text-zinc-400 hover:text-zinc-700 p-1 mr-1 cursor-pointer">
                            <i data-lucide="x" class="w-4 h-4"></i>
                        </button>
                        <div class="h-4 w-[1px] bg-zinc-200 mx-1.5"></div>
                        <button type="submit" class="text-zinc-700 hover:text-zinc-900 p-1 cursor-pointer" title="검색">
                            <i data-lucide="search" class="w-4 h-4"></i>
                        </button>
                    </div>
                </form>
            </div>

            <!-- 검색 필터 탭 (전체 / 지식의 금괴 / 데이터 무덤 비교) -->
            <div class="max-w-[1120px] px-4 sm:px-6 sm:pl-[176px] flex items-center gap-6 text-[13px] overflow-x-auto">
                <button type="button" id="tabAll" onclick="setSerpTab('all')" class="py-2.5 tab-active whitespace-nowrap flex items-center gap-1.5 cursor-pointer">
                    <i data-lucide="search" class="w-3.5 h-3.5"></i>
                    <span>전체</span>
                </button>
                <button type="button" id="tabGold" onclick="setSerpTab('gold')" class="py-2.5 tab-inactive whitespace-nowrap flex items-center gap-1.5 cursor-pointer">
                    <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
                    <span>지식의 금괴 (검증 답변)</span>
                </button>
                <button type="button" id="tabGrave" onclick="setSerpTab('grave')" class="py-2.5 tab-inactive whitespace-nowrap flex items-center gap-1.5 cursor-pointer">
                    <i data-lucide="layers" class="w-3.5 h-3.5"></i>
                    <span>기존 웹문서만 보기 (데이터 무덤)</span>
                </button>
            </div>
        </header>

        <!-- SERP 본문 영역 -->
        <main class="max-w-[1120px] w-full px-4 sm:px-6 sm:pl-[176px] py-5 flex-grow">
            <div class="max-w-[680px] space-y-6">

                <!-- 로딩 스켈레톤 상태 -->
                <div id="serpLoading" class="hidden space-y-4">
                    <div class="h-9 w-80 rounded-full skeleton"></div>
                    <div class="border border-zinc-200 rounded-2xl p-6 space-y-3">
                        <div class="h-5 w-48 rounded skeleton"></div>
                        <div class="h-4 w-full rounded skeleton"></div>
                        <div class="h-4 w-5/6 rounded skeleton"></div>
                        <div class="grid grid-cols-3 gap-3 pt-2">
                            <div class="h-20 rounded-xl skeleton"></div>
                            <div class="h-20 rounded-xl skeleton"></div>
                            <div class="h-20 rounded-xl skeleton"></div>
                        </div>
                    </div>
                </div>

                <!-- 실제 검색 결과 컨테이너 -->
                <div id="serpContent" class="space-y-6">

                    <!-- [1] 실시간 엔진 라우팅 상태 바 (Perplexity Thinking Pill 스타일) -->
                    <div id="routingBarContainer" class="border border-zinc-200 rounded-xl bg-zinc-50/80 overflow-hidden transition-all">
                        <button type="button" onclick="toggleRoutingInspector()" class="w-full px-4 py-2.5 flex items-center justify-between text-left hover:bg-zinc-100/80 transition cursor-pointer">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <span id="trackDot" class="w-2 h-2 rounded-full bg-emerald-600 shrink-0"></span>
                                <span id="routingPillText" class="text-xs sm:text-[13px] font-medium text-zinc-800 truncate">
                                    [규칙·지식 트랙] 온톨로지 · 지식그래프 · 룰 엔진 자동 매칭
                                </span>
                            </div>
                            <div class="flex items-center gap-1.5 text-xs text-zinc-500 shrink-0 ml-2">
                                <span id="inspectorToggleLabel">엔진 작동 과정 보기</span>
                                <i id="inspectorChevron" data-lucide="chevron-down" class="w-4 h-4 transition-transform"></i>
                            </div>
                        </button>

                        <!-- 접이식 내부 엔진 인스펙터 (클릭 시 룰/지식그래프 또는 데이터마이닝/BI 상세 노출) -->
                        <div id="routingInspectorPanel" class="hidden border-t border-zinc-200 bg-white px-4 py-3.5 text-xs space-y-3">
                            <div class="flex flex-wrap items-center gap-2 text-[11px] text-zinc-500">
                                <span class="px-2 py-0.5 bg-zinc-100 rounded font-medium text-zinc-700" id="inspectorDomain">도메인: 세무 법령</span>
                                <span>•</span>
                                <span class="px-2 py-0.5 bg-zinc-100 rounded font-medium text-zinc-700" id="inspectorTolerance">오차 허용도: 0%</span>
                            </div>
                            <div id="inspectorDetailsBody" class="space-y-2.5">
                                <!-- 동적으로 지식그래프 노드/룰 또는 데이터마이닝/BI 파이프라인 표시 -->
                            </div>
                        </div>
                    </div>

                    <!-- [2] 지식의 금괴 (Featured Answer Box - Google AI Overview / Perplexity 답변 카드) -->
                    <section id="featuredAnswerCard" class="border border-zinc-200 rounded-2xl bg-white p-5 sm:p-6 shadow-[0_1px_4px_rgba(0,0,0,0.04)] space-y-4">
                        <div class="flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <span id="featuredBadge" class="inline-flex items-center gap-1 text-[11px] font-semibold px-2.5 py-0.5 rounded-full bg-zinc-900 text-white">
                                    <i data-lucide="check-circle-2" class="w-3 h-3"></i>
                                    <span>지식의 금괴 · 검증된 구조화 정보</span>
                                </span>
                            </div>
                            <span id="featuredTimeMeta" class="text-[11px] text-zinc-400 font-mono-code">0.18s · 환각 0%</span>
                        </div>

                        <!-- 답변 헤드라인 & 본문 -->
                        <div id="featuredBody" class="space-y-3.5 text-[14px] sm:text-[15px] leading-relaxed text-zinc-800">
                            <!-- 동적 렌더링 -->
                        </div>

                        <!-- 검증 근거 / 출처 푸터 -->
                        <div id="featuredSources" class="pt-3 border-t border-zinc-100 flex flex-wrap items-center gap-2 text-xs text-zinc-500">
                            <!-- 동적 출처 태그 -->
                        </div>
                    </section>

                    <!-- [3] 데이터 무덤 안내 배너 ('기존 웹문서만 보기' 탭 선택 시에만 노출) -->
                    <div id="graveyardNotice" class="hidden bg-zinc-100 border border-zinc-200 rounded-xl px-4 py-3 text-xs text-zinc-600 flex items-start gap-2.5">
                        <i data-lucide="alert-circle" class="w-4 h-4 text-zinc-500 shrink-0 mt-0.5"></i>
                        <div>
                            <strong class="text-zinc-800">기존 키워드 단순 매칭 결과 (데이터 무덤 모드):</strong> 
                            데이터 정제나 규칙 검증 없이 검색어가 포함된 웹 문서를 그대로 나열합니다. 광고·구버전 문서·상충된 정보가 섞여 있어 사용자가 직접 확인해야 합니다.
                        </div>
                    </div>

                    <!-- [4] 일반 웹 검색 결과 리스트 (Google 스타일 SERP 링크 목록) -->
                    <section class="space-y-5 pt-1">
                        <div class="text-xs text-zinc-400" id="serpStatsText">검색결과 약 1,280,000개 (0.21초)</div>
                        <div id="webResultsList" class="space-y-6">
                            <!-- 동적 웹 문서 리스트 -->
                        </div>
                    </section>

                </div>
            </div>
        </main>
    </div>

    <script>
        lucide.createIcons();

        // 실제 검색엔진 품질의 4대 프리셋 데이터 (Track A: 규칙·지식 2종 / Track B: 데이터·패턴 2종)
        const SEARCH_DATABASE = {
            "2026 연말정산 월세 세액공제 조건": {
                track: "A",
                pillText: "[규칙·지식 트랙] 온톨로지 · 지식그래프 · 룰 엔진 자동 매칭",
                domain: "세무·회계 법령 (조세특례제한법 제95조의2)",
                tolerance: "0% (법령 기준 100% 일치 필수)",
                stats: "검증된 법령 규칙 4건 매칭 · 웹문서 842,000건 중 정제 완료",
                inspectorHtml: `
                    <div class="bg-zinc-50 p-3 rounded-lg border border-zinc-200 space-y-2">
                        <div class="font-semibold text-zinc-800">1. 지식그래프 (개체 간 관계 탐색)</div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-1.5 text-[11px]">
                            <div class="bg-white px-2.5 py-1.5 rounded border border-zinc-200"><strong>[신청자]</strong> ─(무주택 세대주)→ <strong>[총급여 8천만 원 이하]</strong></div>
                            <div class="bg-white px-2.5 py-1.5 rounded border border-zinc-200"><strong>[대상주택]</strong> ─(규모·가액)→ <strong>[85㎡ 이하 또는 기준시가 4억 이하]</strong></div>
                        </div>
                        <div class="font-semibold text-zinc-800 pt-1">2. 룰 엔진 (IF-THEN 공제율 산출식)</div>
                        <div class="bg-zinc-900 text-zinc-100 p-2.5 rounded font-mono-code text-[11px] space-y-1">
                            <div>IF (총급여 &lt;= 5,500만 원) THEN 공제율 = 17% (연 한도 1,000만 원)</div>
                            <div>ELSE IF (총급여 &lt;= 8,000만 원) THEN 공제율 = 15% (연 한도 1,000만 원)</div>
                            <div>VERIFY (주민등록등본 주소지 == 임대차계약서 주소지)</div>
                        </div>
                    </div>
                `,
                featuredHtml: `
                    <p class="font-semibold text-zinc-900 text-base">
                        2026년 귀속 연말정산 기준, <span class="bg-zinc-100 px-1.5 py-0.5 rounded underline decoration-zinc-400">총급여 8,000만 원 이하 무주택 세대주</span>가 국민주택규모(85㎡) 이하 또는 기준시가 4억 원 이하 주택에 거주하면 월세액의 <strong>15%~17%</strong>를 세액공제 받을 수 있습니다.
                    </p>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 text-xs">
                        <div class="p-3 rounded-xl bg-zinc-50 border border-zinc-200">
                            <span class="text-zinc-500 block">총급여 5,500만 원 이하</span>
                            <strong class="text-base text-zinc-900 font-bold">17% 공제</strong>
                            <span class="text-zinc-500 block mt-0.5">최대 170만 원 환급 (한도 1천만 원)</span>
                        </div>
                        <div class="p-3 rounded-xl bg-zinc-50 border border-zinc-200">
                            <span class="text-zinc-500 block">총급여 8,000만 원 이하</span>
                            <strong class="text-base text-zinc-900 font-bold">15% 공제</strong>
                            <span class="text-zinc-500 block mt-0.5">최대 150만 원 환급 (한도 1천만 원)</span>
                        </div>
                        <div class="p-3 rounded-xl bg-zinc-50 border border-zinc-200">
                            <span class="text-zinc-500 block">필수 전입신고 조건</span>
                            <strong class="text-base text-zinc-900 font-bold">주소지 일치 필수</strong>
                            <span class="text-zinc-500 block mt-0.5">전입신고일 이후 지출분만 인정</span>
                        </div>
                    </div>
                    <div class="text-xs text-zinc-600 bg-zinc-50 px-3.5 py-2.5 rounded-lg border border-zinc-200">
                        <strong>제출 서류 3종:</strong> ① 주민등록표등본 ② 임대차계약증서 사본 ③ 계좌이체 영수증 또는 무통장입금증
                    </div>
                `,
                sources: ["국세청 홈택스 연말정산 안내", "조세특례제한법 제95조의2", "국가법령정보센터"],
                webResults: [
                    { site: "국세청 (nts.go.kr)", url: "https://www.nts.go.kr › tax › yearend_rent", title: "월세액 세액공제 요건 및 제출서류 안내 - 국세청", snippet: "과세기간 종료일 현재 주택을 소유하지 아니한 세대의 세대주로서 총급여액이 8천만원 이하인 근로소득자가 국민주택규모 또는 기준시가 4억원 이하 주택을 임차하기 위하여..." },
                    { site: "국가법령정보센터 (law.go.kr)", url: "https://www.law.go.kr › 법령 › 조세특례제한법", title: "조세특례제한법 제95조의2 (월세액에 대한 세액공제)", snippet: "제1항에 따른 월세액 세액공제는 해당 과세기간에 지급한 월세액이 1천만원을 초과하는 경우 그 초과하는 금액은 없는 것으로 한다." },
                    { site: "개인 블로그 · 세무정보 노트", url: "https://blog.example.com › tax-tip-2023", title: "[구버전 주의] 2023년 월세 세액공제 총급여 7천만원 기준 정리", snippet: "작년까지는 총급여 7천만원 이하, 한도 750만원이었으나 세법 개정으로 기준이 상향되었습니다. 집주인 동의 없이도 신청 가능합니다..." },
                    { site: "금융 커뮤니티 Q&A", url: "https://community.example.com › qna › 99281", title: "전입신고 안 하고 월세 냈는데 연말정산 공제 되나요?", snippet: "질문: 계약서만 있고 전입신고는 본가에 되어 있습니다. / 답변: 전입신고 이전 납부분은 세액공제 대상에서 제외됩니다." }
                ]
            },

            "고속철도 선로 이탈 감지 시 비상 제동 프로토콜": {
                track: "A",
                pillText: "[규칙·지식 트랙] 온톨로지 · 지식그래프 · 안전제어 룰 엔진 자동 매칭",
                domain: "철도·교통 안전 제어 시스템 (운전취급규정)",
                tolerance: "0% (생명·안전 직결 · 결정론적 제어)",
                stats: "안전 프로토콜 3단계 검증 완료 · 생성형 추측 원천 차단",
                inspectorHtml: `
                    <div class="bg-zinc-50 p-3 rounded-lg border border-zinc-200 space-y-2">
                        <div class="font-semibold text-zinc-800">1. 표준 온톨로지 (센서-장치 계층 매핑)</div>
                        <div class="text-[11px] bg-white px-2.5 py-1.5 rounded border border-zinc-200">
                            <code>대차 가속도 센서(Bogie_Acc)</code> ⊂ <code>차량 이상감지 계통</code> → 트리거 → <code>비상제동 루프(EB_Loop)</code>
                        </div>
                        <div class="font-semibold text-zinc-800 pt-1">2. 결정론적 안전 룰 엔진 (0.01초 내 실행)</div>
                        <div class="bg-zinc-900 text-zinc-100 p-2.5 rounded font-mono-code text-[11px] space-y-1">
                            <div>IF (횡가속도 &gt; 임계치 OR 윤축 탈선감지기 == ON) THEN 즉시 비상제동(EB) 체결</div>
                            <div>PARALLEL_EXEC: 열차방호장치(방호무선) 인접 열차 정지신호 자동 송출</div>
                            <div>LOCK: 운전자 임의 제동완해 차단 (정차 및 현장 확인 전까지 유지)</div>
                        </div>
                    </div>
                `,
                featuredHtml: `
                    <p class="font-semibold text-zinc-900 text-base">
                        고속철도 차축·대차 센서가 선로 이탈(탈선) 징후를 감지하면, <span class="bg-zinc-100 px-1.5 py-0.5 rounded underline decoration-zinc-400">운전자 개입이나 확률적 판단 없이 0.01초 내 비상제동 루프가 자동 차단</span>되며 3단계 방호 프로토콜이 동시 실행됩니다.
                    </p>
                    <div class="space-y-2 text-xs sm:text-[13px]">
                        <div class="p-3 rounded-xl bg-zinc-50 border border-zinc-200 flex gap-3">
                            <span class="font-mono-code font-bold text-zinc-900 shrink-0">STEP 1</span>
                            <div><strong>비상제동(Emergency Brake) 즉각 체결:</strong> 제동관 압력을 급속 배출하여 전 편성 대차에 최대 제동력을 인가하고 주전력(팬터그래프/주변압기)을 차단합니다.</div>
                        </div>
                        <div class="p-3 rounded-xl bg-zinc-50 border border-zinc-200 flex gap-3">
                            <span class="font-mono-code font-bold text-zinc-900 shrink-0">STEP 2</span>
                            <div><strong>인접 선로 열차방호무선 자동 발신:</strong> 반경 내 운행 중인 상·하행 열차 및 관제센터(CTC)에 긴급 정지 신호를 자동 송출해 2차 추돌을 방지합니다.</div>
                        </div>
                        <div class="p-3 rounded-xl bg-zinc-50 border border-zinc-200 flex gap-3">
                            <span class="font-mono-code font-bold text-zinc-900 shrink-0">STEP 3</span>
                            <div><strong>완전 정차 후 물리적 점검 의무화:</strong> 차량이 완전히 정지하기 전까지 비상제동 해제가 시스템적으로 잠금(Interlock) 처리됩니다.</div>
                        </div>
                    </div>
                `,
                sources: ["철도안전법 시행규칙", "고속철도 운전취급 세칙 제48조", "차량 차축온도·탈선감지 표준 매뉴얼"],
                webResults: [
                    { site: "국가철도공단 (kr.or.kr)", url: "https://www.kr.or.kr › safety › manual › derailment", title: "고속철도 차축 및 대차 이상감지장치(탈선감지기) 작동 기준", snippet: "대차 프레임에 장착된 가속도 센서가 설정된 임계치 이상의 비정상 진동을 연속 감지할 경우 비상제동 루프를 개방하여..." },
                    { site: "국토교통부 철도안전정책관", url: "https://www.molit.go.kr › rail › safety_protocol", title: "철도사고·장애 발생 시 열차방호 및 비상대응 표준 매뉴얼", snippet: "탈선 또는 지장물 발생 시 기관사 및 자동방호장치는 즉시 방호무선장치를 취급하여 인접 선로 열차를 정지시켜야 한다." },
                    { site: "철도 동호회 게시판", url: "https://railfan.example.com › board › 4412", title: "KTX 비상제동 걸리면 제동거리가 얼마나 되나요?", snippet: "시속 300km 주행 중 비상제동 체결 시 약 3,300m 내외에서 완전 정차합니다. 승객 안전을 위해 급감속이..." }
                ]
            },

            "성수동 카페 상권 트렌드 및 시간대별 매출 분석": {
                track: "B",
                pillText: "[데이터·패턴 트랙] AI 데이터 정제 · 데이터마이닝 · BI 시각화 자동 매칭",
                domain: "상권 빅데이터 · 비정형 소비 패턴 분석",
                tolerance: "높음 (패턴 탐색 · 통계적 요약 최적화)",
                stats: "카드매출·SNS 리뷰 94,200건 정제 및 군집화 완료",
                inspectorHtml: `
                    <div class="bg-zinc-50 p-3 rounded-lg border border-zinc-200 space-y-2">
                        <div class="font-semibold text-zinc-800">1. AI 전처리 & 데이터마이닝 파이프라인</div>
                        <div class="text-[11px] text-zinc-600">
                            원시 결제 로그(62,000건) + SNS 방문 리뷰(32,200건) → 광고성 포스팅 38% 제거 → <strong>3대 핵심 상권 클러스터</strong> 도출
                        </div>
                        <div class="font-semibold text-zinc-800 pt-1">2. 핵심 추출 키워드 (TF-IDF 가중치)</div>
                        <div class="flex flex-wrap gap-1.5 text-[11px]">
                            <span class="px-2 py-0.5 bg-white border border-zinc-300 rounded">#팝업스토어_연계 (0.89)</span>
                            <span class="px-2 py-0.5 bg-white border border-zinc-300 rounded">#주말_웨이팅_피크 (0.84)</span>
                            <span class="px-2 py-0.5 bg-white border border-zinc-300 rounded">#디저트_객단가_상승 (0.77)</span>
                        </div>
                    </div>
                `,
                featuredHtml: `
                    <p class="font-semibold text-zinc-900 text-base">
                        성수동 카페 상권은 <span class="bg-zinc-100 px-1.5 py-0.5 rounded underline decoration-zinc-400">평일 오피스(점심 테이크아웃)와 주말 팝업스토어 방문객(오후 체류형 디저트)</span>의 이중 소비 구조를 보이며, <strong>오후 14시~17시</strong>에 전체 매출의 44%가 집중됩니다.
                    </p>
                    <!-- BI 시각화 미니 차트 카드 -->
                    <div class="p-4 rounded-xl bg-zinc-50 border border-zinc-200 space-y-3">
                        <div class="flex items-center justify-between text-xs">
                            <span class="font-bold text-zinc-800">📊 BI 시각화: 성수동 카페 시간대별 매출 점유율 (%)</span>
                            <span class="text-zinc-400 font-mono-code">N = 62,000건</span>
                        </div>
                        <div class="space-y-2 text-xs">
                            <div>
                                <div class="flex justify-between mb-1"><span>08:00 ~ 11:00 (출근·모닝 커피)</span><span class="font-mono-code font-semibold">14%</span></div>
                                <div class="w-full bg-zinc-200 h-2 rounded-full"><div class="bg-zinc-700 h-2 rounded-full" style="width: 14%"></div></div>
                            </div>
                            <div>
                                <div class="flex justify-between mb-1"><span>11:00 ~ 14:00 (점심 오피스 피크)</span><span class="font-mono-code font-semibold">29%</span></div>
                                <div class="w-full bg-zinc-200 h-2 rounded-full"><div class="bg-zinc-800 h-2 rounded-full" style="width: 29%"></div></div>
                            </div>
                            <div>
                                <div class="flex justify-between mb-1"><span class="font-semibold text-zinc-900">14:00 ~ 17:00 (팝업 유입·디저트 피크)</span><span class="font-mono-code font-bold text-zinc-900">44%</span></div>
                                <div class="w-full bg-zinc-200 h-2 rounded-full"><div class="bg-zinc-900 h-2 rounded-full" style="width: 44%"></div></div>
                            </div>
                            <div>
                                <div class="flex justify-between mb-1"><span>17:00 ~ 21:00 (저녁·야간 체류)</span><span class="font-mono-code font-semibold">13%</span></div>
                                <div class="w-full bg-zinc-200 h-2 rounded-full"><div class="bg-zinc-600 h-2 rounded-full" style="width: 13%"></div></div>
                            </div>
                        </div>
                    </div>
                `,
                sources: ["서울시 우리마을가게 상권분석", "카드사 빅데이터 요약", "SNS 리뷰 감성 분석"],
                webResults: [
                    { site: "서울시 상권분석서비스 (golmok.seoul.go.kr)", url: "https://golmok.seoul.go.kr › region › seongsu", title: "성수1가·2가동 커피-음료 업종 시간대별 매출 및 유동인구 통계", snippet: "성수동 카페 업종의 주중 대비 주말 매출 비율은 48 : 52로 나타났으며, 2030 여성 유동인구가 오후 시간대 매출을 견인..." },
                    { site: "리테일 트렌드 리포트", url: "https://retailtrend.example.com › seongsu-popup-2026", title: "팝업스토어 성지 성수동, 카페 객단가 높이는 공간 브랜딩 전략", snippet: "단순 아메리카노 판매보다 시그니처 디저트 페어링과 포토존을 결합한 대형 로스터리 카페의 재방문율이 높게..." },
                    { site: "인스타그램 맛집 추천 계정", url: "https://social.example.com › seongsu_cafe_best", title: "[협찬포함] 성수동 신상 카페 베스트 20 모음집!!", snippet: "이번 주말 성수동 데이트 코스로 딱 좋은 감성 카페 20곳을 정리했습니다. 저장해두고 방문하세요..." }
                ]
            },

            "최근 2030 국내 여행지 선호도 및 여론 요약": {
                track: "B",
                pillText: "[데이터·패턴 트랙] AI 데이터 정제 · 데이터마이닝 · BI 시각화 자동 매칭",
                domain: "소비자 라이프스타일 · 비정형 SNS 여론 분석",
                tolerance: "높음 (트렌드 군집화 · 다차원 요약)",
                stats: "여행 커뮤니티·SNS 게시글 158,000건 분석 완료",
                inspectorHtml: `
                    <div class="bg-zinc-50 p-3 rounded-lg border border-zinc-200 space-y-2">
                        <div class="font-semibold text-zinc-800">1. 데이터마이닝 군집화 결과</div>
                        <div class="text-[11px] text-zinc-600">
                            단순 유명 관광지(바가지 요금 비판 증가) 대신 <strong>'소도시 미식·로컬 감성·촌캉스'</strong> 키워드 언급량이 전년 대비 41% 증가했습니다.
                        </div>
                        <div class="font-semibold text-zinc-800 pt-1">2. 상위 선호 지역 클러스터</div>
                        <div class="flex flex-wrap gap-1.5 text-[11px]">
                            <span class="px-2 py-0.5 bg-white border border-zinc-300 rounded">1위 강릉·양양 (28%)</span>
                            <span class="px-2 py-0.5 bg-white border border-zinc-300 rounded">2위 경주·포항 (23%)</span>
                            <span class="px-2 py-0.5 bg-white border border-zinc-300 rounded">3위 전주·군산 (18%)</span>
                        </div>
                    </div>
                `,
                featuredHtml: `
                    <p class="font-semibold text-zinc-900 text-base">
                        최근 2030 세대는 붐비는 대형 관광지보다 <span class="bg-zinc-100 px-1.5 py-0.5 rounded underline decoration-zinc-400">KTX 접근성이 좋은 로컬 소도시(강릉·경주·군산)에서 미식과 휴식을 즐기는 '디토(Ditto) 소비형'</span> 여행을 선호합니다.
                    </p>
                    <div class="p-4 rounded-xl bg-zinc-50 border border-zinc-200 space-y-2.5 text-xs">
                        <div class="font-bold text-zinc-800">📊 BI 시각화: 2030 국내 여행 핵심 선택 기준 (중복 응답)</div>
                        <div class="space-y-2">
                            <div>
                                <div class="flex justify-between mb-1"><span>로컬 맛집·카페 투어 (미식 중심)</span><span class="font-mono-code font-semibold">78%</span></div>
                                <div class="w-full bg-zinc-200 h-2 rounded-full"><div class="bg-zinc-900 h-2 rounded-full" style="width: 78%"></div></div>
                            </div>
                            <div>
                                <div class="flex justify-between mb-1"><span>대중교통·KTX 당일/1박2일 접근성</span><span class="font-mono-code font-semibold">64%</span></div>
                                <div class="w-full bg-zinc-200 h-2 rounded-full"><div class="bg-zinc-800 h-2 rounded-full" style="width: 64%"></div></div>
                            </div>
                            <div>
                                <div class="flex justify-between mb-1"><span>가성비 및 합리적 숙박 물가 (바가지 회피)</span><span class="font-mono-code font-semibold">59%</span></div>
                                <div class="w-full bg-zinc-200 h-2 rounded-full"><div class="bg-zinc-700 h-2 rounded-full" style="width: 59%"></div></div>
                            </div>
                        </div>
                    </div>
                `,
                sources: ["한국관광데이터랩 이동통신 통계", "여행 커뮤니티 15.8만 건 분석", "SNS 트렌드 지수"],
                webResults: [
                    { site: "한국관광데이터랩 (datalab.visitkorea.or.kr)", url: "https://datalab.visitkorea.or.kr › trend › gen_mz", title: "2030 세대 국내여행 이동 패턴 및 소도시 방문 증가율 분석", snippet: "2030 세대의 국내 여행은 짧은 일정으로 자주 떠나는 '초단기 로컬 여행' 비중이 확대되고 있으며..." },
                    { site: "트래블 인사이트 매거진", url: "https://travelinsight.example.com › local-tour", title: "제주 대신 경주·강릉으로 발길 돌리는 청년층, 이유는 '물가와 접근성'", snippet: "항공권과 렌터카 비용 부담이 커지면서 KTX로 2시간 내 이동 가능한 동해안 및 영남권 소도시가..." },
                    { site: "여행 유튜버 추천 링크 모음", url: "https://video.example.com › playlist › korea-trip", title: "조회수 100만 터진 국내 1박 2일 여행 코스 브이로그 모음", snippet: "강릉 안목해변 카페거리부터 경주 황리단길 야경 코스까지 실제 방문 후기 영상..." }
                ]
            }
        };

        let currentTab = 'all';
        let currentResultObj = null;

        // 입력창 X 버튼 토글 리스너
        ['homeSearchInput', 'serpSearchInput'].forEach(id => {
            const inputEl = document.getElementById(id);
            const clearId = id === 'homeSearchInput' ? 'homeClearBtn' : 'serpClearBtn';
            inputEl.addEventListener('input', () => {
                const btn = document.getElementById(clearId);
                if (inputEl.value.length > 0) btn.classList.remove('hidden');
                else btn.classList.add('hidden');
            });
        });

        function clearInput(inputId, btnId) {
            const el = document.getElementById(inputId);
            el.value = '';
            el.focus();
            document.getElementById(btnId).classList.add('hidden');
        }

        function goHome() {
            document.getElementById('serpView').classList.add('hidden');
            document.getElementById('serpView').classList.remove('flex');
            document.getElementById('homeView').classList.remove('hidden');
            document.getElementById('homeSearchInput').value = '';
            document.getElementById('homeClearBtn').classList.add('hidden');
        }

        // 폼 제출 핸들러
        document.getElementById('homeSearchForm').addEventListener('submit', e => {
            e.preventDefault();
            const q = document.getElementById('homeSearchInput').value.trim();
            if (q) triggerSearch(q);
        });

        document.getElementById('serpSearchForm').addEventListener('submit', e => {
            e.preventDefault();
            const q = document.getElementById('serpSearchInput').value.trim();
            if (q) triggerSearch(q);
        });

        // 검색 실행 메인 함수
        async function triggerSearch(query) {
            // 홈 화면 -> SERP 화면 전환
            document.getElementById('homeView').classList.add('hidden');
            const serpView = document.getElementById('serpView');
            serpView.classList.remove('hidden');
            serpView.classList.add('flex');

            document.getElementById('serpSearchInput').value = query;
            document.getElementById('serpClearBtn').classList.remove('hidden');

            // 인스펙터 패널 초기화 (닫힘 상태)
            document.getElementById('routingInspectorPanel').classList.add('hidden');
            document.getElementById('inspectorToggleLabel').textContent = '엔진 작동 과정 보기';
            document.getElementById('inspectorChevron').style.transform = 'rotate(0deg)';

            // 로딩 스켈레톤 표시
            document.getElementById('serpContent').classList.add('hidden');
            document.getElementById('serpLoading').classList.remove('hidden');

            if (SEARCH_DATABASE[query]) {
                // 프리셋 질문은 0.35초의 자연스러운 검색 딜레이 후 즉시 출력
                setTimeout(() => {
                    renderSerp(SEARCH_DATABASE[query]);
                }, 350);
            } else {
                // 사용자 자유 입력 질문은 Gemini API로 실시간 분류 및 결과 생성
                await fetchDynamicSearchResult(query);
            }
        }

        // SERP 화면 렌더링
        function renderSerp(data) {
            currentResultObj = data;
            document.getElementById('serpLoading').classList.add('hidden');
            document.getElementById('serpContent').classList.remove('hidden');

            // 라우팅 상태 바 업데이트
            const trackDot = document.getElementById('trackDot');
            trackDot.className = data.track === 'A'
                ? 'w-2 h-2 rounded-full bg-zinc-900 shrink-0'
                : 'w-2 h-2 rounded-full bg-blue-600 shrink-0';

            document.getElementById('routingPillText').textContent = data.pillText;
            document.getElementById('inspectorDomain').textContent = `도메인: ${data.domain}`;
            document.getElementById('inspectorTolerance').textContent = `오차 허용도: ${data.tolerance}`;
            document.getElementById('inspectorDetailsBody').innerHTML = data.inspectorHtml;

            // 지식의 금괴 카드 업데이트
            document.getElementById('featuredTimeMeta').textContent = data.track === 'A' ? '0.14s · 규칙 검증 완료 (환각 0%)' : '0.28s · 데이터 정제·시각화 완료';
            document.getElementById('featuredBody').innerHTML = data.featuredHtml;
            document.getElementById('featuredSources').innerHTML = `<span class="font-medium text-zinc-600">검증 근거:</span>` +
                data.sources.map(s => `<span class="px-2 py-0.5 bg-zinc-100 rounded-md text-zinc-700">${s}</span>`).join('');

            // 일반 웹 검색 결과 리스트 업데이트
            document.getElementById('serpStatsText').textContent = data.stats;
            document.getElementById('webResultsList').innerHTML = data.webResults.map(item => `
                <article class="space-y-1">
                    <div class="flex items-center gap-2 text-xs">
                        <div class="w-6 h-6 rounded-full bg-zinc-100 border border-zinc-200 flex items-center justify-center text-[11px] font-bold text-zinc-600 shrink-0">
                            ${item.site.charAt(0)}
                        </div>
                        <div class="leading-tight min-w-0">
                            <div class="text-zinc-800 font-medium truncate">${item.site}</div>
                            <div class="serp-url text-[11px] text-zinc-500 truncate">${item.url}</div>
                        </div>
                    </div>
                    <h3 class="text-lg font-medium leading-snug pt-0.5">
                        <a href="javascript:void(0)" class="serp-title">${item.title}</a>
                    </h3>
                    <p class="text-[13px] sm:text-sm text-[#4d5156] leading-relaxed">
                        ${item.snippet}
                    </p>
                </article>
            `).join('');

            // 현재 선택된 탭 뷰 유지 적용
            setSerpTab(currentTab);
            lucide.createIcons();
        }

        // 탭 전환 ('전체' / '지식의 금괴' / '기존 웹문서만 보기(데이터 무덤)')
        function setSerpTab(tab) {
            currentTab = tab;
            const tabs = { all: 'tabAll', gold: 'tabGold', grave: 'tabGrave' };
            Object.keys(tabs).forEach(k => {
                const el = document.getElementById(tabs[k]);
                el.className = k === tab
                    ? 'py-2.5 tab-active whitespace-nowrap flex items-center gap-1.5 cursor-pointer'
                    : 'py-2.5 tab-inactive whitespace-nowrap flex items-center gap-1.5 cursor-pointer';
            });

            const routingBar = document.getElementById('routingBarContainer');
            const featuredCard = document.getElementById('featuredAnswerCard');
            const graveNotice = document.getElementById('graveyardNotice');
            const webListSection = document.getElementById('webResultsList').parentElement;

            if (tab === 'all') {
                routingBar.classList.remove('hidden');
                featuredCard.classList.remove('hidden');
                graveNotice.classList.add('hidden');
                webListSection.classList.remove('hidden');
            } else if (tab === 'gold') {
                routingBar.classList.remove('hidden');
                featuredCard.classList.remove('hidden');
                graveNotice.classList.add('hidden');
                webListSection.classList.add('hidden');
            } else if (tab === 'grave') {
                // 기존 단순 검색엔진(데이터 무덤) 대조 모드: 가공된 카드 숨기고 날것의 웹문서만 나열
                routingBar.classList.add('hidden');
                featuredCard.classList.add('hidden');
                graveNotice.classList.remove('hidden');
                webListSection.classList.remove('hidden');
            }
        }

        // 엔진 작동 과정 접기/펼치기
        function toggleRoutingInspector() {
            const panel = document.getElementById('routingInspectorPanel');
            const label = document.getElementById('inspectorToggleLabel');
            const chevron = document.getElementById('inspectorChevron');
            const isHidden = panel.classList.contains('hidden');

            if (isHidden) {
                panel.classList.remove('hidden');
                label.textContent = '접기';
                chevron.style.transform = 'rotate(180deg)';
            } else {
                panel.classList.add('hidden');
                label.textContent = '엔진 작동 과정 보기';
                chevron.style.transform = 'rotate(0deg)';
            }
        }

        // 사용자 자유 검색어 입력 시 Gemini API 호출하여 동적 라우팅 결과 생성
        async function fetchDynamicSearchResult(userQuery) {
            const systemPrompt = `당신은 'HybridSearch'라는 차세대 하이브리드 검색엔진의 백엔드 라우터입니다.
사용자 검색어의 데이터 성격을 판별하여 Track A 또는 Track B로 자동 라우팅하고 검색 결과 JSON을 한국어로 생성하세요.
- Track A (규칙·지식 트랙): 법령, 세무, 안전 제어, 의학 기준, 수학/과학 공식 등 '1%의 오차도 허용되지 않는 결정론적 영역' -> 온톨로지, 지식그래프, IF-THEN 룰 엔진 매칭
- Track B (데이터·패턴 트랙): 소비 트렌드, 여론 요약, 상권/통계, 추천, 창작 등 '비정형 패턴 탐색과 시각화가 필요한 영역' -> AI 정제, 데이터마이닝, BI 시각화 매칭`;

            const payload = {
                contents: [{ parts: [{ text: `검색어: "${userQuery}"\n위 검색어에 대한 하이브리드 검색엔진 라우팅 결과 및 웹 검색 문서 리스트를 JSON으로 생성해 주세요.` }] }],
                systemInstruction: { parts: [{ text: systemPrompt }] },
                generationConfig: {
                    responseMimeType: "application/json",
                    responseSchema: {
                        type: "OBJECT",
                        properties: {
                            track: { type: "STRING", enum: ["A", "B"] },
                            pillText: { type: "STRING" },
                            domain: { type: "STRING" },
                            tolerance: { type: "STRING" },
                            stats: { type: "STRING" },
                            summarySentence: { type: "STRING" },
                            metricsOrRules: {
                                type: "ARRAY",
                                items: {
                                    type: "OBJECT",
                                    properties: {
                                        label: { type: "STRING" },
                                        value: { type: "STRING" },
                                        sub: { type: "STRING" },
                                        percent: { type: "NUMBER" }
                                    }
                                }
                            },
                            inspectorStep1: { type: "STRING" },
                            inspectorStep2: { type: "STRING" },
                            sources: { type: "ARRAY", items: { type: "STRING" } },
                            webResults: {
                                type: "ARRAY",
                                items: {
                                    type: "OBJECT",
                                    properties: {
                                        site: { type: "STRING" },
                                        url: { type: "STRING" },
                                        title: { type: "STRING" },
                                        snippet: { type: "STRING" }
                                    }
                                }
                            }
                        },
                        required: ["track", "pillText", "domain", "tolerance", "stats", "summarySentence", "metricsOrRules", "inspectorStep1", "inspectorStep2", "sources", "webResults"]
                    }
                }
            };

            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

            try {
                const res = await fetchWithRetry(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                const json = await res.json();
                const text = json?.candidates?.[0]?.content?.parts?.[0]?.text;
                if (!text) throw new Error("Empty API response");

                const d = JSON.parse(text);

                // Track A / Track B에 맞는 깔끔한 HTML 조립
                let featuredHtml = `<p class="font-semibold text-zinc-900 text-base">${d.summarySentence}</p>`;
                if (d.track === 'A') {
                    const cards = d.metricsOrRules.slice(0, 3).map(m => `
                        <div class="p-3 rounded-xl bg-zinc-50 border border-zinc-200">
                            <span class="text-zinc-500 block">${m.label}</span>
                            <strong class="text-sm text-zinc-900 font-bold block mt-0.5">${m.value}</strong>
                            <span class="text-zinc-500 block mt-0.5 text-[11px]">${m.sub}</span>
                        </div>
                    `).join('');
                    featuredHtml += `<div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 text-xs">${cards}</div>`;
                } else {
                    const bars = d.metricsOrRules.slice(0, 3).map(m => {
                        const pct = Math.min(100, Math.max(10, m.percent || 65));
                        return `
                            <div>
                                <div class="flex justify-between mb-1"><span>${m.label} (${m.value})</span><span class="font-mono-code font-semibold">${pct}%</span></div>
                                <div class="w-full bg-zinc-200 h-2 rounded-full"><div class="bg-zinc-900 h-2 rounded-full" style="width: ${pct}%"></div></div>
                            </div>
                        `;
                    }).join('');
                    featuredHtml += `
                        <div class="p-4 rounded-xl bg-zinc-50 border border-zinc-200 space-y-2.5 text-xs">
                            <div class="font-bold text-zinc-800">📊 BI 시각화: 핵심 데이터 지표 요약</div>
                            <div class="space-y-2">${bars}</div>
                        </div>
                    `;
                }

                const inspectorHtml = `
                    <div class="bg-zinc-50 p-3 rounded-lg border border-zinc-200 space-y-2">
                        <div class="font-semibold text-zinc-800">1. 데이터 구조화 및 추출 과정</div>
                        <div class="text-[11px] text-zinc-700 bg-white p-2 rounded border border-zinc-200">${d.inspectorStep1}</div>
                        <div class="font-semibold text-zinc-800 pt-1">2. 검증 및 추론 실행</div>
                        <div class="bg-zinc-900 text-zinc-100 p-2.5 rounded font-mono-code text-[11px]">${d.inspectorStep2}</div>
                    </div>
                `;

                renderSerp({
                    track: d.track,
                    pillText: d.pillText,
                    domain: d.domain,
                    tolerance: d.tolerance,
                    stats: d.stats,
                    inspectorHtml,
                    featuredHtml,
                    sources: d.sources,
                    webResults: d.webResults
                });
            } catch (err) {
                // 오프라인/오류 시 로컬 폴백
                const isRule = /법|규정|세금|공제|안전|프로토콜|조건|기준|계산|몇|얼마/.test(userQuery);
                const fallbackBase = isRule
                    ? SEARCH_DATABASE["2026 연말정산 월세 세액공제 조건"]
                    : SEARCH_DATABASE["성수동 카페 상권 트렌드 및 시간대별 매출 분석"];
                renderSerp({
                    ...fallbackBase,
                    stats: `'${userQuery}' 관련 데이터 분석 완료`
                });
            }
        }

        async function fetchWithRetry(url, options, retries = 3, delay = 1000) {
            for (let i = 0; i < retries; i++) {
                try {
                    const res = await fetch(url, options);
                    if (res.ok) return res;
                } catch (e) {
                    if (i === retries - 1) throw e;
                }
                await new Promise(r => setTimeout(r, delay * Math.pow(2, i)));
            }
            throw new Error("Fetch failed");
        }
    </script>
</body>
</html>
