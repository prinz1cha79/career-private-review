# STATE — career-private-review (추출본 운영)

## 목표와 완료 조건
- 목표: `career-private-review-source-2026-12-01.zip`을 `D:\ai-labs\career-private-review\`에 복원하고,
  파일럿 품질 확인 → 진학(2028 전형계획·모집요강) 확충 → 진로 → 위성앱 정확도 순으로 진행.
  개인정보 포함 금지, 공식 데이터만 사용. Vercel 비용이 크면 보류하고 로컬 확인 우선.
- 완료 조건(단위 1): zip 무결성·구조·로컬연결·해시 대조를 실행 결과로 확인, git 로컬 초기화까지.
  GitHub push·Vercel 배포는 별도 승인 후.

## 확인된 사실과 결정
- zip: `D:\ai-labs\career-private-review-source-2026-12-01.zip`, 75,650,850 bytes, 항목 71개.
- 해제: `D:\ai-labs\career-private-review\dist\` + `.openai/hosting.json`. 총 102,956,369 bytes(약 98MB).
- 화면: `dist/index.html` 진차로 앱(상담/자기이해/진로탐색/진학탐색/더보기>지원계획·탐구설계·등급변환…),
  스크린샷과 구조 일치. `app.js` 선두가 `window.JC_HOSTED_CONFIG` + `JCBridge` 분기.
- 로컬 연결: `hosted-config.js`=`{enabled:true}`,
  `hosted-bridge.js` `BASE=http://127.0.0.1:8010` + 승인(`/api/v1/bridge/approval-v2/`) 후 GET/POST 허용 목록.
  CSP도 `connect-src http://127.0.0.1:8010`. 클라우드 LLM·외부 전송 없음.
- 설치본: `dist/downloads/` part01~04(16MB×3 + 14,919,592) 결합 65,251,240 bytes.
  결합 SHA-256=`20e8e5885d122f665c0cc8d2ec119979e6292327bd34ce0d0df37314f842c8c4`.
  동봉 `sha256.txt`의 `d2c768d2…`와 불일치 → txt는 구 리뷰판, 실물은 WORKLOG D290의 최신 빌드 해시와 일치.
  화면 버튼 표기 약 63MB와 부합.
- 무거운 것: exe 분할 65MB + `student-offline/engine.wasm` 10,838,652 + `safari.wasm` 17,641,894.
  Vercel 보류 결정과 일치. git은 `dist/downloads` 바이너리 제외(`.gitignore`), Release로 분리 예정.
- 사용자 결정(2026-12-01): 폴더=`career-private-review`, GitHub=새 private repo,
  Vercel=보류·로컬 확인, 진학 우선=2028 전형계획·모집요강.
- 기존 제품 SSOT: `D:\ai-labs\career-guidance-ai\docs\WORKLOG.md`(D366 최신),
  파일럿 목록=`evaluation/student_voice_1000/PILOT_INDEX.md`,
  자료·코드 위치=`docs/PC_COUNSELING_DATA_AND_QA.md`.
  ChatGPT 파일럿 기록은 위 runs/`REPORT.md`+`COMPARISON.html`+`manifest.json`에 누적.
- Codex `career ai` 세션: id `019ff0fd-f35c-7e70-bc08-a941cd5f3c88`
  (2026-08-11, 구 LangGraph/direct 구조 시절) → 참고만, 현행은 `local_app/` 기준.
- 상담 함수(현행, `career-guidance-ai/local_app/`): `routing.py`(위기·PII·도구추천),
  `pipeline.py`(1턴 라우팅→검색→LLM 1회→후처리), `counseling_cards.py`,
  `counseling_scope_guidance.py`, `activity_constraints.py`, `career.py`(CareerCatalog),
  `structured.py`·`admission.py`·`admission_browse.py`(정형 입시), `satellites.py`,
  `prompting.py`·`postprocess.py`. 연구용 `core/`·`api/main.py`는 수정 금지(보존).

