# 使用 dashscope-python-sdk 调用 Qwen-Max 模型

本文档介绍如何使用 `dashscope-python-sdk` 调用通义千问的 `qwen-max` 模型。

## 安装 SDK

首先，确保你已经安装了 `dashscope` Python SDK。你可以使用 pip 进行安装：

```bash
pip install dashscope
```

## 配置 API Key

在调用模型之前，你需要获取你的 DashScope API Key。请访问 [DashScope 控制台](https://dashscope.console.aliyun.com/) 获取你的 API Key，并将其设置到环境变量中，或者在代码中直接指定。

```bash
export DASHSCOPE_API_KEY="your-api-key-here"
```

## 示例代码

以下是一个简单的 Python 脚本示例，展示如何调用 `qwen-max` 模型：

```python
import dashscope
from httpx import Timeout

# （可选）如果你设置了环境变量，这一步可以省略
# dashscope.api_key = "your-api-key-here"

def call_qwen_max():
    response = dashscope.Generation.call(
        model='qwen-max',
        prompt='请用一句话介绍你自己。',
        # 可以根据需要调整参数
        temperature=0.7,
        max_tokens=150,
        top_p=0.8,
        # 配置超时时间
        timeout=Timeout(60.0, read=60.0)
    )
    return response

if __name__ == "__main__":
    result = call_qwen_max()
    print("模型响应:", result.output.text)
```

将以上代码保存为 `call_qwen.py` 并运行：

```bash
python call_qwen.py
```

## 更多信息

- 有关 `dashscope-python-sdk` 的更多详细信息和高级用法，请参考 [官方文档](https://help.aliyun.com/zh/dashscope/developer-reference/quick-start)。
- 有关 `qwen-max` 模型的特性，请参考 [模型介绍](https://help.aliyun.com/zh/dashscope/developer-reference/model-introduction)。