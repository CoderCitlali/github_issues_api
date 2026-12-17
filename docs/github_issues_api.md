# GitHub REST API · Issues 接口文档

| 项目 | 内容 |
| --- | --- |
| 文档版本 | v1.0 |
| 更新日期 | 2026-12-17 |
| 服务名称 | GitHub REST API（Issues） |
| BASE_URL | `https://api.github.com` |
| API 版本 | `2026-03-10`（请求头 `X-GitHub-Api-Version`） |
| 鉴权方式 | `Authorization: Bearer <TOKEN>` |
| 面向读者 | 接口自动化测试（pytest + requests） |

> 本文档为 GitHub REST API Issues 资源的节选，覆盖 4 个核心接口：
> 创建 issue、issue 列表、issue 详情、更新 issue。
> 内容整理自官方文档 https://docs.github.com/en/rest/issues/issues （2026-03-10 版）。

---

## 目录

1. [概述](#1-概述)
2. [快速开始](#2-快速开始)
3. [通用约定](#3-通用约定)
4. [资源模型](#4-资源模型)
5. [接口详情](#5-接口详情)
6. [状态流转与业务规则](#6-状态流转与业务规则)
7. [错误响应](#7-错误响应)
8. [附录](#8-附录)

---

## 1. 概述

GitHub REST API 的 Issues 资源用于管理仓库中的 issue（以及 pull request，
GitHub 把 PR 也视为 issue）。

本文档覆盖的接口：

| 接口 | 方法与路径 | 鉴权 |
| --- | --- | --- |
| 创建 issue | `POST /repos/{owner}/{repo}/issues` | 必须 token（仓库 pull 权限） |
| issue 列表 | `GET /repos/{owner}/{repo}/issues` | token 可选（公开仓库） |
| issue 详情 | `GET /repos/{owner}/{repo}/issues/{issue_number}` | token 可选（公开仓库） |
| 更新 issue | `PATCH /repos/{owner}/{repo}/issues/{issue_number}` | 必须 token（owner/push/triage） |

---

## 2. 快速开始

### 2.1 准备 Token

1. GitHub → Settings → Developer settings → Personal access tokens。
2. 生成 token：
   - Classic：勾选 `repo`（私有仓库）或 `public_repo`（公开仓库）。
   - Fine-grained：授权目标仓库的 **Issues: Read and write**、**Metadata: Read**。
3. token 只显示一次，妥善保存；**不要提交到代码仓库**，通过环境变量注入，例如：

```powershell
$env:GITHUB_TOKEN = "ghp_xxxxxxxxxxxxxxxx"
```

### 2.2 调用示例

```bash
# 创建 issue
curl -i -X POST "https://api.github.com/repos/<owner>/<repo>/issues" \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  -H "X-GitHub-Api-Version: 2026-03-10" \
  -d '{"title": "test issue", "body": "hello"}'
```

```bash
# 列表（公开仓库可不带 token）
curl -i "https://api.github.com/repos/<owner>/<repo>/issues?state=all&per_page=10&page=1" \
  -H "Accept: application/vnd.github+json" \
  -H "X-GitHub-Api-Version: 2026-03-10"
```

---

## 3. 通用约定

### 3.1 请求头

| Header | 是否推荐 | 说明 |
| --- | --- | --- |
| `Authorization` | 写操作必须 | `Bearer <TOKEN>` |
| `Accept` | 推荐 | `application/vnd.github+json` |
| `X-GitHub-Api-Version` | 推荐 | `2026-03-10` |

### 3.2 鉴权与权限

- **读**：公开仓库的 `GET` 可以不携带 token；携带 token 可读私有仓库（有权限时）。
- **写**：`POST` / `PATCH` 必须携带有效 token，否则返回 `401`。
- **权限**：
  - 创建 issue：对仓库有 `pull` 权限即可。
  - 设置 `labels` / `assignees` / `milestone`：需要 `push` 权限；**无权限时这些字段被静默丢弃（不报错）**。
  - 更新 issue：issue owner、有 `push` 或 `triage` 权限的用户。
- **限流**：

| 身份 | 限额 |
| --- | --- |
| 未认证（按 IP） | 60 次 / 小时 |
| 认证（按 token） | 5000 次 / 小时 |

短时间内大量创建可能触发 **secondary rate limit**，返回 `403` 或 `429`。

### 3.3 分页

列表接口使用 `page` + `per_page` 分页参数：

| 参数 | 默认 | 上限/说明 |
| --- | --- | --- |
| `per_page` | `30` | 最大 `100` |
| `page` | `1` | 页码，从 1 开始 |

响应头 `Link` 返回翻页链接，例如：

```
Link: <https://api.github.com/repositories/123/issues?page=2>; rel="next",
      <https://api.github.com/repositories/123/issues?page=5>; rel="last"
```

### 3.4 媒体类型（可选）

通过 `Accept` 指定返回的 body 形式（默认 `raw`）：

| Accept | 效果 |
| --- | --- |
| `application/vnd.github.raw+json` | 返回原始 markdown（默认） |
| `application/vnd.github.text+json` | 额外返回 `body_text` |
| `application/vnd.github.html+json` | 额外返回 `body_html` |
| `application/vnd.github.full+json` | 同时返回 `body`、`body_text`、`body_html` |

### 3.5 通用 HTTP 状态码

| HTTP | 含义 |
| --- | --- |
| `200` | 成功 |
| `201` | 已创建 |
| `301` | 仓库或 issue 被转移（永久重定向） |
| `304` | 未修改（带 `If-None-Match` 且内容未变） |
| `400` | 请求错误 |
| `401` | 未认证或 token 无效 |
| `403` | 无权限 / 触发限流 |
| `404` | 资源不存在或无访问权限 |
| `410` | 仓库 Issues 已禁用 / issue 已被删除 |
| `422` | 参数校验失败 |
| `429` | 触发限流 |
| `503` | 服务不可用 |

---

## 4. 资源模型

### 4.1 Issue 对象

| 字段 | 类型 | 可空 | 说明 |
| --- | --- | --- | --- |
| `id` | integer (int64) | 否 | 全局唯一 ID（**不是**路径参数） |
| `node_id` | string | 否 | GraphQL 节点 ID |
| `number` | integer | 否 | **仓库内** issue 编号（路径参数用它） |
| `title` | string | 否 | 标题 |
| `body` | string | 是 | 正文 |
| `state` | string | 否 | `open` \| `closed` |
| `state_reason` | string | 是 | `completed` \| `not_planned` \| `reopened` \| `duplicate` \| `null` |
| `labels` | array | 否 | 标签对象数组（每项含 `name` 等） |
| `assignees` | array | 否 | 负责人（Simple User）数组 |
| `milestone` | object | 是 | 里程碑对象，无则 `null` |
| `user` | object | 是 | 创建者（Simple User） |
| `comments` | integer | 否 | 评论数 |
| `locked` | boolean | 否 | 是否锁定 |
| `html_url` | string | 否 | 网页地址 |
| `url` | string | 否 | API 地址 |
| `repository_url` | string | 否 | 所属仓库 API 地址 |
| `pull_request` | object | 是（仅 PR 有） | **存在该字段说明这条是 PR 不是纯 issue** |
| `created_at` | string (date-time) | 否 | 创建时间 |
| `updated_at` | string (date-time) | 否 | 更新时间 |
| `closed_at` | string (date-time) | 是 | 关闭时间（`open` 时为 `null`） |
| `closed_by` | object | 是 | 关闭人 |
| `author_association` | string | 否 | 作者与仓库关系，如 `OWNER`、`MEMBER`、`NONE` |

### 4.2 响应示例

```json
{
  "id": 1234567890,
  "node_id": "I_kwDOABCDEF",
  "url": "https://api.github.com/repos/octocat/Hello-World/issues/1347",
  "repository_url": "https://api.github.com/repos/octocat/Hello-World",
  "html_url": "https://github.com/octocat/Hello-World/issues/1347",
  "number": 1347,
  "state": "open",
  "state_reason": null,
  "title": "Found a bug",
  "body": "I'm having a problem with this.",
  "user": {
    "login": "octocat",
    "id": 1,
    "type": "User",
    "site_admin": false
  },
  "labels": [],
  "assignees": [],
  "milestone": null,
  "locked": false,
  "comments": 0,
  "closed_at": null,
  "created_at": "2026-12-17T08:00:00Z",
  "updated_at": "2026-12-17T08:00:00Z",
  "closed_by": null,
  "author_association": "OWNER"
}
```

---

## 5. 接口详情

### 5.1 创建 issue

**`POST /repos/{owner}/{repo}/issues`**

鉴权：必须 token（对仓库有 pull 权限）。

#### 路径参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `owner` | string | 是 | 仓库所属账号/组织（不区分大小写） |
| `repo` | string | 是 | 仓库名（不含 `.git`，不区分大小写） |

#### Body 参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `title` | string \| integer | **是** | issue 标题 |
| `body` | string | 否 | issue 正文（markdown） |
| `labels` | array\<string\> | 否 | 标签名数组（需 push 权限，否则静默丢弃） |
| `assignees` | array\<string\> | 否 | 指派人 login 数组（需 push 权限，否则静默丢弃） |
| `milestone` | integer \| null | 否 | milestone 的 `number`（需 push 权限，否则静默丢弃） |

#### 请求示例

```json
POST /repos/{owner}/{repo}/issues
Authorization: Bearer <TOKEN>

{
  "title": "Found a bug",
  "body": "I'm having a problem with this."
}
```

#### 响应

| 状态码 | 说明 |
| --- | --- |
| `201 Created` | 创建成功，返回 Issue 对象 |
| `400 Bad Request` | 请求格式错误 |
| `401 Unauthorized` | 未认证 / token 无效 |
| `403 Forbidden` | 无权限 / 触发限流 |
| `404 Not Found` | 仓库不存在或无访问权限 |
| `410 Gone` | 仓库已禁用 Issues |
| `422 Unprocessable Entity` | 校验失败（如缺少 `title`） |
| `503 Service Unavailable` | 服务不可用 |

#### 注意事项

- 缺 `title` → `422 Validation Failed`，`errors` 里给出字段级原因。
- 创建成功会触发通知，频繁调用可能触发 secondary rate limit。
- 返回的 `number` 是仓库内编号，后续查详情/更新都用它。

---

### 5.2 issue 列表

**`GET /repos/{owner}/{repo}/issues`**

鉴权：token 可选（公开仓库）。

#### 路径参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `owner` | string | 是 | 仓库所属账号/组织 |
| `repo` | string | 是 | 仓库名 |

#### Query 参数

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `state` | string | `open` | `open` \| `closed` \| `all` |
| `labels` | string | — | 逗号分隔标签名，如 `bug,ui` |
| `assignee` | string | — | 指派人 login；`none` 表示无指派人，`*` 表示任意指派人 |
| `creator` | string | — | 创建者 login |
| `mentioned` | string | — | 被提及的用户 login |
| `milestone` | string | — | milestone 的 `number`；`*` 任意，`none` 无 |
| `sort` | string | `created` | `created` \| `updated` \| `comments` |
| `direction` | string | `desc` | `asc` \| `desc` |
| `since` | string | — | ISO 8601 时间，如 `2026-12-01T00:00:00Z`，只返回此后更新的 |
| `per_page` | integer | `30` | 每页条数，最大 `100` |
| `page` | integer | `1` | 页码 |

#### 请求示例

```
GET /repos/{owner}/{repo}/issues?state=all&sort=created&direction=desc&per_page=10&page=1
```

#### 响应

| 状态码 | 说明 |
| --- | --- |
| `200 OK` | 返回 **Issue 对象数组** |
| `301 Moved Permanently` | 仓库已转移 |
| `404 Not Found` | 仓库不存在或无访问权限 |
| `422 Unprocessable Entity` | 参数校验失败 / 触发防滥用 |

#### 注意事项

- 默认 `state=open`，只返回未关闭的 issue。
- **结果中可能包含 pull request**：带 `pull_request` 字段的项是 PR，不是纯 issue。
- 响应是**数组**，没有 `total`；总数看分页 `Link` 头或另外的分页机制。
- 翻页使用响应头 `Link` 的 `rel="next"`。

---

### 5.3 issue 详情

**`GET /repos/{owner}/{repo}/issues/{issue_number}`**

鉴权：token 可选（公开仓库）。

#### 路径参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `owner` | string | 是 | 仓库所属账号/组织 |
| `repo` | string | 是 | 仓库名 |
| `issue_number` | integer | 是 | issue 的 `number`（仓库内编号，不是 `id`） |

#### 请求示例

```
GET /repos/{owner}/{repo}/issues/1347
```

#### 响应

| 状态码 | 说明 |
| --- | --- |
| `200 OK` | 返回 Issue 对象 |
| `301 Moved Permanently` | issue 被转移到其他仓库 |
| `304 Not Modified` | 带 `If-None-Match` 且内容未变 |
| `404 Not Found` | issue 不存在，或无权访问 |
| `410 Gone` | issue 已删除 |

#### 注意事项

- 路径参数是 `number`，不是全局 `id`。
- 支持 `If-None-Match: "<etag>"` 条件请求，未变化返回 `304`（无 body）。

---

### 5.4 更新 issue

**`PATCH /repos/{owner}/{repo}/issues/{issue_number}`**

鉴权：必须 token；需要 issue owner / push / triage 权限。

#### 路径参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `owner` | string | 是 | 仓库所属账号/组织 |
| `repo` | string | 是 | 仓库名 |
| `issue_number` | integer | 是 | issue 的 `number` |

#### Body 参数（只传需要修改的字段）

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `title` | string \| integer \| null | 否 | 新标题 |
| `body` | string \| null | 否 | 新正文；可传 `null` 清空 |
| `state` | string | 否 | `open`（重开）\| `closed`（关闭） |
| `state_reason` | string \| null | 否 | `completed` \| `not_planned` \| `reopened` \| `duplicate`；仅 `state` 变化时生效 |
| `labels` | array\<string\> | 否 | 替换标签集合；传 `[]` 清空 |
| `assignees` | array\<string\> | 否 | 替换指派人集合；传 `[]` 清空 |
| `milestone` | integer \| null | 否 | milestone 的 `number`；`null` 移除 |

#### 请求示例

```json
PATCH /repos/{owner}/{repo}/issues/1347
Authorization: Bearer <TOKEN>

{ "state": "closed", "state_reason": "completed" }
```

#### 响应

| 状态码 | 说明 |
| --- | --- |
| `200 OK` | 更新成功，返回 Issue 对象 |
| `301 Moved Permanently` | issue 被转移 |
| `403 Forbidden` | 无权限 / 限流 |
| `404 Not Found` | issue 不存在或无权限 |
| `410 Gone` | issue 已删除 |
| `422 Unprocessable Entity` | 参数校验失败 |
| `503 Service Unavailable` | 服务不可用 |

#### 注意事项

- `labels` / `assignees` 是**整体替换**（不是追加）；传 `[]` 会清空。
- 关闭：`state=closed`（可带 `state_reason=completed|not_planned`）。
- 重开：`state=open`（`state_reason` 可带 `reopened`）。
- 没有相应权限时 `labels` / `assignees` / `milestone` 会被静默丢弃，不报错。

---

## 6. 状态流转与业务规则

### 6.1 状态流转

```
           PATCH state=closed
  open ───────────────────────────▶ closed
       ◀───────────────────────────
           PATCH state=open
```

| 状态 | 取值 | 说明 |
| --- | --- | --- |
| `state` | `open` / `closed` | issue 开启 / 关闭 |
| `state_reason` | `completed` / `not_planned` / `reopened` / `duplicate` / `null` | 关闭/重开原因；只在 `state` 变化时生效 |

### 6.2 业务约束

1. 创建 issue 时 `title` 必填；缺失 → `422`。
2. `issue_number` 不存在 → `404`；已删除 → `410`；仓库被转移 → `301`。
3. 列表默认 `state=open`；`state=all` 才包含已关闭。
4. 列表结果中可能混入 PR：通过是否存在 `pull_request` 字段区分。
5. 分页：`per_page` 默认 30、最大 100；`page` 从 1 开始；下一页看响应头 `Link`。
6. 鉴权：写操作无 token → `401`；权限不足 → `403`；静默丢弃无权限字段（不报错）。
7. 限流：无 token 60 次/小时/IP；有 token 5000 次/小时；超限 `403` / `429`。
8. 仓库禁用 Issues 时创建 → `410`。
9. REST API **没有删除 issue 的接口**，只能 `PATCH state=closed`；测试请使用专用仓库。

---

## 7. 错误响应

错误响应为 JSON，包含 `message`、`documentation_url`、`status`，校验失败时包含 `errors` 数组。

### 7.1 401 未认证

```json
{
  "message": "Requires authentication",
  "documentation_url": "https://docs.github.com/rest",
  "status": "401"
}
```

### 7.2 404 资源不存在

```json
{
  "message": "Not Found",
  "documentation_url": "https://docs.github.com/rest",
  "status": "404"
}
```

### 7.3 422 校验失败

```json
{
  "message": "Validation Failed",
  "errors": [
    {
      "resource": "Issue",
      "field": "title",
      "code": "missing_field"
    }
  ],
  "documentation_url": "https://docs.github.com/rest/issues/issues#create-an-issue",
  "status": "422"
}
```

---

## 8. 附录

### 8.1 完整字段定义来源

完整字段（含 `reactions`、`sub_issues_summary`、`issue_field_values` 等）以官方接口文档为准：

- Issues 接口：https://docs.github.com/en/rest/issues/issues
- 鉴权说明：https://docs.github.com/en/rest/authentication/authenticating-to-the-rest-api

### 8.2 变更记录

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| v1.0 | 2026-12-17 | 初版：Issues 创建/列表/详情/更新 4 个接口 |
