# 怎么批量检测手机号是否开通微信？微信开通检测 API 接入说明

做微信营销、添加好友之前，想先知道一批手机号有没有开通微信，可以用快客检测的微信开通检测。它有两种用法：在网页上传文件，或者让自己的系统通过 API 调用。本文说明 API 的接入方法。

## 接口能做什么

提交一批 11 位大陆手机号，检测完成后每个号码归到两类之一：

| 结果 | 接口值 | 含义 |
|---|---|---|
| 开通 | open | 查到这个号码开通微信的记录 |
| 未知 | unknown | 没有查到开通记录，不等于一定没有开通 |

使用结果时把“开通”的号码排在前面即可，不要把“未知”直接当成“未开通”删除。

## 接口一览

接口地址前缀是 https://kuaikejiance.com/open/v1 ，每个请求都带请求头 Authorization: Bearer 您的密钥，请求和返回都是 JSON。

| 用途 | 方法和地址 |
|---|---|
| 查询额度 | GET /balance |
| 提交微信开通检测 | POST /wechat/tasks |
| 查询进度 | GET /wechat/tasks/{taskId} |
| 取回结果 | GET /wechat/tasks/{taskId}/result?kind=open |

## 提交时要注意的几点

- 请求体里 phones 是手机号字符串数组；requestId 可选，8 到 64 位字母、数字、下划线或短横线。同一个 requestId 重复提交只处理一次、只扣一次费，网络中断后用原编号重试。
- 单次提交去重后需要 5,000 至 200,000 个有效号码，建议每批 5,000 至 100,000 个。
- 重复号码和格式不对的号码会在提交时被跳过，不扣额度。
- 提交后立即返回 taskId，拿到就保存。多数任务几分钟内完成，号码多时需要更久，建议每 10 到 30 秒查一次进度。
- 进度里的 status 为 running 表示检测中，done 表示已完成。完成后 counts 里给出 open 和 unknown 两个数量。
- 取结果时 kind 必填，可选 open 或 unknown。结果保存 14 天，到期自动清理，请及时取回。
- 实际扣除的额度看返回的 chargedQuota。

## Python 3 示例

把以下代码保存成 kuaike_wechat.py，在运行环境设置 KUAIKE_API_KEY 后执行 python kuaike_wechat.py。直接运行只查询额度，不会提交号码。示例只用标准库，按接口文档编写，通过了本地语法检查，没有调用线上服务。

~~~python
"""Python 3，保存为 kuaike_wechat.py。直接运行只查询可用额度，不提交号码。"""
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
    phones = list(dict.fromkeys(phones))
    if not 5000 <= len(phones) <= 200000:
        raise ValueError("去重后需要 5,000 至 200,000 个号码")
    if not all(re.fullmatch(r"1[0-9]{10}", p) for p in phones):
        raise ValueError("先整理为 11 位大陆手机号字符串")
    data = api("/wechat/tasks", {"phones": phones, "requestId": request_id})
    return data["taskId"]

def receive(task_id):
    path = "/wechat/tasks/" + quote(str(task_id), safe="")
    for _ in range(60):
        info = api(path)
        if info["status"] == "done":
            rows = api(path + "/result?kind=open")
            return info, rows["phones"]
        if info["status"] != "running":
            raise RuntimeError(info["status"])
        time.sleep(20)
    raise TimeoutError("保留原任务编号，稍后再查进度")

if __name__ == "__main__":
    print("当前可用额度", api("/balance")["quota"])
~~~

调用 submit 会正式提交并扣除额度，先保存返回的任务编号，再调用 receive 取回“开通”的号码。

## 省额度的做法

先做一遍空号检测，把空号去掉，再做微信开通检测。空号本身已经联系不上，没有必要再检测一次。

## 不想写代码？

在快客检测网页版上传 TXT、CSV 或 Excel 文件也能做同样的检测，结果可以导出。入口见下方链接。

## 相关链接

- [微信开通检测（网页版）](https://kuaikejiance.com/wechat-check)
- [快客检测 API 文档](https://kuaikejiance.com/api-docs)
- [怎么批量检测手机号是否开通微信](https://kuaikejiance.com/help/piliang-jiance-shoujihao-kaitong-weixin/)

## 关于快客检测

快客检测（kuaikejiance.com）是灵璧县快客网络科技有限公司运营的在线手机号码检测平台，提供普通空号检测、高级空号检测、实时空号检测及 API 接口服务。支持 TXT、CSV、Excel 批量上传和分类下载。空号检测参考价格为 10 元/万条，阶梯优惠。新用户注册赠送 5000 条测试额度。
