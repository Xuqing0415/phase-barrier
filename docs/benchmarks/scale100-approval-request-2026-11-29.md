# Scale-100 批准申请：隔离诊断与恢复工具适配

日期：2026-11-29。申请状态：**待明确批准，当前不执行**。本轮获准的第二次现场归档、只读审阅和文档提交已完成；下列诊断和适配实施尚未获准。它们都不包含正式恢复、模型调用或官方评分。

## 1. 归档及当前事实

第二次完整归档位于正式运行根的同级目录：

`.pytest_tmp/scale100_20261114_recovery_archive_20261129T114648Z_grade_failure`

- 覆盖完整运行根，1,345个文件、30,244,606字节，源/副本SHA256一致；含CSV、旧/当前launch、halt、第一次错误、两个attempt、原始Agent与评分证据、日志、索引、小时留档及lock文件。
- 另保存74个原执行工作区快照文件（70冻结文件加4个清单/协议文件）及6个控制脚本。归档时间不是停机时间；真实停止时间为2026-11-14T15:29:43.269812Z（北京时间23:29:43）。
- `archive_verification.json` SHA256：`eb1f24a3af953d4edf8bfb056d81bc6d0b60bee212f58bf8821f9272da2ff7b7`；`manifest.sha256`及逐文件记录保存在本机归档。公开摘要见[归档证明](../audits/scale100-second-halt-archive-2026-11-29.json)。
- 首次复制触发Windows长路径限制，在同一副本中使用扩展路径补全并重新核对全部文件。未删除任何源文件，归档不位于源目录内，避免递归包含。源现场没有可复制的`.tmp`/`.rej`文件；日志中提到的容器内`.rej`不能冒充已取回的文件。
- 当前仍为98项官方评分、49个完整配对、1条评分故障；剩余102项评分已包含该故障项。记录中的运行器、监督器、小时观察器均已退出。

独立行为审阅见[38个夹具删除定性](pylint-4661-fixture-deletion.md)。已确认门禁负向语法误阻断与Agent移走夹具推进阶段的时序；38路径与私有test_patch直接修改路径无交集，间接依赖和补丁应用失败的直接原因仍待验证。baseline未评分，不能作为成功/失败对照。

## 2. 申请A：隔离补丁应用诊断

### 边界及固定输入

申请只启动短生命周期诊断容器，应用**未经修改**的已归档Agent补丁，保存四种命令的完整stdout、stderr、退出码、起点/结束树状态及`.rej`。不调模型、不跑pytest、eval.sh、官方评分器、分类器或统计，不挂载运行根/私有数据/gold/凭据，不修改正式镜像标签、起点证明或实验状态。

| 项目 | 固定值/约束 |
| --- | --- |
| 原标签 | `logicstar/sweb.eval.x86_64.pylint-dev_1776_pylint-4661:latest` |
| 已审计Docker image ID | `sha256:383af8a360ac6a5fdd72527bfa0acec47800c2c5e08bd4f1b6380a41034a9ea0` |
| base_commit | `1d1619ef913b99b06647d2030bddff4800abdf63` |
| 原镜像prepared HEAD | `a2861b2e5371c47e058fdc2bf1b9d42c30ce5c6b` |
| 原HEAD及base的共同tree | `e39429f9c08dd3fc5aa99f250b4a399d5385b46e` |
| 补丁SHA256 | `55eb37000c3e809c97b86734ce0c61c1d70df125c5e7dce42dd8c783b4b81d36` |
| 宿主输入/输出 | 运行根外新建`.pytest_tmp/pylint_diag_<实际UTC时间>/input`和四个独立输出目录；不覆盖旧诊断 |
| 网络及挂载 | `--network none --pull never`；只读挂载输入，单次方法输出目录读写；不注入环境凭据，不挂载Docker socket |

执行前仅查询Docker状态及本地image inspect，核对上述ID、原来源记录RootFS。缺失/不一致则停止，不自动pull、导入、重建或启动Docker服务。不能只信`latest`。容器内先核对原HEAD/tree/工作树，任一差异停止。

### 拟执行命令（PowerShell规格，尚未执行或生成脚本文件）

