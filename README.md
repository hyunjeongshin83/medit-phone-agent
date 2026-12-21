# MedIT 폰 에이전트 (v13) 설치 — 한 번만

준비: 안드로이드 11 이상, 와이파이

1. **앱 2개** — F-Droid에서 `Termux`, `Termux:API` (둘 다 같은 곳에서)
   - Termux:API를 열면 나오는 **DISABLE BATTERY OPTIMIZATIONS**를 눌러 허용
2. **도구 설치** (Termux에 붙여넣기)
   ```
   pkg update -y && pkg install -y android-tools curl jq termux-api
   ```
3. **파일 권한** → 허용
   ```
   termux-setup-storage
   ```
4. **프로그램 받기**
   ```
   curl -fsSL https://raw.githubusercontent.com/hyunjeongshin83/medit-phone-agent/main/medit_agent.sh -o ~/medit_agent.sh
   ```
   (저장소가 공개일 때만 돼요. 안 되면 첨부 파일을 다운로드 폴더에 저장한 뒤 `cp /sdcard/Download/medit_agent.sh ~/`)
5. **API 키 만들기** — 쓰실 쪽 하나 또는 둘 다
   - Claude: console.anthropic.com > API Keys
   - GPT: platform.openai.com > API keys
   - 키는 채팅에 붙여 넣지 말고, 처음 실행할 때 프로그램이 물으면 거기에만 (휴대폰에만 저장)
6. **무선 디버깅 페어링·연결 — 한 줄로 (v8)**
   ```
   bash ~/medit_agent.sh --setup
   ```
   개발자 옵션이 열리면: 무선 디버깅 켜기 → 페어링 코드로 기기 페어링 → Termux에 6자리 코드 입력. 다음부터는 자동 연결돼요.

   손으로 할 때 (위가 안 될 때만):
   **무선 디버깅 페어링 (화면 분할)** — 위: 설정, 아래: Termux
   - 설정 > 개발자 옵션 > 무선 디버깅 켜기 > 페어링 코드로 기기 페어링
   - Termux: `adb pair IP:포트` → 6자리 코드
7. **연결** — 무선 디버깅 화면 맨 위 IP:포트
   ```
   adb connect IP:포트
   ```
8. **알림 읽기 허용 (메일·카톡 기능)** — 설정 검색창에 `알림 접근` → `Termux:API` 켜기

다음부터는 7번 연결 후 바로 시키기. (휴대폰을 껐다 켜면 포트가 바뀌어요)

## 시키는 법
```
bash ~/medit_agent.sh "코레일톡에서 12월 21일 서울에서 경주 KTX 특실 조회해줘"
```
| 하고 싶은 것 | 명령 |
|---|---|
| 음성으로 시키기 | `bash ~/medit_agent.sh -v` |
| GPT로 시키기 | `bash ~/medit_agent.sh --gpt "할 일"` |
| 메일 알림 정리 | `bash ~/medit_agent.sh --mail "예매\|결제"` |
| 카톡 알림 정리 | `bash ~/medit_agent.sh --kakao` |
| 카톡 답장 초안 | `bash ~/medit_agent.sh --reply "방이름" "하고 싶은 말"` |
| 저장된 순서 보기 | `bash ~/medit_agent.sh --list` |
| 최신판 받기 | `bash ~/medit_agent.sh --update` |

## 멈추는 곳 (직접 하셔야 해요)
결제·구매·주문·예매하기·확정·보내기·전송·제출·약관 동의 버튼, 비밀번호·인증번호·카드번호 칸.

## 음주·탄산·당·맥박 기록 (v9)
| 하고 싶은 것 | 명령 |
|---|---|
| 워치 이름 보기 | `bash ~/medit_agent.sh --devices` |
| 소주 2잔 | `bash ~/medit_agent.sh --log 소주 2` |
| 맥주 1캔 | `bash ~/medit_agent.sh --log 맥주 1` |
| 탄산 1캔 | `bash ~/medit_agent.sh --log 탄산 1` |
| 당 (g, 모르면 1) | `bash ~/medit_agent.sh --log 당 30` |
| 맥박 78 (직접) | `bash ~/medit_agent.sh --log 맥박 78` |
| 워치 심박 자동 읽기 | `bash ~/medit_agent.sh --pulse` (픽셀 워치는 Fitbit 앱, 갤럭시 워치는 삼성 헬스 화면에서 읽음) |
| 워치 값 한 번에 (맥박·심박 변이·혈중 산소·피부 온도 변화 등) | `bash ~/medit_agent.sh --vitals` |
| 평소와 비교 보고 (Claude) | `bash ~/medit_agent.sh --report "요즘 괜찮은지"` |
| 평소와 비교 보고 (GPT) | `bash ~/medit_agent.sh --gpt --report "요즘 괜찮은지"` |
| 오늘 합계 | `bash ~/medit_agent.sh --today` |
| 금주노트로 내보내기 | `bash ~/medit_agent.sh --export` |

