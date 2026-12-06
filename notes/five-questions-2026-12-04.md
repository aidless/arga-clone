# arga-clone 五问审计（2026-12-04）

审计口径：题面来自 `python3 scripts/five_questions.py prompt --project arga-clone`；本文件每条都带
采纳/不采纳、理由、跑过的命令、输出原文与 path:line。无实测的地方写「做不到，因为…」。

基线事实（本机实测，供后面各节复用）：

```
$ nice -n 10 timeout 600 python3 -m pytest -x -q     # exit 0，全绿
$ python3 -m pytest -o addopts= -q | tail -1
803 passed in 51.69s
$ python3 scripts/check_readme.py
{"twins": 11, "routes": 281, "scenarios": 85, "gold": 84, "tests": 803, "layers": 12}
README 数字全部可复算。                                 # exit 0，11.2s
$ python3 scripts/verify_solvable.py | tail -2
gold 覆盖 84/84 道；未覆盖 0 道（这些题由真模型 PASS 记录背书）
```

规模：`argaclone/` 11,019 行、`tests/` 8,336 行、tracked 239 文件；`build/` 7,809 行未被 git 跟踪
（`git ls-files build | wc -l` = 0）。

## Q1 性能×100

**结论：函数级 100× 不现实，但写路径有真实的「O(世界大小)→O(1)」改造空间，采纳（设计层，本轮未改）。**

基线（进程内直调 `app.gateway.handle`，跳过 socket，`/tmp/bench_arga.py`）：

```
GET /v1/customers x3000: 0.248s  12082 req/s
POST /v1/customers x300: 0.072s   4148 req/s status=200
```

cProfile（`/tmp/prof_arga.py`，1000 次 GET）：

```
0.525s  argaclone/gateway.py:128(handle)
0.187s  argaclone/gateway.py:38(resolve)
0.111s  argaclone/twins/base.py:156(dispatch)
0.089s  urllib parse_qs
0.033s  argaclone/store.py:199(get)
0.023s  argaclone/gateway.py:264(_fingerprint)
```

拆掉指纹/解析并没有收益（`/tmp/opt_arga.py`）：

```
baseline 0.287s/3000 = 10457 req/s
GET 不算 sha256 0.293s（反而略慢，属噪声）
urlparse+parse_qs x3000 = 13.6ms；sha256 x3000 = 2.9ms
```

→ 时间摊在每个请求固定的 Python 对象/字典/JSON 开销上，单进程 CPython 没有 100× 余量；
**不采纳**「整个服务快 100×」（理由：实测热路径无单点大头，且同机异步/多进程只改吞吐不改单请求成本；
要 100× 只能换运行时，超出「几行明显 bug」范围）。

真瓶颈在写路径，实测（`/tmp/scale2.py`，同一 App 内累加 customers 后测最后一次 POST）：

```
state customers=50:  last POST 4.56 ms, file=20386 B
state customers=200: last POST 8.35 ms, file=76720 B
state customers=800: last POST 31.17 ms, file=302842 B
```

每次写都把整份 run 快照重写：`argaclone/gateway.py:245`（`if (conflict := self._save(run))…`）→
`argaclone/store.py:218 save` → `argaclone/store.py:408 _save`（临时文件→回读校验→`os.replace`，
`store.py:448`）。统计量 O(items)，单次写 31ms 在 800 条时已让写接口比读接口慢 2 个数量级；
3000 条时整段脚本超过 90s 被 `timeout` 杀掉（`/tmp/scale_arga.py`，exit 124）。
**采纳**：把「整份快照」改为 append-only 事件日志 + 定期快照（或按 provider 拆文件 + 只写脏分片），
写成本从 O(世界大小) 降为 O(本条请求)。预期：800 条时 31ms → 个位数 ms，且随世界增长不再变慢。
验证方法：同一 `/tmp/scale2.py` 在 50/200/800/3000 四档重量，要求最后 POST 耗时不随档位增长（±20%）。
本轮**未实施**（改持久化格式会动 load 路径与并发锁语义，不是「几行明显 bug」）。

## Q2 删掉一半代码保留功能

**结论：不采纳。仓库里没有可删的源码；能删的只有未跟踪的 `build/` 副本。**

AST 扫描（`/tmp/dead_arga.py`）：unused imports = 0；模块级函数在全仓只出现一次（=只定义无调用）= 0。
即没有死代码可删。

