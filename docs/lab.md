# 实验仓说明（ai-input-lab）

本仓是 `luckyme258/ai-input` 的**并行实验分叉**，起点 `feat/t9-syllable-trie` 的 `e3033e2`
（T9 音节树 + `t9_beam=24`，真机闭环已通过）。

这里的东西一律实验性质：可能推翻、可能删库、可能永远不合回主干。
主干只**按文件挑回**（`dict.zig` / `capi.zig` / 新模块 / 对应测试），不做整分支合并。

## 方向

九宫格连打现在缺的是**词与词之间的顺序信息**（语言模型），不是权重系数。
分三层递进：

| 层 | 内容 | 状态 |
|---|---|---|
| L1 字符 bigram | 前字→后字搭配先验，产出 `prior.bin` | 未实现 |
| L2 词级 bigram | 与分词对齐的转移先验 | 未排期 |
| L3 个人语料 prior | 本人作品/短消息抽出的 `personal.bin` | 未实现（接口已设计） |

设计细节见 [`personal-prior.md`](personal-prior.md)。

## 语料口径（硬性）

只收两类：**LCCC**（HF 标注 MIT，微博口语对话）与**本人作品**（自写文章、自发短消息、导出聊天）。

明确排除：B 站弹幕（用户协议 5.5(3) 禁止自动化抓取）、影视字幕与字幕组资源（版权）、
MagicData-RAMC（CC BY-NC-ND，禁商用禁演绎）、人民日报类官方书面语（口吻不符）。

原文语料不进 git，仓库里只允许出现派生计数与 `manifest.json`。

## 构建

```bash
cd zig
zig build                 # debug
zig build test
zig build -Drelease=true  # release；评测必须用 release（debug 慢约 6 倍）
```

Android arm64 交叉编译：

```bash
zig build -Dtarget=aarch64-linux-android -Drelease=true --prefix zig-out-android
```

## 出包方式

APK 不在本仓构建，沿用 deepkey 那条链路：

1. 本仓 CI 交叉编译 `libaiime.so`
2. 下载 artifact，覆盖 `E:\codes\deepkey\native\ai\prebuilt\arm64-v8a\`
3. `gh workflow run ci.yml --repo luckyme258/deepkey --ref <branch>`
4. `gh run download <id> -n deepkey-debug-apk -D <dir>`，`adb install -r`

本机不装 JDK / Android SDK / NDK。
