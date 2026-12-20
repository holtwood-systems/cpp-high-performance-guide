# Agent Note: Dependabot 保持 security-only，并按生态合并安全更新

Status: implemented

## Problem

2026-12-20 复核到本仓有 4 个打开的 Dependabot PR，全部针对 `docs/`
npm 依赖。仓库没有 `dependabot.yml`，这些 PR 不是普通 version updates；
PR 尾部明确写着可通过 Security Alerts 页面禁用 “automated security fix
PRs”，说明噪音来源已经是 security updates。真正的问题不是“安全更新
混杂版本更新”，而是每个间接依赖/依赖链单独开 PR，高重叠小 diff 持续
占用评审注意力。

## Decision

新增 `.github/dependabot.yml`：

1. 覆盖现有依赖面：npm `/docs` 与 GitHub Actions `/`。
2. `open-pull-requests-limit: 0` 禁用普通 version updates；安全更新不受
   该限制影响，保持 security-only。
3. 每个生态设置 `applies-to: security-updates`、`patterns: ["*"]` 的
   单一分组，让同生态可用安全修复合并为一个分组 PR。
4. `schedule.interval` 采用 monthly；由于 version updates 已禁用，它
   不是噪音来源，只是 Dependabot 配置必填项与将来重访时的低频率默认值。
5. 现有单独安全 PR 先等待 Dependabot 识别分组配置并 supersede/重组，
   避免在替代修复尚未出现时丢掉安全修复入口；
6. 配置落地后未出现分组 PR，且 GitHub Dependabot Updates API 只触发
   version updates——security-only 条目返回 422，不能用来强制安全更新重组。
   因此对 `/docs` 做一次人工合并安全修复：`npm update` 刷新可在声明范围内
   移动的 transitive 依赖，并用 npm `overrides` 把 VitePress 1.6.4 内部声明
   为 vite 5 的传递依赖提升到 vite 6.4.6；vite 5 线没有覆盖全部公告的修复，
   单独合并 vite PR 仍会留下 VitePress 嵌套 vite 5。人工修复验证后，逐个
   关闭被吸收的 Dependabot PR 并注明替代 commit。

## Alternatives considered

- **维持无配置现状** — 不增加仓内配置，安全修复仍会到达；但每个漏洞
  单独开 PR，4 个 docs PR 已证明这会形成高噪音、低审阅价值队列，否决。
- **直接关闭 Dependabot 安全修复** — PR 噪音最低；但 docs 依赖进入
  GitHub Pages 构建供应链，关闭安全修复只是把风险移出视野，否决。
- **启用 monthly version updates** — 更新更规律且能分组；但仓内文档
  依赖并非常维护产品面，普通版本追逐会引入不必要的更新噪音，否决。
- **手工一次性合并/关闭现有队列，不写配置** — 能清掉当前积压；但下一
  个安全公告仍会恢复逐个开 PR 的模式，问题会复发，否决。
- **升级到 VitePress 2 alpha** — 可原生吸收新 Vite 线；但 2.x 在本仓决策
  时点仍是 alpha，把文档发布面绑到预发布框架比 npm override 的局部越界
  风险更大，否决。
- **逐条合并既有 Dependabot PR** — diff 审核成本最低；但这些 PR 彼此修改
  同一 lockfile，且 vite PR 只升级根依赖、不能消除 VitePress 嵌套 vite 5，
  合并后仍遗留 critical/high alert 并制造连锁 rebase，否决。

## Consequences

- **收益**：普通依赖追逐保持关闭；安全修复仍保留，但从“每依赖一 PR”
  降为“每生态尽量一 PR”，评审单位与实际发布面一致。
- **代价**：分组 PR 的 blast radius 比单依赖 PR 大，无法只凭标题判断
  每个漏洞的独立兼容性；需要依靠 docs build/CI 判定整体可合并性。
- **已知上限**：Dependabot 何时重组既有 PR 由 GitHub 服务端决定，仓内
  配置不能保证既有 4 个 PR 立即消失；若替代分组 PR 未出现，需要手工
  逐案处理而不是静默关闭。
- **重访条件**：分组 PR 因依赖冲突长期红、或安全修复延迟到不可接受时，
  重访是否拆分 production/development 或恢复少量 targeted version
  updates。

## Verification

- `python3` + PyYAML 可解析 `.github/dependabot.yml`；配置包含 2 个
  update 块，均为 `open-pull-requests-limit: 0` 且含 security-only 分组。
- `npm run verify-notes` 通过。
- 现有 PR 证据：`gh pr list -R holtwood-systems/cpp-high-performance-guide --state open`
  显示 4/4 为 Dependabot PR，路径均为 `/docs`。
- 人工合并修复验证：`npm ci` 后 `npm audit` 为 0 vulnerabilities；
  `npm test` 7/7 通过；`npm run build` 以 VitePress 1.6.4 + vite 6.4.6
  完成；lockfile 中 vite 6.4.6、esbuild 0.25.12、postcss 8.5.35、
  nanoid 3.3.20、source-map-js 1.3.0，所有 resolved tarball 均来自
  `https://registry.npmjs.org/`。
