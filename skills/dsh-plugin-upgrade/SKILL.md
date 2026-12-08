---
name: dsh-plugin-upgrade
description: "把 DSH profile 里已安装的第三方插件升级到 npm 最新版。用户说「升级插件」「把插件升到最新」「插件更新一下」「这几个包有新版帮忙装」「按上次流程升级」时使用。覆盖版本核对、宿主兼容性判断、最小发布年龄窗口、备份、pnpm 原地升级、刷新生效与功能验证。不负责首次安装新插件或卸载。"
---

# DSH 插件升级

把 profile 中已安装的第三方插件升到 npm 最新版，保留原有配置。全程实际修改 profile，执行前向用户确认要升的包。

## 一、定位环境

```powershell
$env:DSH_PROFILE_DIR    # profile 目录，如 %USERPROFILE%\.dsh\profiles\desktop
$env:DSH_INSTALL_DIR    # CLI 包目录，读其 package.json 的 version 即宿主版本
```

宿主版本从 `$env:DSH_INSTALL_DIR/package.json` 的 `version` 取，这是判断兼容性的唯一依据。

Desktop 安装的 `DSH_INSTALL_DIR` 落在 `app.asar` 内部，PowerShell 的 `Get-Content` 与 `Test-Path` 对它都返回找不到路径，只有能读 asar 的工具才行。先展开成绝对路径，再交给 read 工具：

```powershell
$env:DSH_INSTALL_DIR + '\package.json'
# 输出类似 C:\...\resources\app.asar\dsh\node_modules\@deepseek-ai\dsh\package.json
# 把这条绝对路径传给 read 工具
```

`$env:DSH_PROFILE_DIR` 下的文件可正常读；个别文件若报 Access denied，按末尾「环境约束」换 `cmd /c type`。

## 二、确定实装版本

`sources` 三种：npm 精确版本、`link:` 本地目录、`github:`/https 仓库。本技能处理 npm 来源。

三个来源交叉核对，三者一致才算确认：

| 来源 | 位置 |
|---|---|
| 声明 | `$env:DSH_PROFILE_DIR/package.json` 的 `dependencies` |
| 解析 | `pnpm-lock.yaml` 中 `'<pkg>@<version>':` 行 |
| 实装 | `node_modules/<pkg>/package.json` 的 `version` |

`plugin_manager list_bundles` 也能读 profile 插件及其 `version`、`enabled`，适合一次看全；输出超长会落 spill 文件，用 `cmd /c type` 读回再正则提取。

查询最新版：

```powershell
Invoke-RestMethod "https://registry.npmjs.org/<pkg>/latest" | Select-Object version, engines, peerDependencies
```

同时取 `https://registry.npmjs.org/<pkg>` 的 `time` 字段，得到当前版与最新版的发布时间，用于后面的发布年龄判断。

## 三、兼容性判断

对照四处：

- `engines.dsh`：与宿主版本比对。宿主是 `0.2.2-rc.5` 时，`>=0.2.2-rc.1 <0.3.0-0` 满足，`>=0.2.0-rc.1 <0.3.0-0` 也满足
- `peerDependencies` 里的 `@deepseek-ai/dsh`：同样按宿主版本比对。这一项最容易漏，因为有的包根本不声明 `engines.dsh`，只在 peer 里写宿主门槛
- `peerDependencies` 里的其他 `@deepseek-ai/*` 范围：同样按宿主版本判断
- `engines.pnpm`：与本机 pnpm 版本比对。声明范围与实际不符属于包作者的既有问题，两版一致即可放行

`engines.node` 与 `engines.dsh` 是两个独立字段，各自按本机 `node --version` 和宿主版本比对。node 与 peer `@deepseek-ai/dsh` 常常一起收紧，只查 `engines.dsh` 会漏判。

## 四、最新版不兼容时回退

查该包全部版本，按「版本 / engines.node / peer @deepseek-ai/dsh / 发布时间」列成表，从新到旧找第一个全部满足的：

```powershell
$r = Invoke-RestMethod 'https://registry.npmjs.org/<pkg>'
$r.versions.PSObject.Properties | ForEach-Object {
  $m = $_.Value
  [pscustomobject]@{
    ver     = $_.Name
    node    = if ($m.engines.node) { $m.engines.node } else { '-' }
    peerDsh = if ($m.peerDependencies.'@deepseek-ai/dsh') { $m.peerDependencies.'@deepseek-ai/dsh' } else { '-' }
    time    = $r.time.($_.Name)
  }
} | Sort-Object { [version]($_.ver -replace '-.*$','') }
```

实例：`@linxin666/dsh-pet` 的 0.4.23 要求 node `^24.22.3 || >=26.13.1`、peer 宿主 `>=0.2.3-alpha.4`，而本机 node 24.20.0、宿主 0.2.2-rc.5，两条都不满足；0.4.18～0.4.22 都是 node `>=24.9.0`、peer `>=0.2.2-rc.2`，全部满足，故取 0.4.22。

回退选择要先向用户确认，不要自行决定停在哪个版本。

## 五、最小发布年龄