批准后才在宿主创建诊断目录，将归档补丁复制到input并再次验SHA256；这一步不修改原补丁。以下变量`$diagInput`和`$diagOutputRoot`分别指该新目录的input和output，必须先核对绝对路径在新诊断根内。使用4个全新容器，避免前一次失败留下的部分应用污染后一次；不按用户草图在同一工作树连续叠加四次应用。

```powershell
$diagImage = 'sha256:383af8a360ac6a5fdd72527bfa0acec47800c2c5e08bd4f1b6380a41034a9ea0'
$diagCommand = @'
set -u
cd /testbed || exit 90
git rev-parse HEAD > /output/image-head.txt
git rev-parse 'HEAD^{tree}' > /output/image-tree.txt
git rev-parse '1d1619ef913b99b06647d2030bddff4800abdf63^{tree}' > /output/base-tree.txt
git status --porcelain=v1 --untracked-files=all > /output/image-status.txt
test "$(cat /output/image-head.txt)" = a2861b2e5371c47e058fdc2bf1b9d42c30ce5c6b || exit 91
test "$(cat /output/image-tree.txt)" = e39429f9c08dd3fc5aa99f250b4a399d5385b46e || exit 92
test "$(cat /output/base-tree.txt)" = e39429f9c08dd3fc5aa99f250b4a399d5385b46e || exit 93
test ! -s /output/image-status.txt || exit 94
test "$(sha256sum /input/model_patch.diff | cut -d ' ' -f1)" = 55eb37000c3e809c97b86734ce0c61c1d70df125c5e7dce42dd8c783b4b81d36 || exit 95
# 只在一次性容器中切到指定base，先记录image原始状态；两者tree必须一致。
git checkout --detach 1d1619ef913b99b06647d2030bddff4800abdf63 > /output/checkout.stdout.log 2> /output/checkout.stderr.log || exit 96
git rev-parse HEAD > /output/start-head.txt
git rev-parse 'HEAD^{tree}' > /output/start-tree.txt
git status --porcelain=v1 --untracked-files=all > /output/start-status.txt
test "$(cat /output/start-tree.txt)" = e39429f9c08dd3fc5aa99f250b4a399d5385b46e || exit 97
test ! -s /output/start-status.txt || exit 98
case "$1" in
  verbose) git apply --verbose /input/model_patch.diff > /output/apply.stdout.log 2> /output/apply.stderr.log; rc=$? ;;
  threeway) git apply --verbose --3way /input/model_patch.diff > /output/apply.stdout.log 2> /output/apply.stderr.log; rc=$? ;;
  reject) git apply --verbose --reject /input/model_patch.diff > /output/apply.stdout.log 2> /output/apply.stderr.log; rc=$? ;;
  patch) patch --batch --forward --fuzz=5 -p1 -i /input/model_patch.diff > /output/apply.stdout.log 2> /output/apply.stderr.log; rc=$? ;;
  *) exit 99 ;;
esac
printf '%s\n' "$rc" > /output/apply.exit-code.txt
git status --porcelain=v1 --untracked-files=all > /output/end-status.txt
git diff HEAD --stat > /output/end-diff-stat.txt
find . -type f -name '*.rej' -print0 > /output/reject-paths.bin
tar --null -T /output/reject-paths.bin -cf /output/rejects.tar 2> /output/reject-export.stderr.log
exit "$rc"
'@
foreach ($diagMethod in @('verbose','threeway','reject','patch')) {
    $diagOutput = Join-Path $diagOutputRoot $diagMethod
    New-Item -ItemType Directory -Path $diagOutput -ErrorAction Stop | Out-Null
    # 执行包装器须为每个容器记录唯一name/cid及180秒超时；超时仅停止该诊断容器。
    docker run --rm --network none --pull never --entrypoint /bin/bash `
      --mount "type=bind,source=$diagInput,target=/input,readonly" `
      --mount "type=bind,source=$diagOutput,target=/output" `
      $diagImage -c $diagCommand _ $diagMethod
    $LASTEXITCODE | Set-Content -LiteralPath (Join-Path $diagOutput 'docker.exit-code.txt') -Encoding utf8
}
```

该命令规格在一次性容器中应用补丁，**会修改诊断容器的工作树**，并非容器内完全只读；对正式实验和归档输入只读。实际执行包装器的唯一name/cid、超时、Docker命令参数转义须在获准后实现和核对，当前没有执行上述块。诊断产物留在本地，公开只提交脱敏结论与哈希，不上传原始补丁或gold。

切换到base会改变HEAD身份，即使tree相同也须在报告中标明，因此诊断不能冒称逐项复现原harness。若诊断与原日志不一致，先报告差异，再申请保留原prepared HEAD的额外对照或真实harness命令链诊断；不自动扩展范围。

### 预期输出与判定边界

- 每种命令独立的stdout/stderr/退出码、原镜像和base树状态、结束工作树及全部可取回`.rej`；对失败hunk关联具体文件，区分缺文件、上下文、编码、索引、应用命令与起点差异。
- `corrupt patch`支持格式问题，但须定位具体补丁字节；`does not exist in index`支持路径/索引不匹配，不能只凭这句话证明由38个删除导致。删除diff在干净起点可能合法，必须结合失败hunk。
- 全部成功而原harness失败仅表明差异尚未复现，需核对命令链、HEAD、环境、索引及日志缺口；不能直接宣告C类环境已证实。baseline未评分的事实保持不变。
- 输出只形成诊断结论和处置候选；不批准补评分、改补丁、重跑、排除样本、生成resume2或恢复。

## 3. 申请B：隔离工作区适配实现与测试

该申请与A分开审批。拟按[适配设计](scale100-recovery-adapter-design.md)实施以下范围：

1. 扩展`scale100_classify_existing.py`的真实`grade_infra_failure`与`model_call_error`原因审阅：候选动作与批准状态分开；有可信Agent补丁仅能形成补评分候选，无补丁也须外部中断证据，不自动rerun/excluded。
2. `scale100_recovery.py`从真实归档halt读取原因及SHA256，区分评分任务和被连带停止Agent；保留第一次中断账本，不再硬编码PermissionError，成本排除保持独立审阅。
3. 只在运行根外的隔离代码工作区实施。当前承载冻结控制脚本的工作区也不原位改写；优先另建隔离worktree，保留原70文件、6脚本及两个attempt现场。
4. 保存的真实halt只读派生脱敏fixture，在`SIMULATION_ONLY`合成目录测试分类、原因映射、任务/容器/停止事件关联、成本去重、矛盾证据阻断、已评分保护及仅评分不调Agent。没有有效批准应拒绝，拒绝时正式根无写入。
5. 测试/模拟只使用合成结果及独立模拟进程，真实模型和官方评分调用为0；不得读取生产gold进行模拟。基线也失败不得仅凭布尔值误判环境原因。
6. 推送适配代码并等待公开CI。B批准只覆盖实现/测试/模拟/CI，**不包括对正式运行根调用分类器主入口、新计划生成或resume**；这些须在诊断、处置和适配审阅后再次明确批准。

## 4. 待批准处置表

| 对象 | 候选 | 当前结论 |
| --- | --- | --- |
| Pylint-4661 gated | 原补丁仅补评分/新Agent/其他处置 | 不定案；等待诊断、strict及评分契约审阅与明确批准，不修补丁、不记unresolved、不自动重采样 |
| Pylint-4661 baseline | 新attempt | 不定案；任务与halt中`0a8b80d3e343`的关联待确认，不推算缺失耗时 |
| Pylint-4661整对 | 主P90是否排除 | 不定案；须外部中断证据与批准，不因此删预注册解决率样本 |
| Django-11999 / 12155 | 维持既定草案 | 收尾完整审阅；保留原Agent/补评分区别及12155主P90整对排除 |

## 5. 等待指示

请明确批准A、B或限定其中范围后再执行。批准A/B不自动批准恢复；若只批准A，则B继续仅为设计。批准前不执行任何容器、模型、评分器或分类器；不改恢复代码、原始现场、冻结输入，不生成正式成本文件、全量核验或统计，不打tag/release。文档提交的CI全绿只确认记录通过检查，不能替代这些授权和实验验收。