## 완료한 변경과 검증 결과(2026-12-01 추가)
- GitHub private repo 생성·push 완료: `https://github.com/prinz1cha79/career-private-review`
  (branch `master` → `origin/master` 추적). exe 4분할은 제외.
  Pages는 Free 플랜에서 private repo 미지원(422) → 사용자 선택으로 `career-private-review`를
  PUBLIC 전환 후, 루트 서빙용 `https://github.com/prinz1cha79/prinz1cha79.github.io`를 public으로
  신설. `dist` 내용을 루트에 그대로 push(37.7MB, exe 4분할 제외, `.nojekyll` 포함)한 이유:
  project Pages의 `/career-private-review/` 하위경로에서는 앱 내 절대경로(`/tools/`,
  `/app.js`, `/xxx.json` 등 50여 곳)가 깨지므로, byte-identical 루트 서빙이 필요했음.
  Pages source=master / 로 활성화, `https://prinz1cha79.github.io/` 발행.
  live 검증: webfetch로 루트 200 확인 — 상담/자기이해/진로탐색/진학탐색/더보기(지원계획·탐구설계·
  등급변환·면접연습·생기부·오답·내 기록) 전체 렌더. `/try/`, 위성앱(`/tools/`) 경로도 dist에 포함.
  로컬 브리지 검증(이 PC): 8010 응답, Ollama 0.40.18 실행 중, 선택 모델 `gemma4:e4b-it-qat`
  설치됨, admission 197개 대학·2024~2026, satellites 3개 mounted, structured 2027/2028 201개 대학.
  한계: knowledge.ready=false(레코드 0), inference_verified=false(파일럿에서 검증),
  exe 4분할 미포함이라 Pages에서 설치파일 다운로드는 아직 불가 → Release 분리 후 연결 예정.
  → 후속 조치(2026-12-01): 같은-origin fetch(`fetch('/downloads/...part0X')` + 크기·SHA-256
  `20e8e58…` 검증) 구조라 Pages 루트에 4분할을 직접 포함시키는 것으로 해결.
  `prinz1cha79.github.io`에 `downloads/part01~04` push(10cf0c6) — Pages는 CSP 헤더를
  보내지 않으므로 same-origin 조각 다운로드가 그대로 동작. 빌드 후 버튼 정상화 예정.
  인증은 `gh auth login --web`으로 `prinz1cha79` 로그인 후 진행.
  승인 장애 근본원인(2026-12-01): 실행 중이던 8010 서버의 bridge origin이 구 chatgpt.site로
  고정되어 있어 Pages origin 요청이 403. 구 dev supervisor 2개 중단, 8010 홀더 정리,
  `%LOCALAPPDATA%\Jincharo\data\browser-origin.txt`를 Pages URL로 교체(구 값 별도 기록),
  정식 런처(`start_local_student.ps1 -BrowserOrigin …`, 작업디렉터리=프로젝트 루트 — 다른
  위치에서 실행하면 `No module named 'local_app'`로 실패)로 제품 서버 재시작.
  상태: origin=github.io, paired=false. curl POST begin의 400은 curl 헤더 문제였고,
  PowerShell 재현 시 409 "already waiting"로 begin 자체는 정상. 사용자 Chrome 클릭이
  서버에 도달해 현재 승인 대기 중.
