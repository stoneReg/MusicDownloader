# HTTP API 接口参考

默认服务地址：`http://<host>:8899`（可通过 [MainServer.py](../MainServer.py) 的 `--port` 修改）。

统一约定：多数接口返回 JSON，业务成功时常含 `"code": 200`；具体错误码因接口而异。

---

## 系统

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/` | 302/重定向至 `/index.html` |
| GET | `/status` | `{ "code": 200 }` |
| GET | `/getConfig` | `{ num, folder, lyric }` 线程数、下载目录、是否保存歌词 |
| POST | `/config` | Body: `{ num, folder, lyric }` 更新配置并写 `config.cfg` |
| POST | `/download` | Body: `{ music, config }` 异步下载单曲 |

---

## QQ 音乐

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/qq/search/<searchKey>/<page>/<size>` | 关键词搜索或高级指令 |

**高级 searchKey 格式**（冒号分隔）：

| 前缀 | 含义 | 示例 |
|------|------|------|
| `p` | 歌单 ID | `p:123456` |
| `b` | 专辑 ID | `b:789` |
| `id` | 单曲 mid | `id:003xxx` |
| `t` | 排行榜 ID | `t:4` |

**响应示例结构**：

```json
{
  "code": 200,
  "list": [ /* formatList 后的条目 */ ],
  "page": { /* 分页信息 */ }
}
```

---

## 网易云（搜索 + 账号/云盘）

### 搜索

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/wyy/search/<searchKey>/<page>/<size>` | 曲库搜索，`offset=(page-1)*size` |

### 账号与云盘（前缀 `/es`）

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/es/qrLogin` | 获取登录二维码 `{ url, b64, uniKey }` |
| GET | `/es/checkLoginState/<unikey>` | 轮询扫码状态，含 `cookie` |
| GET | `/es/initAnonimous` | 匿名登录 |
| POST | `/es/setCookie` | Body: `{ cookie }` 设置会话 |
| GET | `/es/getUserInfo` | 当前用户信息 |
| GET | `/es/getUserPlaylist/<userid>` | 用户歌单列表 |
| GET | `/es/getMusicListByPlaylistID/<id>/<page>/<size>` | 歌单内歌曲 |
| GET | `/es/getCloud` | 云盘音乐列表 |
| POST | `/es/bindSid2Asid` | Body: `{ uid, sid, asid }` 云盘曲库匹配 |
| GET | `/es/esLogout` | 退出登录 |

---

## 酷我 / 咪咕 / MyFreeMP3

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/kw/search/<searchKey>/<page>/<size>/<rid>/<encId>` | 酷我搜索（后两段可为空） |
| GET | `/kw/search/getToken` | `{ code, token }` |
| GET | `/mg/search/<searchKey>/<page>/<size>` | 咪咕搜索；支持 `b:<albumId>` |
| POST | `/myfreemp3/search` | Body 由前端构造（含 token、text、page 等） |

---

## 本地文件

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/files/getAllFileList` | `{ list: [], locate, threadNumber, page }`（列表暂未实现扫描） |

---

## WebSocket（Flask-SocketIO）

Namespace：`/qiuchenly`

| 事件 | 方向 | 说明 |
|------|------|------|
| `connect` / `disconnect` | 客户端 ↔ 服务端 | 连接日志 |
| `my_event` | 客户端 → 服务端 | 回显 `my_response` |

> 注意：当前 [App.py](../flaskSystem/App.py) 的 `Start()` 仅执行 `app.run()`，SocketIO 服务未作为默认启动路径，见 [02-系统架构.md](./02-系统架构.md)。

---

## 前端调用映射

完整封装见 [WebSourceCode/src/utils/Http.ts](../WebSourceCode/src/utils/Http.ts) 的 `Api` 对象；搜索入口为 `Api.searchMusic(key, page, type, size)`，其中 `type` 与平台值一致（`qq`、`wyy`、`kw`、`mg` 等）。