唯一「看起来能删一半」的是 `build/lib/argaclone/`：7,809 行，占源码+副本 19,355 行的 43.2%。
但它本来就不在 git 里（`git ls-files build | wc -l` → 0），删它对仓库与功能零影响，只省本地磁盘；
把它当「删一半代码」上报就是改口径凑数，**不采纳**。删测试、放宽断言、阉功能同样不采纳。

## Q3 找出所有边界与漏洞

逐类枚举，每条给实测；采纳=应修并给修法，不采纳=有意的设计。

### 3.1 输入域：负 TTL 会让 run 立刻过期且无校验（采纳）

```
$ python3 -c "...App(...); app.extend(rid, -1) ..."
Traceback ... RunExpired
之后 /healthz 以外的请求全部 410
```

`argaclone/server.py:150` 的 `extend` 直接 `self.store.extend(...)` → `store.py:252` 调 `self.get(run_id)`
判定已过期即抛 `RunExpired`；而 `provision` 明确校验 `if ttl < 1: raise ValueError`（`server.py:104-106`）。
HTTP 面 `server.py:439`：`app.extend(run_id, int(payload.get("ttl") or 600))`，负值原样传入。
修法：`store.extend` 里 `if ttl_seconds < 1: raise ValueError` 并在 HTTP 面捕获回 400；补一条
`extend(rid, -1)` 断言 400 的回归测试。

### 3.2 限流清空留旧账本（采纳，最严重的「假象」）

`chaos.clear(run, "rate_limits")` 只清规则，不清 `rate_used`：

```
$ # limit=2，连打 3 发
[200, 200, 429]
$ chaos.clear(run, "rate_limits"); # 再 add 同一条规则，下一发
429   rate_used={'stripe': 2}
```

`argaclone/chaos.py:127-134`：`what in ("all","rate_limits")` 只重置 `run.extras["rate_limits"]`，
`rate_used` 只在 `what in ("all","rate_used")` 时清。管理面 `DELETE /admin/runs/<id>/rate-limit`
恰好只调 `chaos.clear(run, "rate_limits")`（`server.py:511-513`），所以对外「清空限流」后第一次请求
就 429 —— 报告里写着 `rate_limits: []`、`rate_used: {stripe: 2}`，自相矛盾。
`scripts/verify.sh:220-221` 自己额外 `chaos.clear(run, "rate_used")` 绕过了这个洞，所以测试全绿。
修法（4 行）：`clear` 清 `rate_limits` 时同步清 `rate_used`；补一条「clear 后同规则第一发必须 200」的测试。
这条正是「限流器假象」类问题：被清掉的规则和还在生效的账本同时存在。

### 3.3 `provider:"*"` 不是全局桶（不采纳为 bug，采纳为文档项）

`chaos.py:246-248` 按实际 provider 记账；`*` 只匹配所有 provider，不合并计数：

```
rule {provider:"*", limit:2} → stripe 2 发 200 + github 2 发 200（共 4 发全过）
```

README:1278 写的是「按 provider 记账」，行为与文档一致，属语义陷阱；**不采纳改代码**，
采纳在 README 的 `*` 规则处加一句「limit 是每个 provider 各自的桶」，并加测试钉住。

### 3.4 `lock()` 不是凭据校验（不采纳，采纳文档措辞）

```
lock 后：无 Authorization → 403；Bearer totally-fake → 401
```

`server.py` 的锁只要求「带 Authorization」，非 strict 模式下不验值（`strict_tokens` 才验）。
这符合「锁=停止接受新写入」的设计，但用户会读成「别人进不来」；**不采纳改行为**，采纳在
README 锁一节写明「lock 只拒绝无凭据请求，不是鉴权」。

### 3.5 场景 id 路径穿越（采纳，管理面）

```
$ ScenarioStore._path('../../tmp/pwn')
scenarios/../../tmp/pwn.json  →  /home/liuzewen/F:\deepseek/tmp/pwn.json
```

`argaclone/scenarios.py:77-78` 直接 `f"{sid}.json"`，无 `[A-Za-z0-9_-]` 白名单。
管理面才可达（要 admin token），但 admin 面不该成为任意路径写入口。
修法：`sid` 白名单校验（`^[A-Za-z0-9][A-Za-z0-9_.-]*$` 且不含 `..`），非法 400。

### 3.6 其它已探边界（正常，无需改）

- 全 abstain/空投票、未知 scenario、未知 route、超长 body：相关契约测试覆盖，实测返回 4xx 而非崩溃。
- 并发：`store._save` 用 `run.lock` 文件 + `os.replace`（`store.py:416-448`），实测并发写无截断。
- TTL 到期：`get` 统一抛 `RunExpired` → 410，语义一致（除 3.1 的负 TTL 入口）。