기록은 휴대폰 안 `~/medit_data/events.csv`에만 쌓여요.

**`--report`는 진단이 아니에요.** 최근 7일을 평소(그 전 30일)와 비교해 보여 주고, 맥박 등이 평소 범위 밖이면 알려 줘요. 위험한지 안전한지는 판정하지 않아요.
- 마지막에 y를 누를 때만 숫자 요약(이름·기기 정보 없음)이 Claude나 GPT로 가요. 끄려면 `MEDIT_HEALTH_AI=0`.
- 워치의 높은·낮은 심박수 알림을 켜 두면, 제조사 기준을 넘을 때 워치가 먼저 알려 줘요.
- 가슴 통증·숨참·실신이 함께 있으면 바로 진료를 받으세요. 위급하면 119.
- 혈관 확장 자체를 재는 워치는 없어요. 일부 최신 갤럭시 워치의 '혈관 부하'가 가장 가까운 값이고, 잘 때 재요.

## 개인정보 보호 (v4)
- AI로 보내기 전에 화면 글자에서 전화번호·이메일·주민번호·카드번호·계좌번호·긴 숫자를 가려요.
- 화면 사진은 기본으로 AI에 보내지 않아요. 꼭 필요할 때만 `--see`를 붙이세요.
- 은행·카드·결제·증권·코인·비밀번호 관리·OTP 앱이 열리면 화면을 읽지 않고 바로 멈춰요.
- **화면 보안 (v5):** 듀얼 메신저·보안 폴더의 앱, 화면 공유·녹화 중, 미러링·외부 화면(듀얼 스크린) 연결 중이면 화면을 읽지 않고 멈춰요.
  - 아무것도 안 켰는데 "듀얼 스크린"으로 멈추면, 휴대폰이 숨은 가상 화면을 쓰는 경우예요. 그때만 `MEDIT_SKIP_DISPLAY_CHECK=1 bash ~/medit_agent.sh "할 일"`
- API 키는 휴대폰 안 `~/.medit_key`, `~/.medit_openai_key`에만 있고, GitHub에는 올라가지 않아요.

## 알아 두기
- 한 번 성공한 일은 순서를 기억해, 다음엔 AI 없이 실행하고 끝에 한 번만 확인해요. 막히면 AI가 고치고 다시 저장해요.
- 메일·카톡 알림의 인증번호는 숫자를 가려요. 카톡 답장 초안을 만들 때만 그 방의 최근 메시지가 AI로 가요.
- 성공할 때까지 반복 예매, ChatGPT·Claude 앱을 대신 조작하는 기능은 넣지 않았어요 (각 회사 약관 금지).
- 비용: Claude Opus 5.5 기준 한 단계 약 1~2센트. 더 싸게: `MEDIT_MODEL=claude-haiku-5-5 bash ~/medit_agent.sh "할 일"`

### 픽셀 워치 (v13)
- 픽셀 워치 값은 휴대폰의 **Fitbit 앱** 화면에서 읽어요. 워치가 Termux를 쓰는 그 휴대폰의 Fitbit 앱에 연결돼 있어야 해요.
- Termux는 헬스 커넥트를 직접 읽을 수 없어요(안드로이드 앱 권한이 필요해요). 그래서 화면 글자를 휴대폰 안에서 읽는 방식을 써요.
- 피부 온도 변화는 술을 마신 뒤 혈관이 넓어질 때 함께 오를 수 있는 값이라, 혈관 확장에 가장 가까운 참고값이에요. 진단은 아니에요.

### 연결 주소 (v13)
- Termux는 같은 휴대폰 안에서 붙으므로 주소는 늘 `127.0.0.1`을 써요. 프로그램이 물으면 **포트 숫자만** 넣으시면 돼요.
- 무선 디버깅은 와이파이에 연결돼 있을 때만 켜져요. LTE만으로는 안 돼요.
- 포트는 두 개예요: 페어링 창 안의 포트(페어링용, 창이 열려 있을 때만), 첫 화면 'IP 주소 및 포트'의 포트(연결용).
