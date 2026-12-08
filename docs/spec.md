# 명세: 느린 네트워크에서도 잘 작동하는 차량 등록, EV 카드 등록 앱

- 상태: 초안. 2026-12-08 다른 저장소에서 조사한 내용을 옮겼다.
- 사실 확인: 2026-12-08, 웹 페이지를 요약 도구(WebFetch)로 읽어 확인했다. 인용은 요약 출력 속 문장이고 원문과 글자 단위로 대조하지 않았다. `[재대조]`는 두 번째 조사로 다시 대조한 값, `[신규 확인]`은 뒤에 따로 확인한 값이다. 버전은 설치 전에 `npm view <패키지> version peerDependencies`로 다시 본다.
- `추정:`으로 시작하는 줄은 판단이고, 이유와 확인 방법을 붙였다.
- 이 앱은 개인 학습용이다. 실제 하이패스 카드, 결제, 주차 API를 쓰지 않고 특정 회사와 관계없다.

## 1. 목적: 느린 네트워크에서도 잘 작동함을 보여 주기

### 1-1. "잘 작동한다"의 기준
요청이 늘 성공한다는 뜻이 아니다. 어떤 네트워크 조건에서도 다음 다섯 가지가 지켜진다는 뜻이다.
1. 화면이 멈추지 않는다. 기다리는 동안 진행 상태를 보여 주고 다른 조작을 막지 않는다.
2. 같은 의도의 요청이 두 번 처리되지 않는다.
3. 결과를 모르는 상태(시간 초과, 응답 유실)는 다시 조회해 확정한다.
4. 오프라인이어도 네트워크가 필요 없는 단계(촬영, 문자 인식, NFC 태그 읽기)는 진행하고, 저장만 대기시킨다. 연결이 돌아오면 대기한 저장을 보낸다.
5. 지금 상태(처리 중, 결과 확인 중, 대기 중, 실패)를 사용자에게 문장으로 알린다.

