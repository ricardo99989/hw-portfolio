# hw-portfolio · 硬件设计接单作品集

嵌入式 / 硬件方向的公开作品集单页。纯静态，无外部依赖。

在线：<https://ricardo99989.github.io/hw-portfolio/>

## 内容

- 三个可复现的原理图样例（电源树 / RS485 前级 / LDO），指标取自各自工程的 `build-report.json`，不是手写数字
- 报价区间与交付周期
- 明确的能力边界：**不做 PCB 布局布线、射频/高速仿真、DFM 签核、上电实测性能承诺**
- 交付物清单：`.eprj3` 工程、分页预览、BOM（含立创料号与上料费）、构建报告

## 本地查看

直接用浏览器打开 `index.html`，或：

```bash
python -m http.server 8080
```

## 说明

页面里的所有量化指标（器件数、网络段数、端口数、图面评分、ERC 计数、BOM 金额、生成耗时）均可在对应开源工程的构建报告里复核。样例工程见 <https://github.com/ricardo99989/lcsc-agent>。