<!-- auto-mas:i18n
{
  "display_name_i18n": {
    "de_DE": "MuMu-Emulatoradapter",
    "sv_SE": "MuMu-emulatoradapter",
    "zh_TW": "MuMu 模擬器適配",
    "zh_CN": "MuMu 模拟器适配",
    "en": "MuMu Emulator Adapter",
    "ja": "MuMu エミュレーター"
  },
  "description_i18n": {
    "de_DE": "Verwaltet Start, Stopp und Einstellungen des MuMu-Emulators.",
    "sv_SE": "Hantera start, stopp och inställningar för MuMu-emulatorn.",
    "zh_TW": "MuMu 模擬器適配",
    "zh_CN": "MuMu 模拟器适配",
    "en": "MuMu emulator lifecycle and settings",
    "ja": "MuMu エミュレーター管理"
  },
  "tags_i18n": {
    "de_DE": ["Emulator"],
    "sv_SE": ["Emulator"],
    "zh_TW": ["模擬器"],
    "zh_CN": [
      "模拟器"
    ],
    "en": [
      "emulator"
    ],
    "ja": [
      "エミュレーター"
    ]
  }
}
-->

<h1 align="center">AUTO-MAS · MuMu 模拟器适配</h1>

<p align="center">在 AUTO-MAS 中选择并管理 MuMu 模拟器实例。</p>

<p align="center">
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-mumu/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/AUTO-MAS-Project/auto-mas-plugin-game-mumu?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-mumu/forks"><img alt="Forks" src="https://img.shields.io/github/forks/AUTO-MAS-Project/auto-mas-plugin-game-mumu?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-mumu/commits/main"><img alt="最近提交" src="https://img.shields.io/github/last-commit/AUTO-MAS-Project/auto-mas-plugin-game-mumu?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-mumu/graphs/contributors"><img alt="贡献人数" src="https://img.shields.io/github/contributors/AUTO-MAS-Project/auto-mas-plugin-game-mumu?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-mumu/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/AUTO-MAS-Project/auto-mas-plugin-game-mumu/ci.yml?style=flat-square"></a>
  <a href="https://pypi.org/project/auto-mas-mumu-adapter/"><img alt="PyPI" src="https://img.shields.io/pypi/v/auto-mas-mumu-adapter?style=flat-square"></a>
  <a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-mumu/blob/main/LICENSE"><img alt="许可证" src="https://img.shields.io/github/license/AUTO-MAS-Project/auto-mas-plugin-game-mumu?style=flat-square"></a>
</p>

<!-- maintainers:start -->
**主要负责人**　[@DLmaster361](https://github.com/DLmaster361)
<!-- maintainers:end -->

## 功能介绍

在同一台电脑上运行多个 MuMu 模拟器实例时，可以为每个托管指定要连接的实例。插件支持调整设备设置、使用稳定模式，并在任务结束后尝试恢复原配置。恢复失败的设置会留到下次重试。

## 首次使用

1. 在插件中心启用「MuMu 模拟器适配」，打开「游戏管理」。
2. 搜索本机的 MuMu 模拟器安装。如果没有找到，手动添加安装目录。
3. 核对设备列表中的实例名称，再到托管设置中绑定目标实例。首次执行时确认打开的是所选实例。

## 问题反馈

遇到问题或有功能建议，请前往 [AUTO-MAS 主仓 Issues](https://github.com/AUTO-MAS-Project/AUTO-MAS/issues) 反馈。

## 参与贡献

先阅读[插件开发与调试](https://doc.auto-mas.top/developer/plugins/fundamentals/develop.html)。设备发现、绑定与控制见[游戏适配指南](https://doc.auto-mas.top/developer/plugins/game-adapters.html)。插件源码位于 [src](https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-mumu/tree/main/src)，SDK 和第三方依赖见 [pyproject.toml](https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-mumu/blob/main/pyproject.toml)。历次更新见[更新日志](https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-mumu/blob/main/CHANGELOG.md)。

<details>
<summary>开发、测试与发布说明</summary>

### 发行与安装

发行包为 `auto-mas-mumu-adapter`，插件 ID 为 `mumu_adapter`。
适用于 Python 3.12，宿主 SDK 版本须与 [pyproject.toml](pyproject.toml) 中的 `auto-mas-core` 依赖一致。
通过插件市场安装时由宿主提供 core，独立安装时需要提供兼容的 SDK wheel。

在 [PyPI 项目设置](https://pypi.org/manage/project/auto-mas-mumu-adapter/settings/publishing/) 核对可信发布者。
项目名填 `auto-mas-mumu-adapter`，仓库所有者填 `AUTO-MAS-Project`，仓库名填 `auto-mas-plugin-game-mumu`，工作流文件名填 `publish.yml`，环境名填 `pypi`。

默认分支和 PR 按插件声明匹配主仓的 `sdk/v*` 标签，验证构建和安装。手动运行 `publish.yml` 进行双平台严格验收，不上传。发布时，在默认分支的提交上打与 `pyproject.toml` 版本一致的 `v` 标签并推送；GitHub Actions 通过 Trusted Publishing 上传分发包。

</details>

## 关于

### 特别鸣谢

- 感谢 MuMu 模拟器团队提供多开管理器和实例控制接口。

### 贡献者

感谢以下贡献者对本项目做出的贡献

<a href="https://github.com/AUTO-MAS-Project/auto-mas-plugin-game-mumu/graphs/contributors">

  <img src="https://contrib.rocks/image?repo=AUTO-MAS-Project/auto-mas-plugin-game-mumu" />

</a>

### Star History

[![仓库 Star 趋势](https://api.star-history.com/chart?repos=AUTO-MAS-Project/auto-mas-plugin-game-mumu&type=date)](https://www.star-history.com/?repos=AUTO-MAS-Project/auto-mas-plugin-game-mumu&type=date)

### 官方社区

欢迎加入 AUTO-MAS 项目组官方社群！

- QQ 交流群：[957750551](https://qm.qq.com/q/bd9fISNoME)
- QQ 开发者交流群：[1094208135](https://qm.qq.com/q/MJYbfjwScM)
- Telegram：[@AUTO_MAS_top](https://t.me/AUTO_MAS_top)
