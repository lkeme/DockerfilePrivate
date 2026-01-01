# 🐳 DockerfilePrivate

> 个人私有 Docker 部署配置仓库 | 仅供自用

---

## 📦 项目列表

| 项目 | 描述 | 版本 | 状态 |
|:---:|:---|:---:|:---:|
| [qsign](./qisgn/) | QQ 签名服务 | 8.9.63 | ✅ 可用 |

---

## 🚀 快速开始

```bash
# 进入项目目录
cd qisgn

# 启动服务
docker compose up -d

# 重新构建并启动
docker compose down && docker compose up -d --build
```

---

## 📁 目录结构

```
DockerfilePrivate/
├── README.md           # 本文件
└── qisgn/              # QQ 签名服务
    ├── docker-compose.yml
    ├── 8.9.63/         # 版本配置
    │   └── config.json
    ├── cl.sh           # 清理脚本
    └── clearLog.sh     # 日志清理脚本
```

---

## 🔧 维护脚本

### 清理容器日志

```bash
# 清理所有容器日志
sudo sh clean_docker_log.sh
```

---

## ⚠️ 重要提示

> [!CAUTION]
> 本仓库包含私有配置，**请勿公开分享**

---

## 📄 许可

**私有仓库** - 仅供个人使用
