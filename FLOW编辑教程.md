# FLOW 编辑教程

这两项功能仅用于 Kedit。操作前确认光标或选区，并在不符合预期时及时撤销。

## Bin 递增编号：Alt+Shift+B

选中需要处理的 FLOW 代码，再按快捷键。

```text
FLOW demo = {
    alpha_test, beta_test, Bin29;
    beta_test,  Bin1,      Bin29; // 保留说明
};
```

结果：

```text
FLOW demo = {
    alpha_test, beta_test, Bin4;
    beta_test,  Bin1,      Bin5; // 保留说明
};
```

- 只更改行末分号前的 Bin 数字；`Bin1,` 不动。
- 支持 `Bin29;`、`Bin29 ;` 和分号后的行注释。
- 空行、注释和 `};` 不参与编号。
- 同时选中多个完整 FLOW 时，每个 FLOW 都重新从 Bin4 开始。
- 没有选区或匹配项时不修改代码。

## 插入节点：Alt+Shift+V

1. 复制单个合法名称，例如 `Sample_test`。
2. 取消文本选区，把光标放在 FLOW 数据行的**第二列节点名称前**。
3. 按 Alt+Shift+V。

原行：

```text
    alpha_test, old_test, Bin7;
```

结果示意：

```text
    alpha_test,  Sample_test, Bin7;
    Sample_test, old_test,    Bin31;
```

原行第二列变成新节点；新增行将新节点连接回原第二列节点。原行 Bin 保留，新增行默认 Bin31。实际空白按原有列位置计算，Tab 使用 4 列制表位，不足部分补空格；名字过长时允许后续字段右移。

剪贴板不是单个名称、光标位置或行结构不符合要求时，程序提示并不修改。操作会保护并恢复剪贴板。看到“已插入节点”后再检查编辑结果；它不代表代码已经保存到磁盘。

相关：[[快捷键参考]] · [[常见问题与反馈]]
