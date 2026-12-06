<!-- Generated from ../source-html/chapter-10.html; do not edit independently. -->

# 试试魔搭 Notebook，把模型放到云端 GPU 上跑

笔记本上的模型跑起来了，想试更大的模型，或者做一次图片生成，却不一定有合适的硬件。还可以把计算放到云端，让服务器来承担这些工作。

<p></p>

这里继续使用魔搭 Notebook，在浏览器里连接云端 GPU 实例，下载模型并执行代码。页面开在自己的电脑上，模型运行在连接的云端实例里。

<p></p>

这一章做两个实验。先用 Qwen3.5-0.8B 进行文本分类判断一句商品评价是正面、负面还是中性，再用 Z-Image-Turbo 把一段文字描述变成图片。两个实验都在云端 GPU 上运行。

<p></p>

<strong>其他云服务器资源，我们会后续补充。</strong>

<p></p>

<a id="c10-s1"></a>

## 打开 Notebook，连接 GPU 实例

从魔搭模型页面进入“Notebook 快速开发”，再点击“连接运行时”，选择 GPU 实例。Notebook 的页面操作可以参照【30 分钟带你快速看到第一个结果】。

<p></p>

连接后，可以在 Notebook 的代码单元格里运行 `!nvidia-smi`，看看当前实例用的是哪张显卡。下面的示例运行在 NVIDIA A10 上。

<p></p>

<a id="c10-s2"></a>

## 先试试 LLM，判断一句评价是正面、负面还是中性

先用 `Qwen/Qwen3.5-0.8B` 做一次情感分析。我们给模型一条电脑的购物评价，让它只回答“正面”“负面”或“中性”。

在 Notebook 里运行下面的代码。`device_map="cuda"` 会把模型加载到 GPU 上，`enable_thinking=False` 让模型直接给出分类结果。

```python
from modelscope import AutoModelForCausalLM, AutoTokenizer

model_name = "Qwen/Qwen3.5-0.8B"
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype="auto",
    device_map="cuda",
)
print(f"模型所在设备: {model.device}")
tokenizer = AutoTokenizer.from_pretrained(model_name)

# 要分类的评价
prompt = (
    "这个电脑包装非常精致，拆开后背板上面的金属质感丝印很高级。"
    "配上 5090 显卡，无论是本地跑模型还是玩 3A 大作都非常顺畅。"
)

messages = [
    {
        "role": "system",
        "content": (
            "你是一个文本情感分类专家。请将以下用户评价分类为【正面】、【负面】或【中性】。"
            "仅输出这三个词之一，不要包含任何解释、标点或额外文字。"
        ),
    },
    {"role": "user", "content": prompt},
]
text = tokenizer.apply_chat_template(
    messages,
    tokenize=False,
    add_generation_prompt=True,
    enable_thinking=False,
)
model_inputs = tokenizer([text], return_tensors="pt").to(model.device)

generated_ids = model.generate(
    **model_inputs,
    max_new_tokens=512,
    do_sample=True,
)
generated_ids = [
    output_ids[len(input_ids):] for input_ids, output_ids in zip(model_inputs.input_ids, generated_ids)
]

response = tokenizer.batch_decode(generated_ids, skip_special_tokens=True)[0]
print("response:", response)
```

这次运行输出如下。`cuda:0` 表示模型加载到了当前实例的第一张可见 GPU 上，模型给出的分类是“正面”。

```text
模型所在设备: cuda:0
response: 正面
```

想再试一次，可以把 `prompt` 换成“今天的电影真难看，浪费时间。”，看看模型会给出什么结果。

<a id="c10-s3"></a>

## 接着用扩散模型，把文字描述变成图片

使用 [Tongyi-MAI/Z-Image-Turbo](<https://www.modelscope.cn/models/Tongyi-MAI/Z-Image-Turbo>) 模型演示如何在 GPU 上加载模型，完成图片生成任务。

继续在云端 GPU 实例的 Notebook 里操作。

按照模型卡片，需要在终端安装最新版 diffusers。

```text
!pip3 install git+https://github.com/huggingface/diffusers
```

安装完成：

![正文配图](<../../assets/manuscript-20260914/c10-187e1d063093cf.webp>)

模型加载及推理代码如下：

```python
import torch
from modelscope import ZImagePipeline

# 1. 模型加载
pipe = ZImagePipeline.from_pretrained(
    "Tongyi-MAI/Z-Image-Turbo",
    torch_dtype=torch.bfloat16,
    low_cpu_mem_usage=False,
)
pipe.to("cuda")
print(f"模型所在设备: {pipe.device}")

prompt = "一位年轻的中国女子，身着一袭红色汉服，衣袂间绣满精致繁复的纹样。她的妆容精致无瑕，额间一抹红色花钿，更添几分古典风韵。高耸的发髻华美端庄，上缀金色凤冠，簪以红花与珠串，摇曳生姿。她手中执一柄圆形折扇，扇面上绘有仕女、古树与飞鸟，意境悠然。一盏霓虹闪电造型的灯盏悬于她伸出的左掌之上，散发着明亮的暖黄色光芒。夜色温柔，灯火朦胧，远处西安大雁塔的塔身层层叠叠，隐现于柔和的光晕之中，背景光斑斑斓，如梦似幻。"
# 2. 生成图片
image = pipe(
    prompt=prompt,
    height=1024,
    width=1024,
    num_inference_steps=9, 
    guidance_scale=0.0, 
    generator=torch.Generator("cuda").manual_seed(42),
).images[0]
print("图片已生成")

image.save("image-古风.png")
print("图片保存成功！")
```

结果展示：

![正文配图](<../../assets/manuscript-20260914/c10-89687fab7e866d.webp>)

生成的图片：

![正文配图](<../../assets/manuscript-20260914/c10-47e02eaf05ba4a.webp>)

<p></p>

本章代码及相关文件见[魔搭灵感流 · Inference on GPU](<https://modelscope.cn/gallery/ms-cookbook-team/Inference-on-gpu>)。

<p></p>
