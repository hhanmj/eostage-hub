# EOStage Extension Hub (`eostage-hub`)

简体中文 | [English](README.en.md)

[EOStage](https://github.com/hhanmj/EOStage) 的官方扩展清单与按需分发仓库，用于托管大体积运行时组件，以及经审核具备真实可执行能力的扩展插件。

> **设计原则**：通用领域方法学与工程避坑规范（如 Sentinel-1/ALOS-2 SAR 配对、DEM 椭球高对齐、POEORB 精密轨道匹配、GEE 教材攻略与 15 篇工程守则、99 项遥感分析配方等）已直接随 EOStage 客户端内置，不再在本仓库重复分发纯文档型技能或空壳插件；面向未来收录的插件包须至少包含一项经真实样例验证的可执行工具或 MCP 服务（严禁纯提示词包装或 `tauri://` 假命令）。

## 仓库结构

- `registry.json`：统一扩展索引（Schema v2），记录下载链接、适用平台、体积与 64 位小写 SHA-256 校验值。
- `blocklist.json`：吊销清单，支持按 `id` 或 `sha256` 拦截问题或安全风险版本。
- `components/`：运行组件说明目录（大体积压缩包统一托管于 `v1.1.0` Releases，不在 Git 历史中堆积二进制文件）。

## 当前收录（4 项 · 运行组件）

### 运行组件（4 项 · 共 5 个 Releases 归档）

| ID | 版本 | 适用平台 | 说明 |
| --- | --- | --- | --- |
| `vertical-grid-egm96` | `1.0.0` | 全平台 | NGA 15' 全球大地水准面高程基准网格（EPSG:5773） |
| `vertical-grid-egm2008` | `1.0.0` | 全平台 | NGA 2.5' 高精度全球大地水准面网格（EPSG:3855） |
| `native-gis-runtime` | `1.0.0` | `Windows x64` / `macOS Apple Silicon` | GDAL / PROJ 私有动态库与投影基准环境（双平台分包） |
| `compat-worker` | `1.0.0` | `windows-x86_64` | 仅 Windows x64 使用的兼容隔离工作进程 |

## 清单与插件规范

### `registry.json` 条目格式

```json
{
  "id": "my-eo-plugin",
  "name": "示例遥感插件",
  "kind": "plugin",
  "version": "1.0.0",
  "author": "Author",
  "license": "GPL-3.0-or-later",
  "category": "insar-sar",
  "description": "简短说明插件真实可执行能力",
  "package": "plugins/my-eo-plugin-1.0.0.zip",
  "sha256": "<64-char-lowercase-sha256>",
  "size": 12345,
  "install_root": "plugins/my-eo-plugin",
  "platforms": [
    "windows-x86_64",
    "macos-aarch64",
    "macos-x86_64",
    "linux-x86_64",
    "linux-aarch64"
  ]
}
```

- `id`、`name`、`kind`（`component` / `plugin` / `skill`）、`version`、`package`、`sha256`、`size`、`platforms`（或分平台 `platform_packages`）为核心字段。
- 客户端下载后强制核验 `size` 与 `sha256`；校验失败不会覆盖既有安装目录。

### `blocklist.json` 吊销格式

```json
{
  "version": 1,
  "updated_at": "2026-11-09T07:42:12Z",
  "blocked": [
    {
      "id": "bad-plugin",
      "sha256": "<可选：仅拦截特定版本>",
      "reason": "向用户展示的拦截原因"
    }
  ]
}
```

## 镜像与客户端使用

- **双端自动镜像**：主库与 `v1.1.0` Releases 大包托管于 GitHub，通过 `.github/workflows/sync-mirror.yml` 自动将代码、标签与 Releases 附件同步至 GitCode；客户端默认拉取 GitCode 国内源，失败时自动回退至 GitHub 官方源。
- **客户端入口**：在 EOStage 桌面端打开 **「扩展与技能 -> 插件」** 本地导入或管理插件包，或打开 **「设置 -> 运行环境与工具」** 按需安装高程基准网格与本地 GIS 运行组件（支持在线安装与 **「从本地包导入安装」**）。

## 贡献与问题反馈

- **提交新插件**：须具备清晰开源协议、至少一项真实可执行工具或独立 MCP 服务及实测验证证据，且不含个人路径、凭据或恶意代码，经维护者核验内容与 SHA-256 后纳入官方清单。
- **故障与风险反馈**：发现链接失效、校验不匹配或安全隐患，请在仓库提交 Issue 说明组件/插件 `id` 与现象。
