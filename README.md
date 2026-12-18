# JOONS 3.0 · joons-devkit

Rust workspace · MIT · Developer + Release · 261218

## 두 모듈을 한 MCP로 쓰기

신뢰하는 패키지를 비공개 쓰기 권한의 폴더에 풀고 공개 릴리스에 적힌 receipt.json SHA-256과 대조한다. 최초 실행 파일은 먼저 패키지 전체의 SHA-256을 외부에서 확인한다. 관리자가 지정한 전용 설치 폴더를 사용한다. 동일한 사용자 권한을 가진 공격자에 대한 보호나 서명을 제공하지 않는다.

    ./joons-release verify . --receipt <receipt-sha256>
    ./joons-release apply . /absolute/kit-root --confirm <receipt-sha256>

Windows에서는 .exe를 사용한다. 출력의 mcpServers.joons3 항목만 클라이언트에 추가한다. 최초 실행한 joons-release는 고정 경로에 보존한다. 직접 실행은 패키지의 joons-release serve, 버전 전환은 고정 실행 파일의 start /absolute/kit-root를 쓴다. 재접속 시 current.json이 적용된다. 기존 세션은 자동 교체되지 않는다.

| 도구 | 역할 |
|---|---|
| developer.info | 예제와 플랫폼 확인 |
| developer.check | 동봉한 예제의 실제 MCP 계약 검사 |
| release.info | 실행 중인 커밋 확인 |
| release.verify | 로컬 영수증과 세 실행 파일 대조 |

모두 읽기 전용이다. 쓰기는 신뢰하는 운영자가 CLI에서 실행한다. release.verify는 자체 일관성을 확인한다. 출처 확인에는 별도로 전달받은 영수증 해시가 필요하다.

## 합격본 만들기

저장소 최상위에서 실행한다. Cargo.lock, Git과 Rust 2024 지원 툴체인이 필요하다. 신뢰하지 않는 PR은 인증 정보 없는 격리 환경에서 먼저 검토한다.

    cargo build --release --locked --workspace
    ./target/release/joons-release ci

ci는 깨끗한 커밋을 새 임시 폴더에 복제해 현재 OS에서 빌드한다. cargo test와 실제 MCP 호출을 완료하면 dist 아래에 같은 바이너리와 receipt.json을 남긴다. 마지막 JSON의 dir과 receipt를 기록한다. 동일 경로에 덮어쓰지 않는다. Windows와 Linux는 커밋이 같아도 파일 해시는 다르다. 소스 ZIP만 받은 경우 git clone으로 다시 받아야 ci를 쓸 수 있다.

관리자 전용 publish DIR --confirm COMMIT --receipt HASH는 Betterleaks와 GitHub CLI가 필요하다. 원본 저장소의 main만 일반 푸시하고 원격 SHA를 대조한다. 공개 전 이력과 라이선스를 검토한다. GitHub Actions는 사용하지 않는다. 배포할 때 별도로 gh release create TAG ARCHIVE --target COMMIT을 사용한다. 태그와 원격 커밋, 내려받은 압축 파일 및 내부 영수증 해시를 대조한다. 운영망 정보와 개인 설정은 저장소에 넣지 않는다.

## 순차 전환

각 호스트에 해당 OS의 동일 패키지를 복사한다. apply는 전용 폴더를 잠그고 해시별 슬롯을 검사한다. 전환 전후 도구 네 개를 실제로 호출한다. 전환 후 호출 실패 시 기존 포인터를 복구하고 재검사한다. 최초 설치라면 포인터를 없앤다. history.jsonl에 기록한다. 수동 복구는 이전 폴더와 그 해시로 apply를 다시 실행한다. 이전 슬롯은 자동 삭제하지 않는다.

한 호스트씩 적용하고 클라이언트 재접속 후 release.info의 커밋, developer.check의 ok, release.verify의 receipt를 대조한다. 실패하면 다음 호스트로 넘어가지 않는다. 전원이 꺼진 대상은 보류한다. stdio 검사와 개별 AI의 호출 기록을 구분한다. 호스트 설치와 외부 클라이언트 동작 사이의 실패는 운영자가 수동 복구한다.

## JOONS 3.0 · JOONS Developer 261218

이 모듈의 개발일과 MCP 판본은 261218(2026-12-18)이다. Rust 프로그램은 공식 rmcp SDK를 통해 stdio MCP 서버와 클라이언트로 동작한다. 운영 설정, 토큰, 실제 노트는 필요 없다.

## 패키지에서 바로 실행

신뢰하는 배포본을 쓰기 권한이 제한된 폴더에 푼다. example과 joons-developer를 같은 디렉터리에 유지한다. Windows PowerShell에서는 ./joons-developer 대신 .\joons-developer.exe 를 사용한다.

    ./joons-developer doctor
    ./joons-developer check
    ./joons-developer book
    ./joons-developer serve

