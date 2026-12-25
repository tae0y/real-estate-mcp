# Korea Real Estate MCP

[English](README.md) | [한국어](README-ko.md)

> [!IMPORTANT]
> **이 프로젝트는 핵심 로직을 비공개로 둔 원격 서비스로 전환 중입니다(2026-12).**
>
> - 설치형 오픈소스 버전은 [`archived/`](archived/)에 동결했습니다(MIT). 지금도 동작합니다. 이 README와 `docs/`의 명령을 저장소 루트 대신 `archived/` 디렉터리 기준으로 실행하세요(예: `archived/src/real_estate/mcp_server/server.py`, `archived/docker/docker-compose.yml`). 새 기능은 추가하지 않습니다.
> - 새 도구와 서버는 비공개 저장소에서 아파트 매매 실거래가 조회부터 하나씩 다시 만들고 있습니다.
> - 이 저장소는 이슈 트래킹, 문서, 인프라(배포) 코드, 클로드 플러그인을 위해 공개로 유지합니다.
> - 원격 서비스가 준비되면 이 README에 연결 방법을 공개하고 초기 사용자를 모집합니다. 소스 재공개는 서비스가 커지면 다시 검토합니다.

국토교통부 실거래가 API를 Claude에 연결해, 소득·자산·은퇴 목표 기반으로 **지금 매수 / N년 뒤 매수 / 매수 안 함(투자 집중)** 시나리오를 수치로 비교할 수 있는 MCP 서버입니다.
아파트·오피스텔·빌라·단독주택·상업용 건물의 실거래가 조회와 재무 계산을 포함한 14개 이상의 도구를 제공합니다.

## Supported Tools

- [x] 아파트 매매 / 전월세 (`get_apartment_trades`, `get_apartment_rent`)
- [x] 오피스텔 매매 / 전월세 (`get_officetel_trades`, `get_officetel_rent`)
- [x] 빌라·연립다세대 매매 / 전월세 (`get_villa_trades`, `get_villa_rent`)
- [x] 단독·다가구 매매 / 전월세 (`get_single_house_trades`, `get_single_house_rent`)
- [x] 상업용 건물 매매 (`get_commercial_trade`)
- [x] 아파트 청약 공고 / 결과 (`get_apt_subscription_info`, `get_apt_subscription_results`)
- [x] 지역코드 조회 (`get_region_code`)

## Prerequisites

- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- [공공데이터포털 API 키](https://www.data.go.kr) — 아래 서비스를 신청하세요.
  - [국토교통부\_아파트 매매 실거래가 자료](https://www.data.go.kr/data/15126469/openapi.do)
  - [국토교통부\_아파트 전월세 자료](https://www.data.go.kr/data/15126474/openapi.do)
  - [국토교통부\_오피스텔 매매 신고 자료](https://www.data.go.kr/data/15126464/openapi.do)
  - [국토교통부\_오피스텔 전월세 자료](https://www.data.go.kr/data/15126475/openapi.do)
  - [국토교통부\_연립다세대 매매 실거래가 자료](https://www.data.go.kr/data/15126467/openapi.do)
  - [국토교통부\_연립다세대 전월세 실거래가 자료](https://www.data.go.kr/data/15126473/openapi.do)
  - [국토교통부\_단독/다가구 매매 실거래가 자료](https://www.data.go.kr/data/15126465/openapi.do)
  - [국토교통부\_단독/다가구 전월세 자료](https://www.data.go.kr/data/15126472/openapi.do)
  - [국토교통부\_상업업무용 부동산 매매 신고 자료](https://www.data.go.kr/data/15126463/openapi.do)
  - [한국부동산원_청약홈_APT 분양정보](https://www.data.go.kr/data/15101046/fileData.do)
  - [한국부동산원_청약홈 청약 신청·당첨자 정보 조회 서비스](https://www.data.go.kr/data/15110812/openapi.do)

> hwp, docx 포맷 API 명세서 처리 시 다음 문서를 참고하세요: [Common Utils Guide](docs/guide-common-utils.md)

## Quick Start: Claude Desktop (stdio)

가장 빠른 시작 방법입니다 — 서버가 Claude Desktop 하위 프로세스로 동작합니다.

1. 저장소를 클론하세요.

    ```bash
    git clone <repository_url>
    cd real-estate-mcp
    ```

1. Claude Desktop 설정 파일을 여세요.

    ```bash
    # macOS
    open "$HOME/Library/Application Support/Claude/claude_desktop_config.json"
    ```

    ```powershell
    # Windows
    notepad %APPDATA%\Claude\claude_desktop_config.json
    ```

1. `mcpServers`에 아래 항목을 추가하세요.

    ```json
    {
      "mcpServers": {
        "real-estate": {
          "command": "uv",
          "args": [
            "run",
            "--directory", "/path/to/real-estate-mcp",
            "python", "src/real_estate/mcp_server/server.py"
          ],
          "env": {
            "DATA_GO_KR_API_KEY": "your_api_key_here"
          }
        }
      }
    }
    ```

1. Claude Desktop을 재시작하세요. 도구 목록에 `real-estate` 서버가 표시되면 완료입니다.

1. 더 정확한 응답을 위해 Claude Desktop에서 **Project**를 생성하고, [resources/custom-instructions-ko.md](resources/custom-instructions-ko.md) 내용을 **Project Instructions** 탭에 붙여넣으세요.

## Connect with Other Clients

다른 클라이언트, 전송 방식, 서비스별 API 키 설정은 아래 문서를 참고하세요.

| 가이드 | 전송 방식 | 클라이언트 |
|--------|----------|-----------|
| [docs/setup-prerequisites.md](docs/setup-prerequisites.md) | — | 전체 공통 |
| [docs/setup-with-stdio.md](docs/setup-with-stdio.md) | stdio / 로컬 HTTP | Claude Desktop, Claude CLI, Codex CLI |
| [docs/setup-with-http.md](docs/setup-with-http.md) | HTTP (원격) | Claude (웹), Claude CLI, Codex CLI |
| [docs/setup-reverse-proxy.md](docs/setup-reverse-proxy.md) | — | 서버 사이드 프록시 설정 (Cloudflare Tunnel) |

## Contributors

이 프로젝트는 다음 기여자들의 도움으로 운영되고 있습니다. [[Contributing](https://github.com/tae0y/real-estate-mcp/blob/main/CONTRIBUTING.md)]

<a href="https://github.com/tae0y/real-estate-mcp/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=tae0y/real-estate-mcp" />
</a>

Made with [contrib.rocks](https://contrib.rocks).

## Support

이 프로젝트가 유용하셨다면 커피 한 잔 사주세요!

<a href="https://www.buymeacoffee.com/tae0y" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>
