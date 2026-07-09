# Cafe24 MCP 연동 가이드

Claude Desktop에서 Cafe24 MCP 서버를 사용하기 위한 설정 가이드입니다.

## 설정 파일 위치

* macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
* Windows: `%APPDATA%\Claude\claude_desktop_config.json`

## MCP 설정 예시

```json
{
  "mcpServers": {
    "cafe24-mall-mcp-sample": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://sample.cafe24api.com/api/mcp"
      ]
    },
    "cafe24-catalog-mcp": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://mcp-catalog.cafe24.com/api/mcp"
      ]
    }
  }
}
```

위 설정을 `claude_desktop_config.json` 파일에 추가한 뒤 Claude Desktop을 재시작하면 MCP 연동이 활성화됩니다.