## Q4 假设无限时间，重审方案

**采纳 3 项（按收益排序），不采纳「重写框架」。**

1. **持久化改成 append-only + 快照（最大成本决策）**：现状每次写全量快照，O(items) 且写放大，
   800 条 31ms、3000 条已不可用（Q1）。重审后应把「run 状态」拆成事件日志（每次请求追加一行）
   + 周期性物化快照；`Store.get` 读快照+增量。回滚面：保留现有快照写入器作为降级路径，
   用 `ARGA_SNAPSHOT=1` 开关。验收：50/800/3000 三档写延迟方差 < 20%，`pytest` 803 全绿，
   `verify.sh` 十层全过。
2. **限流状态机统一**：`rate_limits`（规则）与 `rate_used`（账本）现在分散在 `chaos.py` 两个 key，
   清空/罚站/窗口重置各走各的分支（3.2、`chaos.py:230-250` 的 `violations` 解封分支）。
   应合成一个 `RateLimiter` 对象，`clear()` 只有一个入口，状态转移用表驱动并单测全部 5 种
   转移（窗口过期/罚站/解封/清空/规则替换）。验收：3.2 的复现脚本必须从 429 变 200。
3. **生命周期入口收敛到一处校验**：`provision`/`extend`/`lock`/`teardown` 四个写入口，
   只有 `provision` 做了参数校验（`server.py:104-106`），`extend` 漏了（3.1）。
   应把「run 存在 + 未过期 + 参数合法」收进 `store` 的一个 `_require_live()`，HTTP 面只做类型转换。

**不采纳**：把 `gateway.handle` 拆成插件链/引入 ASGI 框架。理由：11k 行、803 测试、
单机教学/评测用途，框架替换的收益（吞吐）已由 Q1 证明不在热路径上，只会抬高回归面。

## Q5 顶级工程师打磨一遍

按「会让读者/用户当场踩坑」排序，全部有实测出处：

1. **测试全绿但对外 DELETE 限流不生效**（3.2）——最高优先级：门（verify.sh）自己绕过了缺陷，
   属「门被实现绕过」的典型。修代码 + 在 `verify.sh` 里删掉那两行手动 `rate_used` 清空，
   让门重新覆盖真实入口。
2. **verify.sh 第 5 层文案与真实数不符**：`grep -n "79/79" scripts/verify.sh` →
   `scripts/verify.sh:70: echo "== 5/12 可解性（79/79 gold 解法必须 PASS）=="`，实际
   `verify_solvable.py` 是 `84/84`（check_readme.py 也报 gold=84）。门有效、标签过期。
3. **Makefile 仍写 410 个测试**：`Makefile:5` `@echo "make test    跑全套 pytest（410）"`，
   实测 803（`pytest -o addopts= -q`）。改成一个脚本实时算，别再手写数字。
4. **`build/` 副本 7,809 行留在工作树**（未跟踪、占 43%）：`rm -rf build` 或进 `.gitignore` 注释说明；
   不影响 git，但会让 `grep -r` 与行数统计翻倍，误导审计。
5. **第 12 层静默跳过，但末行仍打印「全部通过」**：`scripts/verify.sh:704-710` 在
   `curl MAGPIE_BASE/v1/models` 失败时只 echo「跳过（LLM 网关不可达）」，随后
   `scripts/verify.sh:712` 无条件 `echo "全部通过。"`。CI 里（`.github/workflows/verify.yml:33`
   `bash scripts/verify.sh`）没有 MAGPIE，因此**真模型对比这一层从未在 CI 执行，日志却说全部通过**。
   建议末行改成「11/12 层通过，第 12 层跳过」并让 `SKIP` 计数进退出码/报告。

## 本轮新增待办

- [ ] P0：`argaclone/chaos.py:127-134` 清 `rate_limits` 时同步清 `rate_used`；补回归测试；删掉
      `scripts/verify.sh:220-221`、`400-401` 的手动清账本，让门覆盖真实入口。（未做）
- [ ] P1：`store.extend` 负 TTL 校验 + HTTP 400 + 测试（`server.py:150`、`server.py:439`）。（未做）
- [ ] P1：`scenarios.py:77-78` 的 scenario id 白名单。（未做）
- [ ] P2：持久化 append-only + 快照（Q1/Q4 方案，本轮只出设计）。（未做）
- [ ] P2：`scripts/verify.sh:70` 79→84；`Makefile:5` 410→实时统计；删/忽略 `build/`。（未做）
- [ ] P2：README `*` 限流语义、`lock()` 语义各补一句并加测试钉住。（未做）
