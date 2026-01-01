# 🔐 QSign 签名服务

> QQ 协议签名服务 Docker 部署

---

## 📋 服务信息

| 项目 | 值 |
|:---|:---|
| **镜像** | `xzhouqd/qsign:core-1.1.7` |
| **协议版本** | 8.9.63 |
| **端口** | 52081 → 8080 |
| **Key** | lkeme |

---

## 🚀 部署

### 启动服务

```bash
docker compose up -d
```

### 重新构建

```bash
docker compose down && docker compose up -d --build
```

### 查看日志

```bash
docker logs -f qsign
```

---

## ⚙️ 配置说明

### docker-compose.yml

```yaml
environment:
  - BASE_PATH=/srv/qsign/qsign/txlib/8.9.63  # 协议库路径

volumes:
  - ./8.9.63/config.json:/srv/qsign/qsign/txlib/8.9.63/config.json

ports:
  - "52081:8080"  # 外部端口:内部端口
```

### config.json

| 参数 | 说明 | 当前值 |
|:---|:---|:---|
| `server.port` | 服务端口 | 8080 |
| `key` | 鉴权密钥 | lkeme |
| `auto_register` | 自动注册 | true |
| `share_token` | 共享Token | true |
| `protocol.version` | 协议版本 | 8.9.63 |

---

## 📡 API 调用

```bash
# 健康检查
curl http://localhost:52081/

# 签名请求示例
curl http://localhost:52081/sign?key=lkeme&uin=QQ号&...
```

---

## ⚠️ 注意事项

> [!IMPORTANT]
> - 确保 `key` 配置与客户端一致
> - 端口 `52081` 需在防火墙放行
> - 日志限制为 10MB × 3 个文件

---

## 📁 文件结构

```
qisgn/
├── docker-compose.yml   # 编排配置
├── 8.9.63/
│   └── config.json      # 服务配置
├── cl.sh                # 日志清理
└── clearLog.sh          # 日志清理
```
