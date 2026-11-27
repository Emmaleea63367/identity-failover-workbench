# 认证灾备启用时的停用事实与会话连续性

主站与冷备站的会话记录独立。认证灾备演练同时接入站点控制层、身份管理侧及资料分级名录。 数据只在本地演练使用。

## 运行

使用 Python 3.11 标准库、SQLite 3.40。没有需要下载的 Python 包。资料服务默认监听回环地址。它提供来源观测和独立收件箱。

```sh
python3 peer.py --port 8765 --store intake.sqlite3
```

另开终端查询可用流，或运行本地资料服务测试。

```sh
curl --fail --silent http://127.0.0.1:8765/health
python3 -m unittest -v
```

## 容器运行

以下命令从当前目录构建镜像并启动资料服务。镜像固定为 Python 3.11.14，首次构建会取得公开基础镜像。端口仅映射到宿主机的回环地址，收件记录保存在命名卷。

```sh
docker build -t identity-failover-workbench . && \
  docker run --rm -p 127.0.0.1:8765:8765 -v identity-failover-workbench-data:/data identity-failover-workbench
```

服务启动后仍可从宿主机查询上述 `/health` 地址。构建镜像后可以独立运行资料和接口测试。

```sh
docker run --rm --network none identity-failover-workbench python3 -m unittest -v
```

## 来源协议

`GET /feeds/<source>` 返回来源对应的 `records` 与最后返回的 `cursor`。`after` 是互不通用的单来源游标，返回比它新的记录。`through` 是本次可观察到的最晚时刻，包含边界，仅由读取方指定。时间是样本共同参考点起算的秒数，`at` 是对方记录的发生时刻，`seen` 是报文到达的时刻。记录按 `seen` 递送，`record` 是来源给出的原始字段。

| 来源 | 记录 |
| --- | --- |
| `authority` | `disabled`、`position`、`unavailable` |
| `resource` | `catalogue` |
| `sites` | `controller`、`disconnect`、`session` |

站点用 `site` 标识，`epoch` 为某站某租户签发的期次。身份管理侧提供 `through` 连续位置标记，`observed` 表示已核对的时刻，`lease_until` 表示项目只读核对在没有明确相反证据时的可用边界。标记作用于记录给出的 `tenant`；`unavailable` 只表示无法从该源获取最新材料。资料等级 `public`、`project-read` 和 `grant` 分别为公开、项目只读及授予新访问。`minimum_cursor` 由独立控制方报告，授予新访问所需的最新核查以该租户当期发布的最小连续位置为准。

## 本地收件箱

`POST /inbox/<peer>/<request>` 保存 JSON 对象，返回 202 表示已记下。同一收件方重复提交相同编号和内容时返回同样的回执。同一编号换内容返回 409。`GET /inbox/<peer>/<request>` 可查询收件内容，未登记返回 404。收件箱回执与各来源流提供的业务状态各自独立。

- `sites`。灾备站点状态请求按机构、站点及签发期次提交。