- `D:\ai-labs\career-private-review\` 생성 + 압축 해제 (기존 `career-guidance-ai` 미수정).
- `.gitignore`(바이너리 제외) 작성, `git init` 로컬만 수행. push·remote 미설정.
- 검증: zip 항목 수(71), 해제 총량, `index.html`/`hosted-bridge.js` 선두,
  parts 크기 4건, 결합 해시 대조, CSP 8010 확인. exe 결합 임시파일 삭제 완료.
- 실행하지 않은 것: GitHub repo 생성·push, Vercel 배포, WORKLOG 갱신, 설치본 재결합 배포.

## 주의 (2026-12-01, index.html 인코딩 사고)
- `?v=` 해시 교체에 PowerShell Get/Set-Content를 써서 index.html이 깨짐
  (54,044B·`?` 3,185개·`<` 91개 손실). Pages에 깨진 채로 배포됨.
- 복구: git blob(be69efb)의 원본 바이트에 해시 2건만 바이트 교체하는
  python 스크립트로 재생성 → 양 repo push → live 바이트 검증 완료
  (57,218B·UTF-8·meta·진차로·`<` 1533개·`?` 11개·webfetch 정상 렌더).
  이후 dist 텍스트 수정은 반드시 바이트 단위 스크립트로 한다.
- 사용자가 깨져 보이면 브라우저 강력 새로고침(Ctrl+Shift+R)으로 해결.
  (서버 바이트·DOM·title 모두 정상 확인済)

## 파일럿 규칙 (2026-12-01 확정)
- 파일럿 질문·답변 수집은 항상 Chrome 실측(Pages 실사이트)으로 한다. API 직접 호출은
  코드 경로 확인용으로만 쓰고 파일럿 판정 근거로 삼지 않는다.
- 지적 해소 루프는 docs/PILOT_FOLLOWUP_LOOP.md 를 따른다: 판정 → 데이터/코드 보완 →
  테스트 → 재검증 → 기록. 남은 부채는 REPORT에 적고 넘어가지 않는다.

## 남은 작업과 다음 행동 (2026-12-01 갱신, D371 완료)
1. repo 2개 live: `career-private-review`(소스, public) + `prinz1cha79.github.io`(Pages).
   exe 4분할은 Pages 루트에 직접 포함으로 해결됨.
2. 파일럿 D367 완료 (Pages 실사이트 Q1 + API 재검증 Q2): Q1 통과.
   Q2 1차 미흡(수능최저 무근거 "없음" 단정) → `career-guidance-ai`에 후속 지시어
   정형조회 계승 수정(`_resolve_plan_followup`, 테스트 6개·관련 104 통과·기존 실패 3건 동일) 후
   동일 질문 재검증 통과(2028 실제값·R2·LLM 0회). 기록: `runs/d367-pages-20261201/` + PILOT_INDEX + WORKLOG.
3. 파일럿 D368 완료 (19턴 배치 + 재검증): Q1~3·Q7·Q10·Q11·Q13~15·Q19 통과.
   전형명→유형·캠퍼스미기재팩 보완 수정(테스트 9개·관련 107 통과). Q4(없는 전제 창작)·Q12(간접 답변)는 후속 단위로 이관 → D371·D372 후보.
4. 파일럿 D369 완료 (Chrome 실측 6턴): 5통과+1정당보류. D367 Q2·D368 Q5·Q6·Q8·Q9 수정분 실측 재현 확인.
5. 파일럿 D370 완료 (연세 2028 정시 9행 추가 + 검증 의식 확장): 관리대장 공식 원문 추적 17 기록, 테스트 8개·관련 스위트 116 통과(기존 실패 동일), API+Chrome 재검증 통과.
6. 파일럿 D371 완료 (Q4 귀속가드): misattributed_user_university 가드+user_attribution_review 보류, 테스트 5개 통과, 원본 D368-04 문구 검출 확인, 재검증 2턴 깨끗.
7. 남은 파일럿 부채 (다음 단위): Q12 간접 답변 하이라이트·연도 기본값 명시 / 2026 입결 팩 없음(보류 정답, 별도 공식 입결 출처 필요) / Q19 모집단위 "없음" 명시 / 모집요강 안내 연도 기본값(2027 고정 출력) 확인.
8. 진학 확충: 2028 팩을 관리대장(`분야_연도_..._v버전_검증상태` 파일명 규칙) 경유로 승격(공식 원문만).
9. 위성앱(`tools/admission-search`, `/satellites`)은 상담 조회와 동일 출처·범위인지 대조 후 수정.

## 차단 사항과 재현 방법
- 차단(2026-12-01): 실행 PC에 `gh` CLI 없음 → repo 생성·push 미실행. 로컬은 2개 커밋까지 준비됨
  (`fbb51e0`, `be69efb`). exe 4분할은 `.gitignore`로 제외, 추적 용량은 약 38MB.
  재개: GitHub에서 빈 private repo `career-private-review` 생성 후 아래 실행.
  `cd D:\ai-labs\career-private-review; git remote add origin <URL>; git push -u origin master`
  또는 `winget install GitHub.cli` 후 `gh repo create career-private-review --private --source=. --push`.
- 해시 불일치(txt vs 실물)는 배포 전 `sha256.txt` 또는 다운로드 안내 중 어느 쪽을 정본으로 할지 결정 필요.
- 개인정보·비밀값은 코드·로그·커밋에 포함하지 않음. 가상 질문에 실명·학번·연락처 사용 금지.
