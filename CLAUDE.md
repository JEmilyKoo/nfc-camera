# CLAUDE.md

## 목표
네트워크가 느리거나 끊겨도 잘 작동한다는 것을 보여 주는 앱. 모든 화면 상단에 네트워크 바를 항상 보이고, 펼쳐서 조건을 바꾼다.
- 바 표시: 프로필, 온라인/오프라인, 설정 속도, 지연, 최근 요청 소요 시간, 실효 속도, 대기 요청, 보낸 요청 수와 모의 서버 처리 수
- 소재 1: 번호판을 찍어 차량을 등록하고 자동 주차비 결제를 켠다(카메라, 문자 인식)
- 소재 2: NTAG 스티커를 EV 충전 제휴 하이패스 카드로 삼아 NFC로 등록하고 충전 멤버십을 연결한다(NFC)
- 기능 화면 5개 이하. 근거와 세부는 docs/spec.md, 단계는 docs/build-plan.md

## 완료 조건
- 네트워크 프로필 6개(정상, 느림, 매우 느림, 오프라인, 간헐 실패, 응답 유실) 각각에서 차량 등록, 자동 결제 켜기, 멤버십 연결 시나리오 테스트가 통과한다
  - 화면이 멈추지 않는다
  - 같은 의도가 두 번 처리되지 않는다(모의 서버 처리 수 = 의도 수)
  - 결과를 모르면 상태 조회로 확정한다
  - 오프라인에서도 촬영, 인식, 태그 읽기는 되고, 저장은 대기했다가 연결되면 보낸다
  - 상태(처리 중, 결과 확인 중, 대기 중, 실패)를 문장으로 보인다
- 모의 API는 앱 안(`src/api/mockServer.ts`, 전송 층 뒤)에 두고 `Idempotency-Key`, 같은 키 재요청은 처음 응답 반환, 처리 중 같은 키는 409, 상태 조회 엔드포인트를 따른다
- 브리지 `src/bridge/camera.ts`, `ocr.ts`, `nfc.ts`의 결과는 `{ ok: true, data } | { ok: false, reason }`
  - reason: unsupported, disabled, permission-denied, cancelled, timeout, unknown
  - 구현 3개(공개 플러그인 어댑터, Kotlin 로컬 플러그인 NfcStatus, mock)가 같은 인터페이스를 따른다
- 화면은 `useCamera()`, `usePlateRecognition()`, `useNfc()`와 API 클라이언트만 부른다. 플러그인 이름을 화면에 쓰지 않는다
- 번호판 인식은 Korean script. 인식 결과는 후보로 보여 주고 사용자가 고친다. 형식 검사는 화면 쪽 로직
- `npm run build`, `vue-tsc`, 단위 테스트 통과

## 정해진 기술 (바꾸기 전에 사람에게 묻는다)
- Ionic Vue 9 + Capacitor 9, Vue 3 Composition API + TypeScript
- 카메라 `@capacitor/camera`(새 API `takePhoto`, `chooseFromGallery`), 문자 인식 `@capacitor-mlkit/text-recognition`(기기 안 인식), NFC `@capgo/capacitor-nfc`(태그 id 읽기만)
- 쓰지 않는 것: `@capawesome-team/capacitor-nfc`(유료 플랜 전용), `@exxili/capacitor-nfc`(Capacitor 9 범위 밖), Web NFC(iPhone 미지원), MSW 브라우저 모드(iOS WKWebView Service Worker 제약), CapacitorHttp 켜기(DevTools 네트워크 제한이 안 걸릴 수 있음), 실제 PG 연동(시크릿 키와 서버 필요)
- 환경: Node 24 이상, Android Studio 2026.1.4 이상, Android SDK API 26 이상. iOS 빌드는 macOS 필요
- 버전은 2026-12-08 기준이다. 설치 전에 `npm view <패키지> version peerDependencies`로 다시 본다

## 하지 않는 것
- 실제 하이패스 카드 읽기, 실제 결제·주차 API 호출
- 회사 로고, 상표 이미지, 실제 앱 화면 이미지, 다른 사람 번호판 사진 커밋
- 시크릿 키, 토큰 커밋(공개 저장소다)
- README와 커밋 메시지에 확인하지 않은 것을 사실로 쓰기. 확인 못 한 것은 "확인 못 함"으로 쓴다
- 이 저장소 밖 파일 수정
