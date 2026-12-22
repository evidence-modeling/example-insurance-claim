# 保险理赔与复议

在 Evidence 桌面端打开本仓库根目录。

使用 Node.js 22.22.2 或更高的 22.x 版本和 npm。在本仓库根目录运行以下命令。安装脚本从 npm 获取 `.evidence-cli-version` 指定的精确版本，连同当前平台的 oasdiff 一起装入 `.evidence-cli/`。请核对打印的版本。安装失败时先检查该版本是否已发布，再检查是否允许安装可选依赖。

```sh
scripts/install-evidence
scripts/evidence --version
```

本案例使用只保障一次事故的财产保单：从报案到受理、核赔和打款，保险方以报案、独立定损、维修票据三份外部原件为依据。`other_evidence` 表示外部原件；API 验收走核验回执，只记录材料编号、出证方、事故编号及核定金额，不要求公开上传原件的接口。

## 看哪些规则

`approved-claim-payout` 用定损和票据中较低的金额扣掉免赔额，再按比例核算，不超过赔付上限。`rejected-and-reconsidered-claim` 先因缺票据拒赔；申请人保留原决定并补件，复议通过后才可打款。

黑盒反例覆盖事故编号错挂、缺票据批准、同一保单重复理赔或打款（HTTP 409），以及篡改核准赔付金额（HTTP 422）。

[故事报告](.evidence/stories/story.md) · [OpenAPI 3.1](.evidence/delivery/release/openapi.json) · [HTTP 验收计划](.evidence/acceptance/evidence-acceptance.json)

## 运行案例

在仓库根目录运行以下命令。

```sh
scripts/evidence check --workspace . --scope 42ded521-cfd9-5647-ae99-fa77b06d7084
scripts/evidence story --workspace . --flow approved-claim-payout
scripts/evidence export --workspace . --verify
```

在桌面端打开本工作区，按 `Cmd/Ctrl+3` 进入业务流。回放 `rejected-and-reconsidered-claim`，对照初核与补件后的两份决定书。用 What-If 探索复议前再次缺少票据的情况，查看打款是否还能推进。