doctor는 판본과 플랫폼, 동봉 예제 파일의 존재를 알려준다. check는 예제 프로세스를 시작하고 도구 목록, 입력 스키마, 읽기 전용 힌트, sample.read({"key":"demo"})의 구조화 결과를 비교한다. 성공은 ok=true, code=OK, 종료 코드 0이다. 실패는 코드 1, 인수 오류는 2다. 결과 JSON은 표준 출력에 쓴다. 예제 데이터는 바이너리에 고정했다.

serve는 MCP 호스트용이다. 호스트에서 프로그램의 절대 경로와 인수 ["serve"]를 지정한다. 표준 입력에서 초기화 요청을 기다린다. developer.info와 developer.check만 제공하며 두 도구 모두 인수가 없다. 호스트는 임의 명령이나 실행 경로를 입력할 수 없다.

book은 JOONS 3.0 개발판에서 읽을 수 있는 메뉴 JSON 배열을 출력한다. 로컬 설치 절대경로가 포함되므로 외부 공유 자료에 넣지 않는다. 기존 메뉴 파일을 덮어쓰지 않는다. 시험용 배열 옆에 빈 sample 폴더를 두고 JOONS 3.0 개발판에 배열 경로를 넘긴다. menu.list와 menu.get에서 developer.check를 찾고 menu.call에 {"id":"developer.check","arguments":{}}를 전달한다. exit_code와 stdout 안의 ok를 함께 본다. 패키지를 이동하면 book을 다시 출력한다. 운영 등록과 HTTP·인증 연동은 범위 밖이다.

## 새 예제와 반복 개발

소스 묶음에는 cargo-generate 템플릿과 생성된 example이 모두 있다. 기존 예제는 Rust와 Cargo만으로 빌드할 수 있다.

    cargo build --release --workspace --locked
    ./target/release/joons-developer check

just는 선택 사항이다. just build, just doctor, just check, just book, just inspect, just package를 지원한다. just inspect는 PATH의 공식 mcp-inspector CLI가 필요하다. just package는 현재 OS용으로 빌드한 두 파일과 안내문을 시스템 tar로 묶는다. 배포나 업로드는 하지 않는다. mise.toml은 개발 환경 버전 참고용이며 설치나 전역 변경을 자동으로 수행하지 않는다.

새 프로젝트를 만들 때 cargo-generate가 필요하다. 쓰기 가능한 부모 디렉터리에서 기존 이름과 충돌하지 않는 이름을 고른다. 아래 명령은 소스 루트에서 실행한다.

    just new hello-module
    cargo build --release --manifest-path ../hello-module/Cargo.toml
    ./target/release/joons-developer check --server ../hello-module/target/release/hello-module --contract ../hello-module/contract.json

Windows 실행 파일에는 .exe를 붙인다. just 없이도 cargo generate --path template --name hello-module --vcs none --silent --destination ../ 를 쓸 수 있다. 템플릿을 변경했다면 새 폴더에서 생성한 예제를 확인한다. 기본 check는 내장된 contract.json을 사용한다. 파일을 직접 바꿀 때는 --contract 경로를 넘겨야 한다.

## 경계와 진단

CLI --server는 개발자가 신뢰한 무인수 로컬 실행 파일에만 사용한다. 실제 OS 사용자 권한으로 실행하며 샌드박스가 아니다. readOnlyHint는 서버가 선언한 값이다. 입력 스키마와 기대 structuredContent는 JSON 전체를 비교한다. 선택 인수 추가, 설명·스키마 변경도 차이로 보고할 수 있다. 숫자나 시각이 변하는 결과의 부분 일치, 일반 텍스트 응답, 원격 HTTP 검사에는 쓰지 않는다.

- SERVER_MISSING / SPAWN_FAILED / INITIALIZE_FAILED / LIST_FAILED — 경로, 실행 의존성, stdio 초기화, 목록을 순서대로 확인한다.
- CONTRACT_MISSING / INVALID_CONTRACT — JSON 파일과 필수 필드를 확인한다.
- TOOL_MISSING / READ_ONLY_HINT_REQUIRED / SCHEMA_CHANGED — 목록에서 도구명·읽기 선언·인수를 확인한다. 변경을 자동 승인하지 않는다.
- CALL_FAILED / TOOL_ERROR / RESULT_CHANGED — 전송 실패, 도구가 반환한 오류, 기대값 불일치를 구분한다.
- TIMEOUT — 기본 15초다. 상위 JOONS 개발판의 제한이 더 짧으면 상위 오류가 먼저 발생한다.

