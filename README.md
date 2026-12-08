# DSH 插件升级技能包

给 DeepSeek Harness 用的两个配套技能：先查有哪些插件该升（只读），再动手升（改 profile）。

| 技能 | 作用 | 是否改本机 |
|---|---|---|
| `dsh-plugin-update-audit` | 检查已装插件有没有新版、修了什么、值不值得马上升 | 否，纯只读 |
| `dsh-plugin-upgrade` | 把插件升到 npm 最新版，含备份、升级、生效、验证 | 是，改 profile |

两者接续使用：`update-audit` 出结论，`upgrade` 落地。

## 一键安装

在目标电脑的 DSH 会话里，把下面这段话发给 Agent：

```
从 https://github.com/1938321675/dsh-plugin-skills 拉取技能包，
把 skills 下的两个目录复制到 %USERPROFILE%\.dsh\skills\，
复制前先确认这两个目录已存在就备份，完成后列出安装结果。
```

Agent 会执行等价于下面几行的操作：

```powershell
$tmp = Join-Path $env:TEMP ('dsh-plugin-skills-' + (Get-Date -Format 'yyyyMMddHHmmss'))
git clone --depth 1 https://github.com/1938321675/dsh-plugin-skills.git $tmp
$dst = Join-Path $env:USERPROFILE '.dsh\skills'
Get-ChildItem (Join-Path $tmp 'skills') -Directory | ForEach-Object {
  $target = Join-Path $dst $_.Name
  if (Test-Path $target) { Copy-Item $target "$target.bak-$(Get-Date -Format 'yyyyMMdd-HHmmss')" -Recurse }
  Copy-Item $_.FullName $dst -Recurse -Force
}
Remove-Item $tmp -Recurse -Force
```

装完重启 DeepSeek Harness，或在会话里说「刷新插件」让技能目录重新扫描。

## 验证装好了

新开会话问一句：

```
现在有哪些技能能用来升级插件？
```

Agent 应当能说出 `dsh-plugin-update-audit` 和 `dsh-plugin-upgrade`，并区分一个是只读检查、一个是实际升级。技能没被识别时，检查：

- 目录名是否与 `SKILL.md` 里 `name:` 字段一致（`dsh-plugin-upgrade` / `dsh-plugin-update-audit`）
- `SKILL.md` 是否直接放在技能目录下，而不是多套了一层
- 文件是否为 UTF-8，`---` frontmatter 是否完整

## 技能内容

### dsh-plugin-update-audit（只读）

输出一份优先级清单：

- **优先更新**：凭据、访问控制、数据完整性、崩溃或核心功能中断相关的修复
- **近期更新 / 按需**：稳定性修复排前，局部体验与新功能可按需
- **停用 / 不兼容**：给出兼容的版本，不建议绕过宿主门槛

结论放最前，交代检查日期、宿主版本、覆盖数量，并声明有没有改动本机。

### dsh-plugin-upgrade（实际升级）

十一步流程：

1. 定位环境（`DSH_PROFILE_DIR`、`DSH_INSTALL_DIR`）
2. 三处交叉核对实装版本：`package.json` / `pnpm-lock.yaml` / `node_modules`
3. 兼容性对照四处：`engines.dsh`、`peer @deepseek-ai/dsh`、其他 peer、`engines.pnpm`，外加 `engines.node`
4. 最新版不兼容时，列全版本对比表回退到最高兼容版
5. 最小发布年龄窗口（默认 24 小时）
6. 备份四个清单文件
7. `pnpm add <pkg>@<version> --save-exact` 原地升级
8. 核对三者一致、配置哈希不变、lock 与 `node_modules` 同步
9. `unlag_refresh` 生效，读日志判读
10. 按插件类型做功能验证
11. 清理 pnpm 暂存目录

## 两处值得留意的判断

**为什么不用 `plugin_manager install_bundle`**

对已装的包它返回 `already-installed`，`nextStep` 提示先 `remove_bundle` 再装。而 `remove_bundle` 会连带丢弃 `cordis.patch.yml` 里该插件的配置行，因为这些行按 entryId 绑定。升级场景走 pnpm 原地改版本，配置一条不动。

**为什么最新版常常装不上**

插件作者收紧门槛时会同时动两处：`engines.node` 和 `peerDependencies['@deepseek-ai/dsh']`。有的包根本不声明 `engines.dsh`，只把宿主门槛写在 peer 里，只查 `engines.dsh` 会误判成「无要求」。遇到这种情况要查全版本历史，找三项同时满足的最高版，并向用户确认停在哪个版本。

实例：`@linxin666/dsh-pet` 的 0.4.23 要求 node `^24.22.3 || >=26.13.1`、peer 宿主 `>=0.2.3-alpha.4`，在 node 24.20.0 + 宿主 0.2.2-rc.5 的机器上两条都不满足，取 0.4.22。

## 环境要求

| 项 | 要求 |
|---|---|
| DeepSeek Harness | 0.2.x |
| pnpm | 有即可，与插件声明的 `engines.pnpm` 不符时以两版一致为放行标准 |
| Node | 视插件 `engines.node` 而定 |
| 网络 | 能访问 npm registry |

技能里描述的具体版本号、默认值（如 24 小时发布年龄）取自编写时的环境，换了宿主版本后按实际重新核对。

## 环境相关的注意事项

技能正文里有几段是与具体机器环境绑定的处理办法，换机器时按实际情况调整：

- secWall 加密环境下 `Get-Content` / `rg` 可能被拒，改用 `cmd /c type`
- Desktop 版 `DSH_INSTALL_DIR` 落在 `app.asar` 内部，需要能读 asar 的文件工具
- `autoInstallPeers: false` 的 profile 会持续报 `missing peer @deepseek-ai/cordis`，属既有状况

这些都是「遇到了怎么办」，不是前置条件。非上述环境可以忽略。

## 回滚

`upgrade` 每次执行前会把 `package.json`、`pnpm-lock.yaml`、`cordis.patch.yml`、`pnpm-workspace.yaml` 复制到 `_backup-before-plugin-update-<时间戳>/`。要回滚：

```powershell
$bak = '<备份目录绝对路径>'
Copy-Item "$bak\package.json" $env:DSH_PROFILE_DIR -Force
Copy-Item "$bak\pnpm-lock.yaml" $env:DSH_PROFILE_DIR -Force
cd $env:DSH_PROFILE_DIR
pnpm install
```

然后刷新生效。

## 目录结构

```
dsh-plugin-skills/
├── README.md
├── LICENSE
└── skills/
    ├── dsh-plugin-upgrade/
    │   └── SKILL.md
    └── dsh-plugin-update-audit/
        └── SKILL.md
```

## 许可

MIT