### 1-2. 이 목적을 고른 근거 (확인일 2026-12-08, WebFetch 요약 경유)
- 과기정통부 2025년 통신서비스 품질평가(2025-12-30 발표, 뉴시스 보도로 확인, 보도자료 원문은 확인 못 함): LTE 평균 다운로드는 고속도로 113.80Mbps, 지하철 123.16Mbps, 실내시설 97.56Mbps다. LTE 품질 미흡은 600개 지점 중 58곳(9.6%)이고, 미흡은 "기준 속도(6Mbps)를 넘지 못하는 비율이 10% 이상 측정되는 지역"이다. 고속도로 LTE 화상회의 기준(45Mbps) 충족률은 79%다. (https://www.newsis.com/view/NISX20251230_0003459183)
- 지하주차장, 터널 품질 수치는 공식 자료에서 찾지 못했다.
- 추정: 평균 속도는 충분하지만 차 안, 휴게소, 주차장에서 순간 지연이나 끊김은 흔하다. 결제, 충전 요청 중 끊김은 돈의 정합성 문제가 된다. 그렇게 본 이유는 위 미흡 지점 비율과 앱 사용 장소다. 확인 방법: 6장 PG 문서의 멱등 키, 조회 API 설명과 대조한다.

### 1-3. 상단 네트워크 바
- 위치: 모든 화면 위에 고정한다. 공통 레이아웃 컴포넌트(`NetworkBar`)로 만들고 상단 안전 영역(safe area) 아래에 둔다. 시연용 앱이므로 배포 빌드에서도 항상 보인다.
- 접힌 상태(한 줄): 프로필 이름, 온라인/오프라인, 설정 속도(kbps), 지연(ms), 최근 요청 소요 시간(ms), 대기 중 요청 수.
- 펼친 상태:
  - 프로필 6개: 정상, 느림(지연 3초), 매우 느림(지연 10초, 대역폭 제한), 오프라인, 간헐 실패(30%), 응답 유실.
  - 직접 조절: 지연, 지터, 대역폭, 실패율, 응답 유실률, 요청 시간 초과.
  - 실측: 최근 요청 목록(요청 이름, 소요 시간, 주고받은 바이트로 계산한 실효 속도, 결과: 성공, 실패, 시간 초과, 응답 유실 후 재조회, 재시도 횟수, 멱등 키 앞 6자리).
  - 카운터: 보낸 요청 수와 모의 서버가 실제로 처리한 수. 응답 유실 프로필에서 요청 수가 처리 수보다 많아도 처리 수가 의도 수와 같으면 중복 처리가 없다는 증거다.
- 표시하는 속도는 설정값과 앱 요청의 실측값이다. 기기 실제 회선 속도는 표시하지 않는다. WebView에서 회선 속도를 읽는 방법은 확인 못 함. 연결 종류(와이파이, 셀룰러)는 Capacitor 공식 Network 플러그인으로 받을 후보다(버전, Capacitor 9 호환 확인 못 함).

### 1-4. 시연 시나리오
README에 화면 녹화와 함께 싣는다.
1. 정상: 번호판을 찍어 차량을 등록한다. 바의 소요 시간이 짧다.
2. 매우 느림: 자동 주차비 결제를 켠다. 버튼은 처리 중으로 막히고, 다른 탭으로 옮겨도 화면이 멈추지 않는다. 바에 대기 중 요청 1이 보인다.
3. 응답 유실: 멤버십 연결을 누른다. 화면은 "결과 확인 중"으로 바뀌고 재조회로 연결됨이 확정된다. 바의 카운터가 요청 2, 처리 1을 보여 준다.
4. 오프라인: 번호판 촬영과 인식, NFC 태그 읽기는 진행되고 저장만 대기한다. 정상으로 돌리면 대기한 저장이 전송된다.
5. 간헐 실패: 같은 흐름을 반복해도 중복 처리 없이 끝난다.

### 1-5. 전송 층 설계
- 구조: 화면 → composable → API 클라이언트(`src/api/client.ts`) → 전송 층(`src/api/transport.ts`) → 실제 fetch 또는 모의 서버(`src/api/mockServer.ts`). 네트워크 조건 시뮬레이터와 실측 기록은 전송 층에 끼운다. 브리지 실패 상태(권한, NFC)와 네트워크 실패는 다른 층에서 다룬다.
- 모의 서버는 앱 안에서 상태(등록 차량, 결제 설정, 멱등 키 기록, 처리 횟수)를 가진다. 그래서 "서버는 처리했는데 응답이 사라짐"을 정확히 만들 수 있다. 실제 서버를 쓸 때도 요청을 보낸 뒤 응답을 버리는 방식으로 같은 상황을 만든다.
- 대역폭 제한은 주고받는 바이트 수에 비례한 지연으로 흉내 낸다.
- 앱 쪽 처리:
  - 요청마다 시간 초과와 `AbortController`. 화면을 떠나면 취소한다.
  - 결제 설정, 멤버십 연결, 차량 저장 요청에는 멱등 키를 붙인다. 키는 사용자 의도(버튼 누름) 하나에 하나를 만들고, 재시도에는 같은 키를 쓴다. 금액이나 대상이 바뀌면 새 키를 만든다.
  - 시간 초과나 응답 유실이면 바로 다시 보내지 않고 상태를 다시 조회한다. 재시도는 같은 키로 간격을 늘려 몇 번만 한다.
  - 기다리던 요청과 오프라인 대기 저장은 키와 함께 저장해 두고, 앱이 다시 열리거나 연결이 돌아오면 처리한다.
  - 온라인/오프라인은 시뮬레이터 상태와 기기 상태를 같은 인터페이스(`network.status()`)로 받는다.
  - CapacitorHttp는 켜지 않는다(기본값 꺼짐: "By default, the patching of `window.fetch` and `XMLHttpRequest` to use native libraries is disabled."). 추정: 켜면 요청이 WebView 밖으로 나가 DevTools 제한이 걸리지 않는다. 근거는 Ionic 포럼 글(검색 요약 기준)이다. 확인 방법: 설정을 바꿔 같은 요청의 지연을 비교한다.
- 완료 조건: 프로필 6개마다 차량 등록, 자동 결제 켜기, 멤버십 연결을 시나리오 테스트(가짜 타이머)로 돌려 1-1의 기준 1~5가 지켜진다. 응답 유실 프로필에서 모의 서버의 처리 횟수가 의도 수와 같다.

### 1-6. 네트워크를 수동으로 제어하는 방법 검토
| 층 | 방법 | 가능 여부 | 한계 |
|---|---|---|---|
| 앱 안 전송 층 (채택) | API 클라이언트를 감싼 시뮬레이터가 지연, 대역폭, 실패, 시간 초과, 응답 유실을 넣는다 | 가능. 브라우저, 에뮬레이터, 실기기 모두 같다 | 앱이 보내는 요청에만 걸린다. TCP 재전송, DNS, TLS 연결 지연은 재현하지 못한다 |
| 브라우저 개발 도구 | Chrome DevTools 네트워크 제한. "To emulate fast 4G, slow 4G, or 3G, select the corresponding preset", 사용자 정의 프로필 가능. WebView는 `setWebContentsDebuggingEnabled`로 켠 뒤 chrome://inspect로 연결 | 가능 | CDP의 패킷 손실 옵션은 "WebRTC packet loss"로 WebRTC에만 적용되어 HTTP 손실은 넣지 못한다. 원격 WebView 인스펙터에서 제한이 똑같이 걸린다는 문장은 찾지 못했다(추정: 같은 DevTools라 걸린다. 확인 방법: chrome://inspect에서 직접 걸어 본다) |
| Android 에뮬레이터 | 실행 옵션 `-netdelay`, `-netspeed`, 실행 중 콘솔 `network delay`, `network speed` (`adb emu`로 한 줄 실행) | 가능 | 패킷 손실 옵션이 없다. 속도 프리셋 값이 명령줄 문서와 콘솔 문서에서 달라 숫자를 직접 준다 |
| Windows 개발 PC | clumsy: "makes your network condition on Windows significantly worse", lag, drop 등. MIT, 최신 릴리스 0.3 (2023-10-21) | 가능 | 추정: PC를 지나는 패킷에만 걸리므로 에뮬레이터나 PC 핫스팟에 붙인 실기기에만 효과가 있다. README의 지원 OS는 Windows 7, 8, 10이고 11 언급은 없다 |
| 실기기 패킷 (Android) | VpnService로 기기의 IP 패킷을 가로챈다. "Each read from the descriptor retrieves an outgoing packet", 첫 사용 때 동의 대화상자, 상시 알림, 사용자당 VPN 하나 | 가능 | 지연, 손실 기능은 API에 없어 IP 패킷을 읽고 다시 쓰는 코드를 직접 짜야 한다(추정: 사용자 공간 TCP 처리까지 필요). 토이 범위를 넘는다 |
| 실기기 패킷 (iOS) | NEPacketTunnelProvider. `com.apple.developer.networking.networkextension` entitlement와 앱 확장 타깃 필요 | 이 환경에서 불가 | 무료 계정으로 안 된다는 근거는 Apple 포럼 DTS 답변("No.")뿐이다. Xcode가 필요해 Windows에서는 빌드할 수 없다. Network Link Conditioner(Settings > Developer)도 Xcode 연결 기기용이다 |
| 실기기 대역폭 (루팅 없는 Android, adb) | 공식 방법을 검색에서 찾지 못했다 | 찾지 못함 | AOSP network-simulation 문서는 Automotive용이고 adb root가 필요하다(검색 요약 기준) |

출처: https://developer.chrome.com/docs/devtools/network/reference, https://developer.chrome.com/docs/devtools/remote-debugging/webviews, https://raw.githubusercontent.com/ChromeDevTools/devtools-protocol/master/pdl/domains/Network.pdl, https://developer.android.com/studio/run/emulator-commandline, https://developer.android.com/studio/run/emulator-console, https://github.com/jagt/clumsy, https://developer.android.com/develop/connectivity/vpn, https://developer.android.com/reference/android/net/VpnService, https://developer.apple.com/documentation/networkextension/nepackettunnelprovider, https://developer.apple.com/forums/thread/746373, https://capacitorjs.com/docs/apis/http (확인일 2026-12-08)

판단: 네트워크 수동 제어는 가능하다. 앱 안 전송 층에서 하는 것이 플랫폼과 관계없이 되고 상단 바에서 바로 바꿀 수 있다. 패킷 제어는 불가능하지 않지만, Android는 VpnService로 직접 패킷 처리를 짜야 하고 iOS는 유료 계정과 macOS가 있어야 해서 이 토이 프로젝트에서는 하지 않는다. 앱 안 시뮬레이터가 재현하지 못하는 연결 층 지연은 에뮬레이터 옵션과 clumsy로 보완해, 앱 안 실측값이 실제 지연에도 같은 방향으로 반응하는지 확인한다.


## 2. 화면 (기능 화면 5개 + 상단 네트워크 바)

실제 하이패스 카드, 실제 결제와 주차 API는 쓰지 않는다. 결제와 등록 서버는 모의 구현이다.

| 화면 | 기능 | 브리지 |
|---|---|---|
| (모든 화면 공통) 상단 네트워크 바 | 1-3절 | 없음 |
| 차량 등록 | 번호판을 찍거나 앨범에서 골라 문자 인식. 인식 후보를 보여 주고 사용자가 확인, 수정. 한국 번호판 형식 검사(웹 쪽 도메인 로직). 오프라인이면 저장 대기 | `camera.take()`, `camera.pick()`, `ocr.recognize()` |
| 자동 결제 설정 | 등록한 차량에 자동 주차비 결제, 스마트톨링 켜기와 끄기. 선불 잔액 표시(모의). 처리 중 중복 탭 방지, 결과 확인 중 표시 | 없음(웹 상태, 모의 API) |
| EV 카드 등록 | NTAG 스티커를 EV 충전 제휴 하이패스 카드로 삼아 태그 id를 읽어 등록. 이미 등록된 id면 안내. 충전 멤버십 연결 동의. 연결 버튼 중복 탭 방지. 오프라인이면 저장 대기 | `nfc.scan()` |
| 기기 상태 | NFC 미지원, 꺼짐이면 설정 이동 안내 | `nfc.status()`, `nfc.openSettings()` (직접 만든 Kotlin 플러그인) |
| 내 차량, 카드 목록 | 등록한 차량과 카드 요약. 저장 대기 항목 표시 | 없음 |

- 번호판 형식 검사는 브리지 실패 상태에 넣지 않는다. 브리지는 "인식된 문자열"까지만 돌려주고, 형식이 맞는지는 화면 쪽 도메인 로직이 판정한다.
- 실제 하이패스 카드는 읽지 않는다. 카드 규격(ISO 14443 A/B, ISO-DEP 여부)과 잔액 읽기 명령은 공개 자료를 확인 못 함. 추정: 결제수단 카드의 명령, 키는 비공개이고 약관이 역분석을 막을 가능성이 있다. 그렇게 본 이유는 전자금융업자가 발행한 결제수단 카드라는 점이다. 확인 방법: 발행사 이용약관 원문.


## 3. 기술 선택

### 3-1. 브리지 인터페이스
- `src/bridge/camera.ts`, `src/bridge/ocr.ts`, `src/bridge/nfc.ts`에 TypeScript 인터페이스를 둔다. 결과는 `{ ok: true, data } | { ok: false, reason: 'unsupported' | 'disabled' | 'permission-denied' | 'cancelled' | 'timeout' | 'unknown' }` 같은 판별 유니언으로 통일한다.
- 구현 3개를 같은 인터페이스로 만든다: 공개 플러그인 어댑터(camera, ML Kit, capgo), 직접 만든 Kotlin 플러그인, 모의 구현. 브라우저 개발과 단위 테스트는 모의 구현으로 한다. 모의 OCR은 번호판 문자열 후보를 정해 둔 값으로 돌려준다.
- 화면은 `useCamera()`, `usePlateRecognition()`, `useNfc()` composable만 부른다. 리스너 등록, 해제(`onUnmounted`)는 composable 안에서 한다.

### 3-2. 런타임과 UI
| 항목 | 선택 | 근거 (확인일 2026-12-08) |
|---|---|---|
| UI | @ionic/vue 9.0.15, MIT `[재대조]`. 생성 `ionic start myApp blank --type vue` `[재대조]`, 앞서 `npm install -g @ionic/cli` | https://registry.npmjs.org/@ionic/vue/latest, https://ionicframework.com/docs/vue/quickstart |
| 네이티브 런타임 | @capacitor/core 9.1.1, MIT `[재대조]` | https://registry.npmjs.org/@capacitor/core/latest |
| 개발 환경 | "you will need NodeJS 24 or higher installed.", "Capacitor 9 requires a minimum of Android Studio 2026.1.4.", Android SDK Platforms API 26 이상, "To build iOS apps, you will need macOS." `[재대조]` | https://capacitorjs.com/docs/getting-started/environment-setup |
| 언어 | Vue 3 Composition API + TypeScript | Ionic Vue가 지원하는 Vue 버전은 확인 못 함(@ionic/vue에 peerDependencies 필드 없음 `[재대조]`). 확인 방법: `npm view @ionic/vue devDependencies.vue` |

### 3-3. 카메라와 번호판 인식
- 촬영: @capacitor/camera 9.0.0, MIT, peer @capacitor/core >=9.0.0 `[재대조]` (https://registry.npmjs.org/@capacitor/camera/latest)
- "Version 8.1.0 introduces a new improved API and deprecates getPhoto and pickImages." `[재대조]` 새 API `takePhoto`, `chooseFromGallery`를 쓴다. 기본 소스 선택 프롬프트가 없어져 촬영, 앨범 선택 UI를 앱이 만든다 `[재대조]` (https://capacitorjs.com/docs/apis/camera). 이 선택 UI가 공통 컴포넌트 후보다.
- "The Camera plugin requires no permissions, unless using saveToGallery: true" `[재대조]`
- 같은 문서가 App 플러그인의 `appRestoredResult`를 들어 카메라 데이터를 처리하라고 안내한다 `[재대조]`. 1차 조사 요약: 카메라가 별도 Activity에서 돌기 때문. 브리지 인터페이스의 복원 처리 항목으로 넣는다.
- 웹에서는 PWA Elements가 없으면 `<input type="file">`로 대체되고 chooseFromGallery는 항상 file input을 쓴다 `[재대조]`.
- 문자 인식: @capacitor-mlkit/text-recognition 8.2.2, Apache-2.0, peer @capacitor/core >=8.0.0 `[재대조]` `[신규 확인]` (https://registry.npmjs.org/@capacitor-mlkit/text-recognition/latest). 범위가 >=8.0.0이라 9를 허용하지만, Capacitor 9에서 동작하는지는 확인 못 함. 확인 방법: docs/build-plan.md D 단계 Android 빌드.
- 한국어: script 옵션 값에 KOREAN이 있고 기본값은 Latin이다. README 인용 "This plugin bundles a separate model for each supported script (Latin, Chinese, Devanagari, Japanese, and Korean)." Android 의존성 `com.google.mlkit:text-recognition-korean`, iOS pod `GoogleMLKit/TextRecognitionKorean` `[신규 확인]` (https://raw.githubusercontent.com/capawesome-team/capacitor-mlkit/main/packages/text-recognition/README.md). 어댑터에서 Korean script를 명시한다.
- 인식 모델이 앱에 들어 있어 문자 인식은 네트워크 없이 기기 안에서 된다. 1-1의 기준 4(오프라인에서도 촬영과 인식은 진행)가 이 선택에 기대고 있다. "All five models are bundled so that every script can be used at runtime without an additional download." `[신규 확인]`
- "Each model increases the size of your app by several megabytes." `[신규 확인]` 토이 프로젝트에서는 문제가 되지 않는다. 앱 크기와 인식 위치(기기 안, 서버)를 고른 이유는 README에 적는다.
- iOS는 "This plugin only supports CocoaPods for iOS dependency management." `[신규 확인]`. Capacitor 9 iOS 프로젝트의 기본 의존성 관리 방식은 확인 못 함. Windows에서는 iOS 빌드를 하지 않으므로 이번 범위에 영향이 없다.
- 추정: 번호판 인식률은 각도, 조명, 번호판 종류에 따라 흔들린다. 인식 결과를 확정하지 않고 후보로 보여 준 뒤 사용자가 고치게 한다. 그렇게 본 이유는 OCR 결과가 틀릴 수 있다는 일반 성질이다. 확인 방법: docs/build-plan.md E 단계에서 본인 차량이나 인쇄한 견본 번호판으로 여러 번 찍어 본다.
- 확장(시간이 남을 때만): QR @capacitor-mlkit/barcode-scanning 8.2.2, peer @capacitor/core >=8.0.0 `[재대조]` `[신규 확인]`.

### 3-4. NFC (EV 카드 등록, 기기 상태)
| 후보 | 버전, 라이선스 | Capacitor 9 | 판단 |
|---|---|---|---|
| **@capgo/capacitor-nfc** | 9.0.0, MPL-2.0 `[재대조]` | peer ^9.0.0 `[재대조]` | **선택**. Android, iOS, 웹 미지원. NDEF 읽기 리스너, write(), 태그 id ("Raw identifier bytes for the tag.") `[재대조]`. 태그 id 읽기만 쓴다 |
| @capawesome-team/capacitor-nfc | 공개 npm에서 조회 안 됨(1차 조사) | 확인 못 함 | 제외. "This plugin is only available with a Capawesome Cloud plan." `[재대조]` |
| @exxili/capacitor-nfc | 0.0.14, MIT `[재대조]` | peer >=6.0.0 <9.0.0 `[재대조]`, 9 범위 밖 | 제외 |
| phonegap-nfc + @awesome-cordova-plugins/nfc | 1.2.0 / 9.7.0, MIT (1차 조사) | Cordova 플러그인, Capacitor 9 공식 호환 확인 못 함 | 제외. Capacitor용 플러그인(capgo)이 있어 Cordova 호환 계층을 더할 이유가 없다 |
| Web NFC (NDEFReader) | 브라우저 API | 해당 없음 | 제외. "Web NFC is available on Android in Chrome 89.", NDEF만, ISO-DEP 등 저수준 I/O 미지원 `[재대조]`. iPhone에서 못 쓰므로 양 플랫폼 전제에 맞지 않는다(1차 조사). WebView 안 동작은 확인 못 함 |

출처: https://registry.npmjs.org/@capgo/capacitor-nfc/latest, https://raw.githubusercontent.com/Cap-go/capacitor-nfc/main/README.md, https://capawesome.io/plugins/nfc/, https://registry.npmjs.org/@exxili/capacitor-nfc/latest, https://github.com/chariotsolutions/phonegap-nfc, https://developer.chrome.com/docs/capabilities/nfc

- capgo transceive는 Android NfcV/NfcA, iOS ISO 15693/MIFARE로 적혀 있고 IsoDep 언급은 요약 응답에 없다 `[재대조]`. 추정: 이 앱은 태그 id만 쓰므로 transceive가 필요 없다. 확인 방법: 실기기에서 NTAG 스캔.
- "UID"라는 단어는 capgo README의 iOS tag 세션 옵션 설명("Allows reading UID from unformatted tags")에만 나온다 `[재대조]`. iOS에서 태그 id를 받으려면 이 옵션이 필요한지 iOS 어댑터에서 처리한다.
- Android: `<uses-permission android:name="android.permission.NFC" />` `[재대조]`. Android 17(API 37) 이상을 대상으로 하면 activity에 `android.permission.DISPATCH_NFC_MESSAGE` 보호가 필요하다 `[재대조]` (https://developer.android.com/develop/connectivity/nfc/nfc)
- iOS: Core NFC entitlement와 Info.plist `NFCReaderUsageDescription`이 필요하다(1차 조사). Xcode가 "Personal development teams ... do not support the Near Field Communication Tag Reading capability." 오류를 낸다는 포럼 글이 있다 `[재대조]` (https://developer.apple.com/forums/thread/657348, 해결 답변 없음, Apple 공식 문서 문장은 확인 못 함).
- 태그: NTAG213/215/216 스티커. "designed to fully comply to NFC Forum Type 2 Tag and ISO/IEC14443 Type A specifications." `[재대조]` (https://www.nxp.com/products/NTAG213_215_216). 태그 id만 읽으므로 용량은 따지지 않는다.

### 3-5. 직접 만드는 브리지 (Kotlin 로컬 플러그인)
- 실제 하이브리드 앱에서 브리지의 네이티브 쪽은 앱 엔지니어와 함께 만드는 모듈인 경우가 많다(추정). 네이티브 쪽 구조를 한 번 직접 써 보면 앱 엔지니어와 소통할 근거가 된다.
- 기능: `status()`(NFC 미지원, 꺼짐, 켜짐), `openSettings()`. capgo가 다루지 않는 영역을 맡겨 공개 플러그인과 역할이 겹치지 않게 한다. 추정: capgo에 같은 기능이 있는지는 README 요약에서 확인 못 함. 확인 방법: capgo README 원문의 메서드 목록.
- 구조(https://capacitorjs.com/docs/android/custom-code `[재대조]`): 클래스에 `@CapacitorPlugin(name = "NfcStatus")`, 메서드에 `@PluginMethod()`, `PluginCall.resolve()`로 응답, `MainActivity.onCreate`에서 `super.onCreate(savedInstanceState)` 앞에 `registerPlugin()` `[재대조]`. 웹은 `registerPlugin('NfcStatus')`, 이벤트는 `notifyListeners`, `addListener`, `remove()`(1차 조사).

## 4. 폰 기종의 역할

설계(1~3장)는 폰 기종과 관계없다. 기종은 실기기로 어느 플랫폼을 먼저 확인하느냐만 정한다. 네트워크 바와 전송 층은 브라우저에서도 똑같이 돌아 기종과 관계없이 시연할 수 있다.

| 실기기 | 확인 범위 | 근거 |
|---|---|---|
| Android 폰 | Windows에서 빌드해 카메라, 번호판 인식, NFC, Kotlin 플러그인까지 실기기 확인 | environment-setup 페이지의 Android Studio 요구 `[재대조]`. USB 디버깅(1차 조사, https://developer.android.com/studio/debug/dev-options) |
| iPhone만 있음 | Windows에서는 iOS 빌드 불가 `[재대조]`. 브리지 인터페이스, 모의 구현, 화면, 네트워크 바는 그대로 만들고, Android 실기기 확인은 Android 에뮬레이터(카메라, 번호판 이미지 인식)로 대신한다. NFC 실기기 확인은 빠진다 | 추정: Android 에뮬레이터에서 NFC 태그 스캔은 할 수 없다. 확인 방법: Android Studio 에뮬레이터 확장 제어 메뉴 |

## 5. 진행 순서 (제안)
목적이 네트워크 처리이므로 전송 층과 네트워크 바를 먼저 만들고, 기능 화면은 그 위에 얹는다.
1. 전송 층(시간 초과, 멱등 키, 재조회, 오프라인 대기), 모의 서버, 상단 네트워크 바(프로필 6개, 직접 조절, 실측, 카운터). PC 브라우저에서 확인
2. 브리지 인터페이스(camera, ocr, nfc)와 실패 상태 정의, 모의 구현
3. Ionic Vue 화면: 차량 등록, 자동 결제 설정, EV 카드 등록, 내 차량과 카드 목록, 기기 상태. 공통 컴포넌트(권한 안내, 빈 상태, 촬영 소스 선택, 인식 결과 확인, 요청 상태 표시). 버튼 중복 탭 방지
4. 카메라 어댑터(@capacitor/camera), `appRestoredResult` 복원 처리, 번호판 인식 어댑터(ML Kit, Korean script), 번호판 형식 검사
5. Kotlin 로컬 플러그인 `NfcStatus`
6. EV 카드 등록: NFC 어댑터(@capgo/capacitor-nfc)로 태그 id 등록, 충전 멤버십 연결(모의 API)
7. 프로필 6개 시나리오 테스트(1-5절 완료 조건), README에 목적, 구조도(화면 → composable → API 클라이언트·전송 층 / 브리지 인터페이스 → 어댑터 → 네이티브), 1-1 기준표, 1-4 시연 시나리오 화면 녹화, 막힌 점 기록

## 6. 모의 API 기준

- 위치: 앱 안 `src/api/mockServer.ts`. 전송 층(1-5절) 뒤에 둔다. 백엔드 서버를 두지 않는다.
- MSW 브라우저 모드(Service Worker)는 쓰지 않는다. iOS WKWebView는 Service Worker를 App-Bound Domains에서만 지원하고("documenting that Service Workers would only work with App-Bound Domains."), 워커는 "workers can only be loaded via HTTP or HTTPS protocols."라서 Capacitor의 커스텀 스킴에서 동작하지 않을 가능성이 높다(https://bugs.webkit.org/show_bug.cgi?id=206741). Android는 `android.resolveServiceWorkerRequests`(기본 true)가 있으나 MSW 등록 성공 여부는 확인 못 함(https://capacitorjs.com/docs/v8/config). MSW 최신은 v3.0.10(https://github.com/mswjs/msw/releases).
- 실제 PG를 쓰지 않는 이유: 토스페이먼츠는 문서용 테스트 키가 있지만("신청 전에는 문서에 있는 테스트 키로 결제를 연동해보세요."), 결제 승인 API는 서버에서 시크릿 키로 호출해야 하고 "시크릿 키는 클라이언트, GitHub 등 외부에 노출되면 안 됩니다."(https://docs.tosspayments.com/guides/v2/payment-widget/integration). 이 저장소는 공개 저장소이고 서버가 없다. WebView 연동 가이드는 Android, iOS 네이티브, Flutter, React Native만 다루고 Capacitor용 공식 플러그인은 찾지 못했다(https://docs.tosspayments.com/guides/v2/webview).
- 모의 API가 따라 할 실제 PG 규칙:
  - 멱등 키: 요청 헤더 `Idempotency-Key`. 토스페이먼츠 "모든 POST 메서드 API는 요청에 멱등키 헤더를 추가해서 사용할 수 있습니다.", "멱등키는 처음 요청에 사용한 날부터 15일간 유효합니다."(https://docs.tosspayments.com/reference/using-api/idempotency-key). 포트원 V2 "멱등성 보장 기간: 3시간 (추후 변경 가능)"(https://developers.portone.io/api/rest-v2).
  - 같은 키로 다시 오면 처리하지 않고 처음 응답을 그대로 돌려준다.
  - 같은 키의 요청이 아직 처리 중이면 409로 거절한다. 근거는 포트원 `IDEMPOTENCY_OUTSTANDING_REQUEST`인데 검색 요약으로만 봐서 원문 확인 못 함.
  - 상태 조회 엔드포인트를 둔다(예: `GET /payment-settings/:vehicleId`, `GET /memberships/:cardId`). 앱은 시간 초과 뒤 이것으로 결과를 확정한다.
  - 모의 서버는 키별 처리 횟수를 세어 네트워크 바 카운터에 보낸다.

## 7. 주의
- 회사 로고, 상표 이미지, 실제 앱 화면 이미지를 저장소에 넣지 않는다. README에 개인 학습용이며 특정 회사와 관계없다고 적는다.
- 다른 사람 차량의 번호판 사진을 커밋하지 않는다. 본인 차량이나 인쇄한 견본 번호판을 쓰고, 테스트 이미지는 커밋하지 않는다.
- 시크릿 키, 토큰을 커밋하지 않는다. 공개 저장소다.
- @capgo/capacitor-nfc는 MPL-2.0이다. 추정: 플러그인 파일을 고치지 않고 의존성으로 쓰는 개인 프로젝트에는 제약이 거의 없다. 그렇게 본 이유는 MPL-2.0이 파일 단위 공개 의무라는 일반 지식이다. 확인 방법: MPL-2.0 원문 3장.
- README와 커밋 메시지에는 실제로 확인한 것만 쓰고, 확인하지 못한 것은 "확인 못 함"으로 쓴다.
