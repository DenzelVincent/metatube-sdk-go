# MetaTube SDK Go

[![Build Status][build-badge]](https://github.com/DenzelVincent/metatube-sdk-go/actions)
[![Go Version][go-badge]](https://github.com/DenzelVincent/metatube-sdk-go/blob/main/go.mod)
[![License][license-badge]](https://github.com/DenzelVincent/metatube-sdk-go/blob/main/LICENSE)
[![Releases][release-badge]](https://github.com/DenzelVincent/metatube-sdk-go/releases)

[build-badge]: https://img.shields.io/github/actions/workflow/status/DenzelVincent/metatube-sdk-go/docker.yml?style=flat-square&branch=main&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZXNtb2tlIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiIgdmlld0JveD0iMCAwIDE2IDE2Ij48cGF0aCBkPSJNMCAxLjc1QzAgLjc4NC43ODQgMCAxLjc1IDBoMy41QzYuMjE2IDAgNyAuNzg0IDcgMS43NXYzLjVBMS43NSAxLjc1IDAgMCAxIDUuMjUgN0g0djRhMSAxIDAgMCAwIDEgMWg0di0xLjI1QzkgOS43ODQgOS43ODQgOSAxMC43NSA5aDMuNWMuOTY2IDAgMS43NS43ODQgMS43NSAxLjc1djMuNUExLjc1IDEuNzUgMCAwIDEgMTQuMjUgMTZoLTMuNUExLjc1IDEuNzUgMCAwIDEgOSAxNC4yNXYtLjc1SDVBMi41IDIuNSAwIDAgMSAyLjUgMTFWN2gtLjc1QTEuNzUgMS43NSAwIDAgMSAwIDUuMjVabTEuNzUtLjI1YS4yNS4yNSAwIDAgMC0uMjUuMjV2My41YzAgLjEzOC4xMTIuMjUuMjUuMjVoMy41YS4yNS4yNSAwIDAgMCAuMjUtLjI1di0zLjVhLjI1LjI1IDAgMCAwLS4yNS0uMjVabTkgOWEuMjUuMjUgMCAwIDAtLjI1LjI1djMuNWMwIC4xMzguMTEyLjI1LjI1LjI1aDMuNWEuMjUuMjUgMCAwIDAgLjI1LS4yNXYtMy41YS4yNS4yNSAwIDAgMC0uMjUtLjI1WiIvPjwvc3ZnPg%3D%3D
[go-badge]: https://img.shields.io/github/go-mod/go-version/DenzelVincent/metatube-sdk-go?style=flat-square&color=00ADD8&logo=go&logoColor=white
[license-badge]: https://img.shields.io/github/license/DenzelVincent/metatube-sdk-go?style=flat-square&color=D22128&logo=apache&logoColor=white
[release-badge]: https://img.shields.io/github/v/release/DenzelVincent/metatube-sdk-go?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZXNtb2tlIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiIgdmlld0JveD0iMCAwIDE2IDE2Ij48cGF0aCBkPSJNMSA3Ljc3NVYyLjc1QzEgMS43ODQgMS43ODQgMSAyLjc1IDFoNS4wMjVjLjQ2NCAwIC45MS4xODQgMS4yMzguNTEzbDYuMjUgNi4yNWExLjc1IDEuNzUgMCAwIDEgMCAyLjQ3NGwtNS4wMjYgNS4wMjZhMS43NSAxLjc1IDAgMCAxLTIuNDc0IDBsLTYuMjUtNi4yNUExLjc1MiAxLjc1MiAwIDAgMSAxIDcuNzc1Wm0xLjUgMGMwIC4wNjYuMDI2LjEzLjA3My4xNzdsNi4yNSA2LjI1YS4yNS4yNSAwIDAgMCAuMzU0IDBsNS4wMjUtNS4wMjVhLjI1LjI1IDAgMCAwIDAtLjM1NGwtNi4yNS02LjI1YS4yNS4yNSAwIDAgMC0uMTc3LS4wNzNIMi43NWEuMjUuMjUgMCAwIDAtLjI1LjI1Wk02IDVhMSAxIDAgMSAxIDAgMiAxIDEgMCAwIDEgMC0yWiIvPjwvc3ZnPg%3D%3D

MetaTube 服务端（Go SDK + HTTP API），基于
[metatube-community/metatube-sdk-go](https://github.com/metatube-community/metatube-sdk-go)
重建，供本仓库的 Jellyfin/Emby 插件与自建 NAS 部署使用。抓取、图片处理与翻译逻辑与上游一致。

## 与上游的差异

- 数据库默认值：未指定 `-dsn` 时用 `/data/metatube.db`（SQLite，`cache=shared`），容器重建后数据仍在；镜像预建 `/data`，`deploy/compose.yaml` 用具名卷。
- 发布改由 tag `v*` 触发：校验版本后推送 GHCR 镜像 `ghcr.io/denzelvincent/metatube-server`，`latest` 跟随最新发布；不再创建 GitHub Release 或上传多平台二进制。
- 不含上游 branch 推送即发布 `dev` 镜像的流程。

## 平台与数据库

- 平台：Linux、Darwin、Windows、BSD
- 数据库：SQLite（默认）、PostgreSQL
- 其他：图片自动裁切/角标/人脸检测/哈希，RESTful API，30+ 数据源，文本翻译

## 快速部署

```sh
docker run -d --name metatube -p 8080:8080 -v metatube-data:/data --restart unless-stopped ghcr.io/denzelvincent/metatube-server:latest
```

等价的 Compose 写法见 `deploy/compose.yaml`。改用 PostgreSQL：

```sh
docker run -d --name metatube -p 8080:8080 --restart unless-stopped ghcr.io/denzelvincent/metatube-server:latest -dsn "postgres://user:pass@host/db" -db-auto-migrate
```

常用启动参数：`-bind`、`-port`（默认 8080）、`-dsn`、`-db-auto-migrate`。访问令牌用环境变量 `TOKEN` 传入。

## 从源码构建

需要 Go 1.27+：

```sh
make releases        # 全平台二进制，输出到 build/
make server          # 仅当前平台
go build ./cmd/server
```

## 文档

通用部署、API 与数据源说明沿用社区 Wiki：<https://metatube-community.github.io/wiki/>

## Credits

| Library                                                         | Description                                                                                          |
|-----------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| [gocolly/colly](https://github.com/gocolly/colly)               | Elegant Scraper and Crawler Framework for Golang                                                     |
| [gin-gonic/gin](https://github.com/gin-gonic/gin)               | Gin is a HTTP web framework written in Go                                                            |
| [gorm.io/gorm](https://gorm.io/)                                | The fantastic ORM library for Golang                                                                 |
| [esimov/pigo](https://github.com/esimov/pigo)                   | Fast face detection, pupil/eyes localization and facial landmark points detection library in pure Go |
| [robertkrimen/otto](https://github.com/robertkrimen/otto)       | A JavaScript interpreter in Go (golang)                                                              |
| [modernc.org/sqlite](https://gitlab.com/cznic/sqlite)           | Package sqlite is a CGo-free port of SQLite/SQLite3                                                  |
| [corona10/goimagehash](https://github.com/corona10/goimagehash) | Go Perceptual image hashing package                                                                  |
| [antchfx/htmlquery](https://github.com/antchfx/htmlquery)       | htmlquery is golang XPath package for HTML query                                                     |
| [gen2brain/jpegli](https://github.com/gen2brain/jpegli)         | Go encoder/decoder for JPEG based on jpegli                                                          |

## 许可

[Apache-2.0 License](https://github.com/DenzelVincent/metatube-sdk-go/blob/main/LICENSE)。代码源自 metatube-community 上游，保留原许可与版权声明。