`dshmarket` 判定可更新性时读 `pnpm-workspace.yaml` 的 `minimumReleaseAge`，未设置时默认 **24 小时**（`node_modules/dshmarket/lib/install.js` 的 `DEFAULT_RELEASE_AGE_WINDOW_MS`）。

发布不满 24 小时的版本，`pnpm add` 会自动往 `minimumReleaseAgeExclude` 追加一条并打印 `Added 1 entry to minimumReleaseAgeExclude`，属正常行为，无需干预。

## 六、备份

```powershell
$d = $env:DSH_PROFILE_DIR
$bak = Join-Path $d ("_backup-before-plugin-update-" + (Get-Date -Format 'yyyyMMdd-HHmmss'))
New-Item -ItemType Directory -Path $bak -Force | Out-Null
foreach ($f in @('package.json','pnpm-lock.yaml','cordis.patch.yml','pnpm-workspace.yaml')) {
  Copy-Item -LiteralPath (Join-Path $d $f) -Destination (Join-Path $bak $f) -Force
}
```

## 七、安装

`plugin_manager install_bundle` 对已安装的包返回 `already-installed`，`nextStep` 提示先 `remove_bundle` 再装。`remove_bundle` 会连带丢弃 `cordis.patch.yml` 里该插件的配置行，升级场景不走这条路。

改用 pnpm 原地升级，与市场内部同一条路径：

```powershell
cd $env:DSH_PROFILE_DIR
pnpm add <pkg>@<version> --save-exact
```

一次一个包，逐个执行，每个包的结果单独记录。`--save-exact` 保证写回的是精确版本而非 `^` 范围。

## 八、核对

```powershell
# 三者一致
node_modules/<pkg>/package.json 的 version
pnpm-lock.yaml 中的解析版本
package.json 中的声明

# 配置未被改动
Get-FileHash cordis.patch.yml      # 与备份比对
Compare-Object (Get-Content 备份/package.json) (Get-Content package.json)   # 只有目标行变化

# lock 与 node_modules 一致
pnpm install --frozen-lockfile --dry-run    # 期望 "a real install would make no changes"
```

## 九、生效

```powershell
unlag_refresh
```

首次常返回「还在刷新，稍后再按一次」，换一个 `requestId` 再按。然后读 `~/.dsh/unlag-reload.log` 尾部确认：

| 日志 | 含义 |
|---|---|
| `<pkg> <新版本> loaded` | 新代码已装载 |
| `pending=0 newly not running=0 still stopped=0` | 无插件被拖成停用 |
| 无 `restart=package-moved` | 映射已落定，无需重启桌面端 |
| 出现 `restart=package-moved` | 需退出重开桌面端才生效 |

`served N plugins` 的 N 是刷新那一刻的中间态，逐包升级过程中会比最终值小。以两条为准：

- `plugin_manager list_plugins` 的 `total` 与升级前一致
- `package.json` 的 `dependencies` 里每个包的 `node_modules/<pkg>/package.json` 都存在

`plugin_manager list_bundles` 复核每个包的 `version` 与 `enabled`。

## 十、功能验证

按插件类型选验证手段，逐个跑一遍：

| 插件 | 验证 |
|---|---|
| 搜索类 | `free_search_test` 指定引擎跑一次 |
| UI 渲染类（GenUI） | `validate_dsh_ui` 提交一个小围栏，看 `status=valid` |
| 定时任务类 | `automation_list` 读回模型目录与任务列表 |
| 模型接入类（WorkBuddy 等） | `automation_list` 的 `models` 数组里确认该 provider 模型可枚举 |
| 其他 | 读 `node_modules/<pkg>/package.json`，确认 `main`/`exports` 指向的文件存在 |

## 十一、收尾

pnpm 升级可能留下暂存目录 `node_modules/*_pacquet-stage_*`。删除前先确认同名正常目录完好：

```powershell
$s = 'node_modules/@img/sharp-win32-x64'
Test-Path (Join-Path $s 'lib')      # 正常目录在，暂存目录才是残留
```

被进程占用的 dll 会报「访问被拒绝」，这类目录留在 `.ignored` 下不影响运行，重启桌面端后可删。

## 环境约束

本机 secWall（MWCCSvc）对受控目录的文件读取按进程白名单放行，`read`、`grep`、`Get-Content`、`rg` 可能返回 Access denied。改用 `cmd /c type "<绝对路径>"` 读取，写入不受此限。

pwsh 在 workspace-write 档可能起不来（exit code 3221225794），这类命令需要 danger-full-access。

`autoInstallPeers: false` 的 profile 会持续报 `missing peer @deepseek-ai/cordis`，cordis 由宿主提供，属既有状况，与升级无关。

## 回执

结束时给出：检查日期、宿主版本、node 版本、profile 路径、每个包的「实装 → 目标 → 结论」、验证结果、备份目录绝对路径，以及未处理的项（占用无法删除的文件、因不兼容停在旧版的包及其升级前提）。回滚方式：把备份目录的 `package.json` 与 `pnpm-lock.yaml` 拷回 profile，执行 `pnpm install`。
