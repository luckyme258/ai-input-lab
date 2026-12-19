# ai-input-lab

实验仓。主仓 `luckyme258/ai-input` 的**并行分叉**，起点是 `feat/t9-syllable-trie` 的
`e3033e2`（T9 音节树 + `t9_beam=24` 已完成，真机闭环通过）。

**这里的东西一律是实验性质**：可能推翻、可能删库、可能永远不合回主干。
主干要收的改动只会**按文件挑回**（`dict.zig` / `capi.zig` / 新增模块 / 对应测试），不做整分支合并。

## 这条分支要做什么

给九宫格连打补上「语言模型缺失」这一块——现在的分值只来自
`−log10(词频秩)` 求和，缺词与词之间的顺序信息，所以 `9923` 永远推不出「我想吃饭」。

三层递进：

| 层 | 内容 | 状态 |
|---|---|---|
| L1 字符 bigram | 前字→后字的搭配先验，`prior.bin` | 未实现 |
| L2 词级 bigram | 与分词对齐的转移先验 | 未排期 |
| L3 个人语料 prior | 本人作品/短消息抽出的 `personal.bin` | 未实现（接口已设计） |

设计见 [`docs/personal-prior.md`](docs/personal-prior.md)。

## 语料口径（硬性）

只收两类：

- **LCCC**（清华，HF 标注 MIT，微博口语对话）——通用口语先验主料
- **本人作品**（自己写的文章、自己发的短消息、导出的聊天）——个人先验

明确**排除**：B 站弹幕（用户协议 5.5(3) 禁止自动化抓取）、影视字幕与字幕组资源（版权）、
MagicData-RAMC（CC BY-NC-ND，禁商用禁演绎）、人民日报类官方书面语（口吻不符）。

原文语料一律不进 git（见 `.gitignore`），仓库里只允许出现派生计数与 `manifest.json`。

## 构建

引擎本体与主仓一致：

```bash
cd zig
zig build                 # debug
zig build test
zig build -Drelease=true  # release（评测必须用 release，debug 慢约 6 倍）
```

交叉编译 Android arm64 产物（供 deepkey 的 `native/ai/prebuilt/arm64-v8a/` 使用）：

```bash
zig build -Dtarget=aarch64-linux-android -Drelease=true --prefix zig-out-android
```

CI 见 `.github/workflows/lab.yml`：`build` + `test` + `android` 三档，Android 产物作为 artifact 上传。

## 出包方式

APK **不在本仓构建**，沿用 deepkey 那条链路：

1. 本仓 CI 交叉编译 `libaiime.so`
2. 下载 artifact，覆盖到 `E:\codes\deepkey\native\ai\prebuilt\arm64-v8a\`
3. `gh workflow run ci.yml --repo luckyme258/deepkey --ref <branch>`
4. `gh run download <id> -n deepkey-debug-apk -D <dir>`，`adb install -r`

本机不装 JDK / Android SDK / NDK。

## 当前状态

只有一个空壳分支：目录骨架 + 设计文档 + CI。**代码尚未动**，等方案定稿。
