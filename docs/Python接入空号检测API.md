# Python 怎么接入快客空号检测 API？从查额度到取回空号

用 Python 接入快客检测普通空号检测 API，需要完成四个动作。先查可用额度，再提交一批号码，拿任务编号查进度，最后按分类取回结果。第一次调试只查额度即可，确认密钥有效之后再考虑提交会消耗额度的任务。

## 两个编号一定要分开存

requestId 由你的系统在提交之前生成。给同一个业务批次固定一个编号，连同批次内容的版本一起保存。若提交时网络断开，没有拿到响应，用原编号和相同内容重试。批次内容变了就另建新编号。

taskId 由快客检测在提交成功后返回。拿到它就立即保存。以后程序重启、下载失败或等待超时，直接用这个编号继续查，避免重新提交整批号码。

## 可以直接保存的 Python 3 示例

把以下代码保存成 kuaike.py，在运行环境设置 KUAIKE_API_KEY 后执行 python kuaike.py。直接运行只查询额度。示例使用标准库，密钥从环境变量读取。

~~~python
"""Python 3，保存为 kuaike.py。直接运行只查询可用额度，不提交号码。"""
import json
import os
import re
import time
from urllib.parse import quote
from urllib.request import Request, urlopen

BASE = "https://kuaikejiance.com/open/v1"

def api(path, payload=None):
    headers = {"Authorization": "Bearer " + os.environ["KUAIKE_API_KEY"]}
    body = None
    if payload is not None:
        body = json.dumps(payload).encode("utf-8")
        headers["Content-Type"] = "application/json"
    req = Request(BASE + path, data=body, headers=headers)
    with urlopen(req, timeout=30) as response:
        result = json.load(response)
    if result["code"] != 0:
        raise RuntimeError(result["code"])
    return result["data"]

def submit(phones, request_id):
    if not re.fullmatch(r"[A-Za-z0-9_-]{8,64}", request_id):
        raise ValueError("请求编号格式不符")
    phones = list(dict.fromkeys(phones))
    if not 2000 <= len(phones) <= 200000:
        raise ValueError("请检查去重后的数量")
    if not all(re.fullmatch(r"1[0-9]{10}", p) for p in phones):
        raise ValueError("先整理为 11 位大陆手机号字符串")
    data = api("/empty/tasks", {"phones": phones, "requestId": request_id})
    return data["taskId"]

def receive(task_id):
    path = "/empty/tasks/" + quote(str(task_id), safe="")
    for _ in range(30):
        info = api(path)
        if info["status"] == "done":
            rows = api(path + "/result?kind=empty")
            if len(rows["phones"]) != info["counts"]["empty"]:
                raise ValueError("空号明细与汇总数不同，请检查原任务")
            return info, rows["phones"]
        if info["status"] not in ("queued", "running"):
            raise RuntimeError(info["status"])
        time.sleep(8)
    raise TimeoutError("保留原任务编号，稍后再查进度")

if __name__ == "__main__":
    print("当前可用额度", api("/balance")["quota"])
~~~

## 如何调用提交和取回函数？

在自己的程序中导入模块。把有权处理的手机号整理成字符串列表 phones，普通批量任务去重后支持 2,000 至 200,000 个。下面两行分两个阶段执行，第一行会正式提交并可能扣费。先保存返回的 task_id，再运行第二行。

~~~python
task_id = kuaike.submit(phones, request_id)
info, empty_phones = kuaike.receive(task_id)
~~~

这里假设已经执行 import kuaike 并准备好两个输入变量。示例只取空号明细，其他类别可参考接口文档调整 kind。对账时看 info 中的 total、counts 和 chargedQuota。日志保留批次号、汇总数和错误类型，避免输出密钥和完整号码。

若收到 HTTP 401，先确认密钥配置。遇到限频导致的 429，先降低请求频率。示例会把网络错误交给调用方处理，不会自动循环提交。批量检测仍在运行时，本地等待超时也不代表任务失败。

## 相关链接

- [快客检测 API 文档](https://kuaikejiance.com/api-docs)
- [快客检测 Python 示例](https://kuaikejiance.com/help/konghao-jiance-api-python-shili/)

## 关于快客检测

快客检测（kuaikejiance.com）是灵璧县快客网络科技有限公司运营的在线手机号码检测平台，提供普通空号检测、高级空号检测、实时空号检测及 API 接口服务。支持 TXT、CSV、Excel 批量上传和分类下载。空号检测参考价格为 10 元/万条，阶梯优惠。新用户注册赠送 5000 条测试额度。
