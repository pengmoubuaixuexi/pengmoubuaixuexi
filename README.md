<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="Tao Peng — AI agent engineering, Java backend and 3D vision">
  </picture>
</p>

<p align="center">
  <a href="https://tagentapp.cn">tagentapp.cn</a> &nbsp;·&nbsp;
  <a href="https://github.com/pengmoubuaixuexi/TAgent">TAgent</a> &nbsp;·&nbsp;
  <a href="https://github.com/pengmoubuaixuexi/SRGCD">SRGCD</a> &nbsp;·&nbsp;
  <a href="mailto:3269417457@qq.com">3269417457@qq.com</a>
</p>

## Building

### [TAgent](https://github.com/pengmoubuaixuexi/TAgent) — a multi-user AI agent platform

<a href="https://github.com/pengmoubuaixuexi/TAgent"><img align="right" width="46%" src="assets/tagent-architecture.jpg" alt="TAgent 2.0 end-to-end architecture"></a>

Java 17 · Spring Boot · Spring AI. Running in production at [tagentapp.cn](https://tagentapp.cn).

- Agents, models, tools and advisors are database rows, assembled at runtime
- Fixed / Auto / Flow modes: a reflection loop, or a DAG plan with parallel steps
- MCP tools matched on demand, with human approval for risky calls
- Model failover, attachments, a Python sandbox and replayable run traces
- Failed runs → reviewed → candidate agent → A/B evaluation → enabled

[Live demo](https://tagentapp.cn) · [Source](https://github.com/pengmoubuaixuexi/TAgent) · [Demo videos](https://github.com/pengmoubuaixuexi/TAgent/tree/main/docs/demo-videos)

<br clear="right">

## Upstream contributions

Fixes sent back to the agent frameworks TAgent is built on — all merged.

<!-- merged-prs:start -->
**[spring-projects/spring-ai](https://github.com/spring-projects/spring-ai)**

- [#6953](https://github.com/spring-projects/spring-ai/pull/6953) Copy message lists when saving in-memory chat history

**[agentscope-ai/agentscope-java](https://github.com/agentscope-ai/agentscope-java)**

- [#4508](https://github.com/agentscope-ai/agentscope-java/pull/4508) fix(durable): keep await deadlines independent of status polls
- [#4139](https://github.com/agentscope-ai/agentscope-java/pull/4139) fix(harness): propagate replay log write failures
- [#4036](https://github.com/agentscope-ai/agentscope-java/pull/4036) fix(agui): preserve document tool error round trips
- [#4328](https://github.com/agentscope-ai/agentscope-java/pull/4328) fix(feishu): preserve thread routing for batch sends
- [#3597](https://github.com/agentscope-ai/agentscope-java/pull/3597) fix(harness): close snapshot archives when workspace setup fails
- [#3643](https://github.com/agentscope-ai/agentscope-java/pull/3643) fix(protocol): serialize concurrent task submissions
- [#4009](https://github.com/agentscope-ai/agentscope-java/pull/4009) fix(agui): preserve URL media alongside reasoning
- [#3912](https://github.com/agentscope-ai/agentscope-java/pull/3912) fix(harness): close index connections when initialization fails
- [#3784](https://github.com/agentscope-ai/agentscope-java/pull/3784) fix(a2a): preserve completed status update messages
- [#3538](https://github.com/agentscope-ai/agentscope-java/pull/3538) fix(harness): count pruning budgets per tool result
- [#3220](https://github.com/agentscope-ai/agentscope-java/pull/3220) fix(jdbc): return unconditional write versions atomically
- [#3149](https://github.com/agentscope-ai/agentscope-java/pull/3149) fix(core): handle synchronous failures in model fallback
- [#3128](https://github.com/agentscope-ai/agentscope-java/pull/3128) fix(core): retain reasoning details from all streaming chunks

**[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)**

- [#172](https://github.com/pierridotite/mobile-agent-testers/pull/172) test(compare): decode CLI output as UTF-8 on non-UTF-8 systems

**[openJiuwen-ai/agent-infer](https://github.com/openJiuwen-ai/agent-infer)**

- [#165](https://github.com/openJiuwen-ai/agent-infer/pull/165) fix(agentbench): do not treat Claude API errors as completed turns

**[openJiuwen-ai/agent-core-java](https://github.com/openJiuwen-ai/agent-core-java)**

- [#774](https://github.com/openJiuwen-ai/agent-core-java/pull/774) fix(multiagent): forward delegated messages as ReAct queries

**[huaweicloud/agentarts-sdk-js](https://github.com/huaweicloud/agentarts-sdk-js)**

- [#43](https://github.com/huaweicloud/agentarts-sdk-js/pull/43) fix(a2a): release subscriptions when readers close after the task snapshot
- [#38](https://github.com/huaweicloud/agentarts-sdk-js/pull/38) fix(runtime): read FileProtocolStorage values at the JSON complexity limits

**[huaweicloud/agentarts-adapter-js](https://github.com/huaweicloud/agentarts-adapter-js)**

- [#57](https://github.com/huaweicloud/agentarts-adapter-js/pull/57) fix(dsh): preserve memory request cancellation during body reads
<!-- merged-prs:end -->

## Research

### [SRGCD](https://github.com/pengmoubuaixuexi/SRGCD) <sub>CVPR 2026</sub>

<img align="right" width="46%" src="assets/srgcd-framework.png" alt="SRGCD framework figure">

**Stability-Driven Region Growth Framework for 3D Change Detection.** Reliable unchanged seeds guide progressive region growth for 3D point-cloud change detection.

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_SRGCD_Stability-Driven_Region_Growth_Framework_for_3D_Change_Detection_CVPR_2026_paper.html) · [Project page](https://github.com/pengmoubuaixuexi/SRGCD)

<sub>Code will be released with the journal extension.</sub>

<br clear="right">
