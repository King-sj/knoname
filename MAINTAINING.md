# 维护说明

本仓库是 [libnoname/noname](https://github.com/libnoname/noname) 的个人维护版本：在上游基础上维护自己的改动，同时持续跟进上游更新。

## 仓库结构

| Remote | 地址 | 用途 |
| --- | --- | --- |
| `upstream` | `libnoname/noname` | 上游，**只读**（push 已设为 `DISABLE`） |
| `origin` | `King-sj/knoname` | 本仓库，只推这里 |

| 分支 | 用途 |
| --- | --- |
| `main` | 上游镜像。只做 fast-forward，**不放任何自己的改动** |
| `custom` | 自己的版本，所有改动都在这里 |

`main` 保持与上游完全一致，是为了让 `git diff main..custom` 永远只显示「我改了什么」，也为了让同步永远是一次干净的快进。

自查改动一律以 `main` 为基准。`git diff upstream/main..custom` 只在 custom 已 rebase 到最新上游时才与之等价；一旦 custom 落后于上游（还没同步），上游那几个新提交会被**反向**显示成「我删掉了这些代码」，凭空多出一批并不存在的改动。

## 日常：同步上游

```bash
git fetch upstream
git checkout main
git merge --ff-only upstream/main      # 拉上游更新
git push origin main                   # 备份到自己的远程

git checkout custom
git rebase main                        # 把改动重放到新版之上
git push --force-with-lease origin custom
```

两个要点：

- `--ff-only` 是护栏。一旦 `main` 上不小心有了自己的提交，它会直接报错拦住，而不是悄悄生成一个合并提交。
- rebase 之后推送 `custom` 必须用 `--force-with-lease`（历史被重写了）。不要图省事用 `--force`——`--force-with-lease` 会在远程存在你尚未拉取的提交时拒绝推送。

## 冲突处理

仓库已开启 `rerere`（`rerere.enabled` + `rerere.autoupdate`），同一个冲突只会让你解一次，之后的同步会自动复用上次的解法。

冲突时手动解决后：

```bash
git add <冲突文件>
git rebase --continue
```

想中途放弃：`git rebase --abort`。

## 新增内容放在哪

**优先写成扩展**，放在 `apps/core/extension/<扩展名>/`：

- 最简参考：`apps/core/extension/boss/extension.js`（单文件形式）
- 模板：`scripts/extension-template/`（`default` 与 `vue` 两套，TypeScript + vite）

扩展是仓库里的一批**新目录**，同步上游时属于纯新增，不会产生冲突，是改动时最省心的一种形式。

不过 `apps/core/.gitignore` 对扩展是**白名单**式的：`extension/**` 整体忽略，再逐个放行。上游那 8 个扩展写的是 `!extension/<扩展名>/**` 一条，但**这一条对新建目录不起作用**——父目录被 `extension/**` 排除后，Git 不会再进入该目录，子文件的 `!` 规则也就无从匹配（`git check-ignore -v` 会显示命中 `extension/**`）。自建扩展要进版本控制，得写**两条**：

```
!extension/<扩展名>/
!extension/<扩展名>/**
```

第一行重新包含目录本身，第二行放行目录内容。`apps/core/extension/freeguozhan/` 按这个写法加入，`apps/core/extension/十周年UI/` 未加白名单，因而不在本仓库的版本控制之内，也不会随 `origin` 备份，它的备份需要另行安排。

确实需要改上游源码时，改动尽量集中在一处，并记录到下面的清单里，方便同步冲突时判断取舍。

## 改动清单

| 文件 / 目录 | 改动 | 原因 |
| --- | --- | --- |
| `apps/core/game/config.json` | 默认启用的武将包只保留一部分，另加入 `bingshi`（势赵云、势小乔在该包）；`extensions` 默认启用十周年UI、freeguozhan | 个人游玩偏好 |
| `apps/core/.gitignore` | 新增 `!extension/freeguozhan/` 与 `!extension/freeguozhan/**` 两条白名单 | 让自建的自由国战扩展进入版本控制 |
| `apps/core/character/collab/skill.js`<br>`apps/core/character/collab/translate.js` | 魂五虎（虎翼）：技能实现与描述；回合结束时改为弃置任意个以此法获得的技能，再从亮出的牌堆顶 X+2 张中选择 X 张获得 | 个人对技能效果的调整 |
| `apps/core/character/collab/skill.js`<br>`apps/core/character/collab/translate.js` | 经典吴懿（奔袭）：获得的技能永久保留、至多同时 5 个；弃技摸牌限回合开始前、出牌阶段与弃牌阶段结束时，已满 5 个时须弃一个才能收下新的（也可弃新技能放弃获得） | 个人对技能效果的调整 |
| `apps/core/character/xianding/skill.js` | 谋骆统（抗明）：无法对使用者使用的牌改为对自己使用 | 修复这类牌选不了、用不出的问题 |
| `apps/core/character/xianding/skill.js`<br>`apps/core/character/xianding/translate.js` | 神邓艾（险进）：激活副区域的条件改为按伤害点数累计 | 个人对技能效果的调整 |
| `apps/core/character/newjiang/skill.js`<br>`apps/core/character/newjiang/translate.js` | 新杀荀彧荀攸（智囊）：改为从三个候选技能中选一个获得；苟渚：失去锁定技时若体力值已满，改为摸两张牌 | 个人对技能效果的调整 |
| `apps/core/character/bingshi/skill.js`<br>`apps/core/character/bingshi/translate.js` | 势赵云（武翊）：使用或打出过的基本牌、失去的手牌中的基本牌都计入牌名（技能、转换技视为使用或打出的也算） | 个人对技能效果的调整 |
| `apps/mobile/native/android/app/src/main/java/com/libnoname/noname/MainActivity.kt` | 系统栏 behavior 设为 `BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE`（滑动唤出后临时显示、随即自动隐藏） | 默认 behavior 下滑动唤出的系统栏会一直挡住 WebView |
| `apps/mobile/native/android/app/build.gradle.kts` | versionCode/versionName 取构建时刻 | 每次构建版本号递增，可直接覆盖安装 |
| `apps/mobile/scripts/build-android.ts` | Windows 下用绝对路径调用 `gradlew.bat` | 本机 cmd 设了 `NoDefaultCurrentDirectoryInExePath=1`，裸文件名不再搜索当前目录 |

`apps/core/extension/` 下的自建扩展不在此列——它们默认被 gitignore 忽略，见上一节。

查询当前改动全貌：

```bash
git diff main..custom
```

## 新机器初始化

clone 之后需要手动补几项本地配置（它们不进版本库）：

```bash
git remote set-url --push upstream DISABLE   # 禁止误推上游
git config rerere.enabled true
git config rerere.autoupdate true

# 本地第三方目录不进版本库，需自行 clone 后忽略
echo "3rd/" >> .git/info/exclude
```

`3rd/` 下放的是独立仓库的 clone（例如 decadeUI），它们有自己的 git 历史，不纳入本仓库管理。

## 给上游提 PR

如果某个改动对上游也有价值，从 `custom` 里挑出来单独提：

```bash
git fetch upstream
git checkout -b fix/xxx upstream/main
git cherry-pick <sha>            # 从 custom 挑出对应提交
git push origin fix/xxx
```

然后在 GitHub 上向 `libnoname/noname` 发起 PR。

## 仓库体积与推送限制

本仓库约 2.52 GiB（含上游全部历史与游戏资源），从零重建远程仓库时有两个限制要处理。

**单次 push 的 pack 上限是 2 GiB**，一次性推送会直接失败：

```
remote: fatal: pack exceeds maximum allowed size (2.00 GiB)
```

解法是从旧到新分批推送——服务器收到前一段的对象后，后一段只需传增量，每批的 pack 都远低于上限：

```bash
N=$(git rev-list --count main)
for p in 25 50 75 100; do
  idx=$(( N * p / 100 ))
  sha=$(git rev-list --reverse main | sed -n "${idx}p")
  git push origin "$sha:refs/heads/main"
done
```

中途某段失败只需重跑该段，服务器上已推成功的那部分对象会保留，不会白传。

**`noname-server.exe` 最大的一个版本约 86 MB**（`scripts/noname-server.exe`，历史里另留有 67 MB、80 MB 等多个旧版本），超过 GitHub 建议的 50 MB，但低于 100 MB 的硬限制——余量只有 14 MB，往历史里再加大文件前先掂量一下。推送时会收到 `GH001: Large files detected` 警告，属于正常现象，忽略即可——上游仓库同样如此，也没有使用 LFS。
