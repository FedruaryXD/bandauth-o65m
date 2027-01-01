# BandAuth for o65m

双重验证代码查看器：REDMI Watch 5 eSIM（`o65m`，固件 `3.110.078`）的
Canopus ABI 2 原生应用，直接出现在手表主屏幕（应用列表）。

这是 [qihe114514/BandAuth](https://github.com/qihe114514/BandAuth)（小米手环
10 Pro / 11 版）移植到 REDMI Watch 5 eSIM 的版本。手表端生成标准
TOTP（SHA-1 / SHA-256 / SHA-512，6 位或 8 位，自定义周期）与
Steam Guard 五位验证码；条目在 AstroBox 的 BandAuth 管理器插件里导入
和管理。模块 id 保持 `bandauth`、同步协议与上游一致，管理器插件
无需修改即可连接本模块。

## 下载与安装

预编译包在
[Releases](https://github.com/FedruaryXD/bandauth-o65m/releases)
下载 `bandauth-<版本>.canopus`（附 `SHA256SUMS.txt` 可校验），
通过 AstroBox / Canopus 的模块安装方式装到手表。条目在 AstroBox
的 BandAuth 管理器插件里导入和管理；覆盖安装后启动器图标若未刷新，
重启手表即可。包的二进制以 base64 文本存放在 `release/` 下，
由 GitHub Actions 解码、校验 SHA-256 后发布为 Release 附件。

## 界面与性能

界面是纯 Canopus Managed UI 声明式模式（`src/band.rs`）：首页分页条目
列表（每页 8 条，声明式树有 32 节点上限）、详情页（提供商图标、
居中大字验证码、剩余时间白条、类型行）、删除确认页、关于页。
注册方式照 `sleep-h4-o65m`：`activate()` 里先 `ctx->ui->set_entry()`
注册 Managed UI 入口，再 `ctx->launcher->register_app()`
（`pages = NULL, page_count = 0`）注册主屏幕图标，启动器图标为
BandAuth 自己的沙漏 logo。注意启动器定义变更在已注册时返回
`ERR_BUSY`，覆盖安装后图标可能要重启手表才换。

性能设计：1 秒定时器只在页面可见时运行（打开启动、关闭/暂停停止）；
每次 tick 先算显示内容签名，内容没变就不重建声明式树。首页/详情页
因倒计时每秒最多重绘一次，关于/删除确认等静态页不重绘；同步数据
到达时若页面可见立即刷新。

提供商图标：AstroBox 插件补传的服务图标（52×52 LVGL `.bin`，落盘为
模块数据目录下的 `brand-<hash>.bin`）同步链路完整保留，详情页顶部以
80×80 显示。图标收尾不依赖可能失败的单步：`sync` 尽力而为、发布走
rename → 删旧目标重试 rename → 复制兜底、是否已保存靠读回文件校验
（文件头 + 精确长度）而不是 `stat` 大小。

## 已知限制

- 验证码时间来自固件 `clock_gettime`（已核验符号包）与同步协议的
  时钟锚点；两者都不可用时显示 `------` 并提示时间未同步。
- 未接入 o65m 固件仓库的 CI 与模块商店清单；本仓库为模块源码的
  独立存放处，模块同时存在于
  [xxvinciaxx/o65m-hyperos4-hybrid](https://github.com/xxvinciaxx/o65m-hyperos4-hybrid)
  的 `canopus/modules/bandauth-o65m/`。

## 隐私提示

与上游一致：手表密钥文件以明文保存在模块数据目录，同步协议本身不提供
加密；列表查询不返回密钥、账号或验证码。请妥善保管设备与导入备份。

## 构建

需要 Rust 工具链（含 `thumbv8m.main-none-eabi` target）与
[xxvinciaxx/Canopus](https://github.com/xxvinciaxx/Canopus) 的
`feat/o65m` 分支（提供 Canopus SDK、`redmi-watch-5-esim-3.110.078`
target 与 `canopus` CLI）。SDK crate 路径指向与本仓库同级的
`../Canopus/`，把 Canopus 克隆到本仓库旁边即可（不要放进仓库
内部，SDK crate 要继承 Canopus 自己的 workspace 配置）：

```bash
git clone -b feat/o65m https://github.com/xxvinciaxx/Canopus.git ../Canopus
export CANOPUS_ROOT="$PWD/../Canopus"
(cd "$CANOPUS_ROOT" && cargo build --release -p canopus-cli)
CANOPUS_WERROR=1 "$CANOPUS_ROOT/target/release/canopus" build \
  --manifest Canopus.toml
"$CANOPUS_ROOT/target/release/canopus" package \
  --manifest Canopus.toml \
  --output dist/bandauth-1.2.7.canopus
"$CANOPUS_ROOT/target/release/canopus" package verify \
  dist/bandauth-1.2.7.canopus
```

启动器图标是二进制 LVGL 图片（128×128 I8，圆外透明），仓库里以
base64 文本存放（`resources/bandauth_launcher.bin.b64`），原始
`.bin` 被 git 忽略；`build.rs` 在构建时会自动把它解码还原为
`resources/bandauth_launcher.bin`，无需手动处理。图标本身由
`tools/make_launcher_icon.py` 从上游 logo 图转换再生。

## 许可证与署名

- BandAuth 自有代码（`src/`、`core/`）：GPL-3.0-or-later，见 `LICENSE`。
  原作者：其核（qihe114514），特别感谢安龙。品牌图标的授权与署名见
  上游仓库 `companion/ATTRIBUTION.md`。
