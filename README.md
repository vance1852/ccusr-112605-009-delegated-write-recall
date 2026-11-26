# 本地写委托的收回与服务器代次转换

`examples/` 保存合成设备清册、二进制样本和两次各自从清册起步的记录。文件内容通过同名 `.bin` 样本给出，清册的 `payloads` 提供这些样本文件的实际长度和 SHA-256，可区分原件字节与不同的设备传输记录。

## 本地资料约定

`examples/catalog.json` 的 `inventory` 为已知设备、数据和合同。事件采用 JSON Lines，`time` 是到达记录端的时钟，同一时刻保持行顺序，`kind` 区分来源。字节位置从零起，起止范围左闭右开。操作请求、受理和实际设备结果是不同的来源事实。

本地和服务器分别持久化。delegations 指明特定客户端、文件的范围与基准。local_sync 只来自工作站。server_receipt 只说明某次旧或新代服务端观察，在 server_epoch 变化后要核对其生效记录。return 用于工作站报告实际保存结果。服务端和工作站空间按实存字节计。

## 检查及浏览

使用 Python 3.11 和标准库，在项目根目录运行。

```sh
python3 fixture_io.py examples/shift.jsonl
python3 fixture_io.py examples/comparison.jsonl
python3 -m unittest discover -s tests -v
```

读取工具检查样本完整性并原样显示对应事件。加 `--kind` 可只看一种记录。
