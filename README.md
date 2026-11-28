# Grimmory for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://grimmory.org/
- Docker 镜像：`grimmory/grimmory:nightly-20261123-7cf465d4c`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker compose up -d
```

官方部署使用 6060 端口、MariaDB 和 `/app/data`、`/books`、`/bookdrop` 持久化目录。本 TOS 包映射宿主机 10045，数据库持久化到 `./mariadb`；密码仅通过环境变量注入，仓库不包含密码、令牌或私钥。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
