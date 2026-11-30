# 运煤运输记录与异常规则 · AI 交接

仓库 `lanxinova/coal-transport-monitor`，默认分支 `main`，本指南核对的源码提交 `97177a7539af8506de886d9b30e6f33c5b1ffcf9`。

## 接手顺序

读取 [AGENTS.md](AGENTS.md)、[README.md](README.md) 和主仓 [AI 导入指南](https://github.com/lanxinova/smart-power-plant/blob/main/AI-IMPORT.md)。开发前对照中央任务台账、目标分支和 Git 状态。复现时按需检出本页固定提交。

## 业务链路

车辆和运输台账 → 到发重量、时长、铅封等输入 → 风险判定 → 告警查看。

## 源码入口

- [backend/app/api/transports.py](backend/app/api/transports.py)
- [backend/app/api/vehicles.py](backend/app/api/vehicles.py)
- [backend/app/api/alerts.py](backend/app/api/alerts.py)
- [backend/app/services/risk_engine.py](backend/app/services/risk_engine.py)
- [frontend/src/pages/TransportList.tsx](frontend/src/pages/TransportList.tsx)

## 改动时优先核查

- 修改规则时核对阈值边界、输入缺失和产生告警的条件；跨仓字段核对煤质消费方的运输来源。
- 规则输出面向人工筛查。用合成运输记录描述原因及适用范围。

## 局部回归

按仓内 README 和 [CI 配置](.github/workflows/quality.yml) 安装依赖。建议先在新终端复跑任务相关用例，再按 CI 扩大验证范围。

```bash
cd backend
python -m pytest -q tests/test_risk_engine.py
```

界面改动在 `frontend/` 运行 `npm ci && npm run build`。交接时保存实际 SHA、复跑结果与未覆盖边界。演示和验证使用虚构数据。
