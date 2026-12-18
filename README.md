# steam_discount_alarm

Steam에 등록된 관심 게임과 번들의 할인 여부를 매일 자동으로 확인해 Windows 팝업 알림과 로그로 알려주는 Python 데스크톱 도구입니다.

> 참고: 이 프로젝트는 Codex의 도움을 받아 제작했습니다.

### 주요기능
* 별도의 외부 패키지 설치 없이 Python 표준 라이브러리만으로 동작하는 경량 할인 체크 스크립트입니다.
* Steam 상점 URL(게임, 번들, 패키지)이나 ID로 가격과 할인 여부를 조회하고 `steam_sale_checker.log`에 결과를 기록합니다.
* Windows 작업 스케줄러와 `pythonw`를 연동해 콘솔 창 노출 없이 로그온 시 하루 1회 백그라운드 실행하며 최상위 팝업(`tkinter`)으로 결과를 알립니다.

### 목차
1. [사용법 및 다운로드](#사용법-및-다운로드)
2. [만든 이유](#만든-이유)
3. [만들면서 배운 점](#만들면서-배운-점)
4. [비공식 프로젝트 및 상표 안내](#비공식-프로젝트-및-상표-안내)
5. [면책조항](#면책조항)

---

### 사용법 및 다운로드

[releases](https://github.com/peropero1111/steam_discount_alarm/releases/tag/v1.0.1) 페이지에서 `alarm.py` 파일을 내려받을 수 있습니다.

사용하기 전에 다음 절차를 따라 주십시오. 아래에 더욱 쉬운 이해를 위한 이미지가 있습니다.

<br>

&nbsp;&nbsp;&nbsp;&nbsp;1. 적당한 폴더에 `alarm.py`를 다운받아 주십시오. 
<br>
&nbsp;&nbsp;&nbsp;&nbsp;2. `alarm.py` 21번 줄과 22번 줄의 `WATCHED_PRODUCTS` 항목에 게임 이름과 그 게임의 Steam 주소를 붙여 넣어 주십시오.
<br>
<br>

&nbsp;&nbsp;&nbsp;&nbsp;3. 작업 스케줄러를 실행한 뒤 작업 만들기를 클릭하여 주십시오.

&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/peropero1111/steam_discount_alarm/blob/main/img/2026-06-06%20220311%20(1).png" width="450" height="450"/>
<br>
<br>

&nbsp;&nbsp;&nbsp;&nbsp;4. 처음 뜨는 창에서 이름을 정하고 `사용자가 로그온할 때만 실행`으로 설정하여 주십시오.

&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/peropero1111/steam_discount_alarm/blob/main/img/2026-06-06%20221706.png" width="450" height="450"/>
<br>
<br>

&nbsp;&nbsp;&nbsp;&nbsp;5. 트리거 메뉴로 넘어가서 새로 만들기를 눌러 주십시오.

&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/peropero1111/steam_discount_alarm/blob/main/img/2026-06-06%20222142.png" width="450" height="450"/>
<br>
<br>

&nbsp;&nbsp;&nbsp;&nbsp;6. 작업 시작을 `로그온할 때`로 설정하고 지연 시간에 체크한 뒤 `30초`로 설정하여 주십시오.

&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/peropero1111/steam_discount_alarm/blob/main/img/2026-06-06%20222246.png" width="450" height="450"/>
<br>
<br>

&nbsp;&nbsp;&nbsp;&nbsp;7. cmd 혹은 PowerShell을 관리자 권한으로 실행해 `where pythonw`를 입력하여 주십시오.

&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/peropero1111/steam_discount_alarm/blob/main/img/2026-06-06%20222759.png" width="450" height="450"/>
<br>
<br>

&nbsp;&nbsp;&nbsp;&nbsp;8. 나온 경로를 기억해 두고 동작 메뉴로 넘어가서 새로 만들기를 눌러 주십시오.

&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/peropero1111/steam_discount_alarm/blob/main/img/2026-06-06%20222357.png" width="450" height="450"/>
<br>
<br>

&nbsp;&nbsp;&nbsp;&nbsp;9. `프로그램/스크립트` 항목에 위에서 확인한 경로를 입력하여 주십시오.
<br>&nbsp;&nbsp;&nbsp;&nbsp;(기존에 Python을 따로 설치해 둔 경우 두 번째 경로가 함께 나올 수 있으나 대부분은 첫 번째 경로만 표시됩니다. 어느 쪽을 선택해도 결과에 큰 지장은 없습니다.)
<br>&nbsp;&nbsp;&nbsp;&nbsp;10. `인수 추가` 항목에 `"C:\Users\~ alarm.py를 놓은 폴더 경로 ~\alarm.py"` 형식으로 따옴표를 포함해 입력하여 주십시오.
<br>&nbsp;&nbsp;&nbsp;&nbsp;11. `시작 위치` 항목에 `C:\Users\~ alarm.py를 놓은 폴더 경로 ~` 형식으로 입력하여 주십시오. (주의: 시작 위치에는 따옴표를 넣지 않습니다.)

&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/peropero1111/steam_discount_alarm/blob/main/img/2026-06-06%20222643.png" width="450" height="450"/>
<br>
<br>

> [!NOTE]
> 추가 (2026-06-08): 간혹 노트북에서 작동하지 않을 경우 설정 메뉴로 가셔서 "컴퓨터가 AC 전원으로 실행 중인 경우에만 작업 시작"과 "컴퓨터가 배터리 전원으로 전환되면 중지"를 모두 체크 해제하여 주십시오.

&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/peropero1111/steam_discount_alarm/blob/main/img/2026-06-08%20122117.png" width="450" height="450"/>
<br>
<br>

---

## 만든 이유

관심 있는 게임의 할인 시기를 놓치지 않으려고 매번 상점 페이지를 직접 열어 확인하는 일이 번거로웠습니다. 이 과정을 자동화로 줄이고 외부 API 연동부터 OS 스케줄러를 이용한 백그라운드 배포까지 직접 완성해 보려고 제작했습니다.

1. 반복 확인의 비효율 해소: PC를 켤 때마다 관심 게임이나 번들의 할인 여부를 수동으로 조회하지 않고 하루에 한 번 자동으로 상태를 점검해 즉시 팝업으로 알려주는 개인용 도구가 필요했습니다.
2. 설치 부담 없는 실행 환경과 자동화 경험: 별도 라이브러리 설치 없이 표준 라이브러리만으로 동작하는 스크립트를 만들고 Windows 작업 스케줄러와 `pythonw`를 연동해 실제 데스크톱 환경에서 안정적으로 돌아가는 유틸리티를 구현하고자 했습니다.

---

## 만들면서 배운 점

### 1. 표준 라이브러리로 구현한 경량 API 연동과 URL 파싱
* `requests` 같은 외부 패키지 대신 Python 표준 라이브러리(`urllib.request`, `urllib.parse`, `json`, `re`, `tkinter`, `pathlib`)만으로 HTTP 요청, JSON 파싱, 팝업 UI, 파일 입출력을 모두 구현해 의존성이 없는 배포 구조를 익혔습니다.
* 사용자가 게임(`/app/`), 번들(`/bundle/`), 패키지(`/sub/`) 주소를 그대로 입력해도 정규식으로 ID를 추출하고 직접 `appid`, `bundleid`, `packageid` 키를 넣은 경우도 처리하도록 `extract_store_item_id()`를 만들었습니다.

### 2. 오류 유형별 재시도 전략과 방어적 할인 판정
* `fetch_store_item()`에서 `URLError`(일시적 네트워크 장애)와 `HTTPError`(응답 코드 오류)를 구분해 네트워크 오류는 최대 3회(10초 간격, 타임아웃 15초) 재시도하고 HTTP 오류는 즉시 예외로 전달하도록 처리했습니다.
* 할인 여부 판정(`is_on_sale()`)도 단일 필드에만 의존하지 않고 `discount_pct`, `user_discount_pct`, `active_discounts`, `user_active_discounts`와 `original_price_in_cents`·`final_price_in_cents` 비교까지 다각도로 확인했습니다. 구매 옵션은 `best_purchase_option`을 먼저 탐색한 뒤 `purchase_options[0]`으로 폴백하도록 구현했습니다.

### 3. 경로 안정성과 중복 실행 방지 및 로그 관리
* 작업 스케줄러에서 실행할 때 현재 작업 디렉터리와 상관없이 로그(`steam_sale_checker.log`)와 실행 기록(`last_run_date.txt`)을 항상 스크립트 위치에 저장하도록 `Path(__file__).resolve().parent`의 절대 경로를 썼습니다.
* 정상적으로 가격 확인 결과가 1건 이상 확보된 경우(`if sale_messages or normal_messages`)에만 `mark_ran_today()`를 호출하도록 구성했습니다. 부팅 직후 네트워크 미연결 등으로 모든 조회가 실패한 날은 당일 완료로 처리되지 않고 재시도할 수 있게 두었습니다.

### 4. OS 백그라운드 자동화와 전원 환경 예외 대응
* 검은 콘솔 창이 뜨지 않도록 `python.exe` 대신 `pythonw` 경로를 연결하고 부팅 직후 네트워크 초기화 시간을 확보하기 위해 로그온 후 30초 지연 실행 트리거를 적용했습니다.
* 노트북 환경에서 배터리 모드일 때 작업이 실행되지 않거나 중단되는 문제를 실제 사용 과정에서 확인하고 AC 전원 제한 옵션 해제 가이드를 문서에 반영했습니다.


---

## 비공식 프로젝트 및 상표 안내

`steam_discount_alarm`은 비공식 서드파티 오픈소스 프로젝트입니다.

이 프로젝트는 다음 회사 또는 단체와 제휴 관계에 있지 않으며 공식적인 승인, 후원, 라이선스 또는 보증을 받은 프로젝트가 아닙니다.

* Valve Corporation (Steam)

Steam, Valve 및 관련 명칭, 상표, 로고는 Valve Corporation 및/또는 각각의 권리자에게 귀속됩니다.

이 프로젝트에서 해당 명칭을 사용하는 것은 호환성과 사용 대상 서비스를 설명하기 위한 식별 목적으로만 사용됩니다. 자세한 제3자 서비스, 데이터 및 상표 안내는 저장소의 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 파일을 참고해 주십시오.

---

## 면책조항

이 소프트웨어는 어떠한 종류의 명시적 또는 묵시적 보증 없이 **"있는 그대로(AS IS)"** 제공됩니다.

이 프로그램은 Steam에서 제공되는 게임 가격 및 할인 정보를 확인하여 사용자에게 알리는 보조 도구입니다.

프로젝트 작성자는 다음 사항을 보장하지 않습니다.

* Steam에서 제공되는 가격 또는 할인 정보가 항상 정확하거나 최신인 것
* 모든 지역, 통화, 번들 및 프로모션의 가격이 정확하게 처리되는 것
* Steam의 API 또는 기타 서비스가 항상 사용 가능한 것
* 할인 알림이 항상 성공적으로 표시되는 것

Steam의 가격, 할인율 및 구매 가능 여부는 지역, 계정 상태, 세금, 프로모션 및 게시자의 결정 등에 따라 달라질 수 있습니다.

게임을 구매하기 전에는 반드시 Steam의 공식 상점 페이지에서 실제 가격, 할인 조건 및 구매 가능 여부를 직접 확인하는 것을 권장합니다.

이 소프트웨어의 사용 또는 사용 불가능으로 인해 발생하는 손해에 대한 책임은 저장소의 [`LICENSE`](LICENSE)에 규정된 범위 내에서 제한됩니다.
