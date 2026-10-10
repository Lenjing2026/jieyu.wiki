# 对话模板与特殊 token

模型只会"续写文本"；想让它**对话**，就必须按它训练时的格式把上下文拼出来。这件事由
`model_info.json` 里的几个特殊 token 键 + `pipeline.h` 的 `run_chat()` 完成。

## 特殊 token 键（由转换器挑，挑到哪个写哪个）


| 键                | 例（Qwen2.5）   | 例（DeepSeek-R1 蒸馏）      | 用途                     |
| ----------------- | --------------- | --------------------------- | ------------------------ |
| `message_start`   | `<|im_start|>`  | —                          | 轮次开始                 |
| `message_end`     | `<|im_end|>`    | —                          | 轮次结束（也是停止标记） |
| `text_end`        | `<|endoftext|>` | `</s>`                      | 停止标记                 |
| `user_start`      | —              | `<｜User｜>`                | DeepSeek 用户标记        |
| `assistant_start` | —              | `<｜Assistant｜>`           | DeepSeek 助手标记        |
| `turn_end`        | —              | `<｜end▁of▁sentence｜>`   | DeepSeek 轮次结束        |
| `bos_text`        | —              | `<｜begin▁of▁sentence｜>` | 开头要补的 BOS 字符串    |

装载时这些字符串会 `add_special_token()` 注册进分词器（encode 整块识别），
`<｜User｜>` / `<｜Assistant｜>` / 结束标记同时被登记为**输出停止标记**。

## 两种模板怎么拼

### Qwen 系（`message_start == "<|im_start|>"`）

```
<|im_start|>system
{系统提示}<|im_end|>
<|im_start|>user
{问题}<|im_end|>
<|im_start|>assistant
```

`run_chat` 每次把历史轮次（最多 8 轮）拼在系统提示之后，最后接一行 `assistant` 头，
模型从那里往后生成，遇到 `<|im_end|>` 停。

### DeepSeek-R1 系（词表里有 `<｜User｜>` + `<｜Assistant｜>`）

```
<｜begin▁of▁sentence｜>{系统提示}<｜User｜>{问题}
<｜Assistant｜>
{回答}<｜end▁of▁sentence｜><｜User｜>{下一问}
<｜Assistant｜>
```

即：`BOS + 系统提示` 打头，用户轮是 `<｜User｜>文本\n`，助手轮是 `<｜Assistant｜>\n回答`，
轮与轮之间用 `<｜end▁of▁sentence｜>` 分隔（它同时就是 eos，生成时自然会停）。

> DeepSeek 的标记字符是 `｜`(U+FF5C) 和 `▁`(U+2581)，转换器源码里用十六进制转义写死，
> 靠"词表里有没有这两个 token"来判断模板族，不靠猜架构名。

## 停止条件

生成过程中任一命中即停，并**从标记处把已输出的文本截掉**：

1. EOS id（`tokenizer.eos_id()`，对 DeepSeek 就是 `<｜end▁of▁sentence｜>`）；
2. 输出里出现 `message_end` / `text_end` / `user_start` / `assistant_start` / `turn_end` 任一标记字符串；
3. 上下文满或达到 `[最多生成]`。

第 2 条里 `user_start` / `assistant_start` 的作用：如果模型生成到一半开始"接演下一轮"
（自己写 `<｜User｜>…` 继续编），会立刻停下——这就是"自言自语"问题的兜底。

## 为什么会有"自言自语"？

**根因是没有模板**：如果模型不知道自己在"对话"，它会当成普通文本接着写——
写一段回答、再自己写下一句提问、再回答……看起来就像自言自语。

`deepseek-r1:1.5b` 刚转过来时就是这样（`message_start/end` 都没匹配到，走的是纯续写）。
补上 DeepSeek 模板键 + `run_chat` 的 DeepSeek 分支之后：问"用一句话介绍你自己。"
得到正常的：

```
您好！我是由中国的深度求索（DeepSeek）公司开发的智能助手DeepSeek-R1。…
```

## R1 的"思考段"

DeepSeek-R1 蒸馏模型回答前会先输出一段推理，**以 `</think>` 收尾**，之后才是正式回答。
这是模型的正常行为，引擎不会把它藏起来——所以 `-run` 里看到"先一大段分析、再重复一遍答案"是正常的，
不是自言自语。想只看正文，可以在回调里做"`</think>` 之前的先不回显"。

## base 模型会怎样

`source_name` 或目录名里含 `base` 会被识别为 base（预训练）模型：打印警告并**关闭**对话模板。
base 模型本来就不会对话，只会续写，拿它聊天会觉得"答非所问/失忆"，换 instruct 版本即可。

## 加新模板族

1. `gguf_convert.h`：在挑特殊 token 的地方加你的候选（写进 `model_info.json`）；
2. `pipeline.h`：在 `run_chat()` 里加一个拼装分支（参考 `ds` 分支），并决定哪些标记进停止表；
3. 自测里加一条"模板拼装 = 手拼字符串"的用例（可选但推荐）。