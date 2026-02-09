## 总结

OpenClaw 支持**多智能体协作**，默认为单智能体模式（`main`），但可配置多个隔离的智能体，并通过广播组、子智能体和 agent 间通信实现协作。

**File:** docs/zh-CN/concepts/multi-agent.md (L49-57)
```markdown
### 单智能体模式（默认）

如果你什么都不做，OpenClaw 运行单个智能体：

- `agentId` 默认为 **`main`**。
- 会话键为 `agent:main:<mainKey>`。
- 工作区默认为 `~/.openclaw/workspace`（或当设置了 `OPENCLAW_PROFILE` 时为 `~/.openclaw/workspace-<profile>`）。
- 状态默认为 `~/.openclaw/agents/main/agent`。
```

## 协作机制

### 1. 多智能体路由（基础隔离）
每个智能体拥有独立的工作区、认证配置和会话存储，通过 `bindings` 将不同渠道/账户/对端路由到不同智能体 。路由规则按优先级匹配：精确对端 > guild/team > 账户 > 渠道 > 默认 。

**File:** docs/zh-CN/concepts/multi-agent.md (L84-116)

##### 一个 WhatsApp 号码，多个人（私信分割）

你可以将**不同的 WhatsApp 私信**路由到不同的智能体，同时保持**一个 WhatsApp 账户**。使用 `peer.kind: "dm"` 匹配发送者 E.164（如 `+15551234567`）。回复仍然来自同一个 WhatsApp 号码（无每智能体发送者身份）。

重要细节：直接聊天折叠到智能体的**主会话键**，因此真正的隔离需要**每人一个智能体**。

示例：

```json
{
  agents: {
    list: [
      { id: "alex", workspace: "~/.openclaw/workspace-alex" },
      { id: "mia", workspace: "~/.openclaw/workspace-mia" },
    ],
  },
  bindings: [
    { agentId: "alex", match: { channel: "whatsapp", peer: { kind: "dm", id: "+15551230001" } } },
    { agentId: "mia", match: { channel: "whatsapp", peer: { kind: "dm", id: "+15551230002" } } },
  ],
  channels: {
    whatsapp: {
      dmPolicy: "allowlist",
      allowFrom: ["+15551230001", "+15551230002"],
    },
  },
}
```

注意事项：

- 私信访问控制是**每 WhatsApp 账户全局的**（配对/允许列表），而不是每智能体。
- 对于共享群组，将群组绑定到一个智能体或使用 [广播群组](/broadcast-groups)。

**File:** docs/zh-CN/concepts/channel-routing.md (L47-56)

##### 路由规则（如何选择智能体）

路由为每条入站消息选择**一个智能体**：

1. **精确对端匹配**（`bindings` 中的 `peer.kind` + `peer.id`）。
2. **Guild 匹配**（Discord）通过 `guildId`。
3. **Team 匹配**（Slack）通过 `teamId`。
4. **账户匹配**（渠道上的 `accountId`）。
5. **渠道匹配**（该渠道上的任意账户）。
6. **默认智能体**（`agents.list[].default`，否则取列表第一项，兜底为 `main`）。


### 2. 广播组（并行/顺序处理）
对同一消息触发多个智能体：
- **并行**（默认）：所有智能体同时处理 
- **顺序**：按数组顺序依次处理 
配置示例：
```json
{
  "broadcast": {
    "strategy": "parallel",
    "120363403215116621@g.us": ["alfred", "baerbel"]
  }
}
``` 

##### 广播组（运行多个智能体）

广播组允许你为同一对端运行**多个智能体**，**在 OpenClaw 正常回复时**触发（例如：在 WhatsApp 群组中，经过提及/激活门控之后）。

配置：

```json5
{
  broadcast: {
    strategy: "parallel",
    "120363403215116621@g.us": ["alfred", "baerbel"],
    "+15555550123": ["support", "logger"],
  },
}
```


### 3. 子智能体（任务并行化）
主智能体可生成后台子智能体，运行在独立会话中，完成后返回结果到原聊天。用于：
- 长任务不阻塞主对话
- 隔离执行（可选沙箱）
- 防止嵌套派生
- 智能体按顺序处理（后一个等待前一个完成）

### 4. Agent 间通信
通过 `sessions_send` 等工具实现跨智能体消息传递，需显式启用策略 。配置：
```json
{
  "tools": {
    "agentToAgent": {
      "enabled": true,
      "allow": ["home", "work"]
    }
  }
}
```

## 典型场景

- **专业化团队**：代码审查、文档生成、安全审计等不同智能体并行处理  
- **多语言支持**：不同语言智能体各自响应 
- **单号多人**：同一 WhatsApp 号码，不同 DM 路由到不同智能体 

## Notes
- **广播组中智能体默认看不到彼此的响应**
- **子智能体默认不继承会话工具，防止误用**
- **Agent 间通信需要双方都在允许列表中**


**File:** docs/zh-CN/concepts/multi-agent.md (L21-26)
```markdown
一个**智能体**是一个完全独立作用域的大脑，拥有自己的：

- **工作区**（文件、AGENTS.md/SOUL.md/USER.md、本地笔记、人设规则）。
- **状态目录**（`agentDir`）用于认证配置文件、模型注册表和每智能体配置。
- **会话存储**（聊天历史 + 路由状态）位于 `~/.openclaw/agents/<agentId>/sessions` 下。

```






```


