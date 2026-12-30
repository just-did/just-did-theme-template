# JustDid 主题开发模板

一个可复制的独立主题仓库起点。仅含声明式主题数据，不包含 Android 代码、签名密钥、签名脚本、发布工作流或预打包文件。示例使用最小原生 DivKit 布局（renderer 1 兼容子集）及 DTCG 全局语义样式，不需要外部图片。真实记录、扫码连接、推送、日历和数据管理等业务由 APP 宿主提供。

## 1. 创建自己的主题项目

正式模板仓公开且启用 GitHub Template 后，在页面选择 Use this template，建立自己的独立仓库（建议 jdat-xxx-style）。当前是本地模板候选，实际线上模板、中央工具发布标签及认证入口尚待完成；不要假设已上线。也可以先在本地复制此目录，从本地开发开始。

首要任务：修改根 theme.json 中的 id（例如 personal.my-style，不能沿用 example.simple 或使用 builtin.*、官方 ID）。name、author、description 也替换成实际信息。version 是正整数，每次内容更新必须递增；displayVersion 为用户可读版本。minAppVersionCode 是 APP 实际版本编号。requiredCapabilities 是真实依赖，示例只用 diary.dynamic.v1；如新增 renderer 2 视觉扩展，声明 layout.visual.v2，若用原生明暗成对素材，还要声明 assets.local.v1 和 assets.variant.v1。不能虚报兼容性。

## 2. 仓库结构及制作规则

    theme.json                  作者提交与中央发布元数据（不直接充当包 manifest）
    src/global.json             DTCG 2025.10 明暗语义令牌
    src/home.json               首页 DivKit 动态结构
    src/diary/day-header.json   日期标题模板
    src/diary/entry.json        日报条目模板
    src/assets/                 可选，平面 PNG/WebP

global.json： light/dark 同时声明背景及可读前景、主色及对比色等语义配对，字体和圆角由宿主约束；固定业务页面继承全局样式。
home.json：保持顶栏、日报列表、输入区三个宿主核心 slot，分别 justdid.topbar、justdid.feed、justdid.composer，根纵向布局不可藏核心操作。可在 Home UI Contract 允许的范围调整颜色、间距、受限原生样式及装饰。
day-header.json：日期显示使用真实 jd_day_title 等宿主绑定；点击日期可调用受限 open_day。
entry.json：正文使用 jd_entry_text，时间 jd_entry_time，状态 jd_entry_status 等真实只读字段。正文自动增高，不能截断或硬编码真实记录。
仅使用中央对应版本的 Home UI Contract、主题包规范和 manifest schema；不允许自定义脚本、任意外部 URL、数据库访问、文件系统访问、网络或自定义任意业务动作。设计者不需要修改手机源码。新增视觉字段前对照真实 renderer 2 白名单；此最小示例不要求该能力。

## 3. 本地打包及完整性预检（无需私钥）

取得中央官方主题制作工具正式发布的固定 tag 或 commit 对应版本，并阅读该版本的规范；正式版本及入口尚待实际发布，不伪造远程下载地址。不要使用不明来源脚本或直接运行不固定版本的任意代码。在开发仓根，使用已核实版本工具的绝对路径；以下 PowerShell 示例从 theme.json 读取元数据，逐项传递到工具。先安装该工具所要求的 Python 及依赖（按中央版本说明固定）。

    $Tool = 'D:\verified-central-tools\theme_pack.py'
    $m = Get-Content -Raw -Encoding UTF8 theme.json | ConvertFrom-Json
    python $Tool check --src src
    $argsList = @('pack-unsigned','--src','src','--id',$m.id,'--name',$m.name,'--author',$m.author,'--version',[string]$m.version,'--display-version',$m.displayVersion,'--min-app',[string]$m.minAppVersionCode,'--out',("dist/{0}-{1}.jdtheme" -f $m.id,$m.version))
    foreach ($cap in $m.requiredCapabilities) { $argsList += @('--capability',$cap) }
    python $Tool @argsList
    python $Tool check-unsigned --package ("dist/{0}-{1}.jdtheme" -f $m.id,$m.version)

theme.json 是元数据来源；工具从 src 重新生成最终 manifest（含实际文件长度、SHA-256 闭包），不包含旧清单/签名。个人包固定 keyId=unsigned-personal，无 manifest.sig。预检只表示工具校验通过，不是来源认证，也不代表真实 Android 可用。禁止覆盖既有输出；变更后递增 version，使用新包。

## 4. 手机本地验证

将生成的 .jdtheme 保存到 Downloads，打开支持此协议的 JustDid APP，安装主题入口通过系统文件选择器（SAF）选包。确认未验证来源提示后显式授权该包（不绕过任何硬安全校验），安装后手动切换。分别检查亮暗模式、320/390dp及系统大字体、长/多行日报、真实日期与状态、录入/扫码/推送/日历/管理、主题重启持久化、卸载和回退。使用合成测试记录，勿提交真实隐私数据。留存实际截图及测试记录。

## 5. 正式认证与发版

私人自用可以永远使用免签包，不需要密钥或官方认证。若希望公开分发为“已验证官方”，在中央认证机制实际开放后，提交认证 PR（按其真实约定提交唯一 ID、主题仓与版本、必要测试和素材授权）。按授权界面要求安装官方 GitHub App，并仅选择本主题仓库访问；不提供私人 PAT、账号密码或主题签名私钥。将经测试的版本固定到明确 tag/commit，确保 theme.json version、displayVersion 与提交内容一致，不能移动已认证版本或覆盖历史包。

中央审核已提交的受限源码、安全、实际功能和许可，批准后由其受控发布流程重新计算文件闭包、官方签名并发布包。作者不自行制作或上传“官方已验证”签名包；公开认证/发布仍以中央真实流程为准，本模板不包含自动签名或上传动作。更新主题复用同 ID 并递增版本，重新测试与认证；失败不影响已有包。

## 6. 许可与版权

本模板使用用户已明确选择的 [Apache License 2.0](LICENSE)，保留 [NOTICE](NOTICE) 和适用许可说明。主题作者在自己的仓库中为原创内容明确许可证，素材须保留真实来源及许可；禁止使用未获授权的图片、字体、官方品牌或商业内容。
