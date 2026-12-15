# 日报 · 2026-12-15

- 最近生成时间：2026-12-15 20:03:55 UTC
- 今日累计更新：1 次
- 今日累计推荐总数：29
- 精读区：17
- 速读区：12

## 今日简报（AI）
今日共整理 29 篇论文，其中精读 17 篇、速读 12 篇；核心主题是视觉-语言-动作模型与编码器的量化优化。
最值得关注的是 EASE 与 VLE-Quant（均为 10.0/10）这两个方向；它们分别从执行感知的敏感度引导和多样性感知校准入手，提升量化精度，速读中的 RayWrist 也涉及冻结 VLA 的手腕 token 补全。
普通读者可优先查看这两篇精读论文的摘要与实验表格，了解量化如何在保持精度的同时节省算力，再判断是否关注其开源实现或复现。

## 精读区
1. [EASE: Guiding Vision-Language-Action Model Quantization with Execution-Aware Sensitivity](/202612/15/2612.19715v1-ease-guiding-vision-language-action-model-quantization-with-execution-aware-sensitivity) （10.0/10）
2. [VLE-Quant: Accurate Quantization of Vision-Language Encoders via Diversity-Aware Calibration and Representation Preservation](/202612/15/2612.21345v1-vle-quant-accurate-quantization-of-vision-language-encoders-via-diversity-aware-calibration-and-representation-preservation) （10.0/10）
3. [ReCast: Error-Compensating Weight Shaping for Ultra-Low-Bit Quantization](/202612/15/2612.19368v1-recast-error-compensating-weight-shaping-for-ultra-low-bit-quantization) （9.0/10）
4. [Learning Where to Look: Privileged Observation-Goal Distillation for Active VLA Manipulation](/202612/15/2612.19612v1-learning-where-to-look-privileged-observation-goal-distillation-for-active-vla-manipulation) （9.0/10）
5. [Your KV Cache Quantizer Forgot to Subtract the Mean: Pre-RoPE Offset Removal with PRO-KV](/202612/15/2612.19709v1-your-kv-cache-quantizer-forgot-to-subtract-the-mean-pre-rope-offset-removal-with-pro-kv) （9.0/10）
6. [Fixing the Errors That Flip Answers: Output-Weighted Low-Rank Correction for Quantized Vision-Language Models](/202612/15/2612.20204v1-fixing-the-errors-that-flip-answers-output-weighted-low-rank-correction-for-quantized-vision-language-models) （9.0/10）
7. [Fisher-Hessian Based Mixed-Format Quantization](/202612/15/2612.20546v1-fisher-hessian-based-mixed-format-quantization) （9.0/10）
8. [Digit-Budget Quantization: Cheap Weights for Hardwired Language Models](/202612/15/2612.20748v1-digit-budget-quantization-cheap-weights-for-hardwired-language-models) （9.0/10）
9. [Cross-Terrain VLA: Vision-Language-Action Learning for Coordinated Quadrupedal Mobile Manipulation across Terrains](/202612/15/2612.21441v1-cross-terrain-vla-vision-language-action-learning-for-coordinated-quadrupedal-mobile-manipulation-across-terrains) （9.0/10）
10. [Round the Sink, Not the Basis: Learned Sink Rounding for Low-Bit LLM Quantization](/202612/15/2612.21533v1-round-the-sink-not-the-basis-learned-sink-rounding-for-low-bit-llm-quantization) （9.0/10）
11. [GET-VLA: Grounded Execution Tokens for Compact Vision-Language-Action Policies](/202612/15/2612.21757v1-get-vla-grounded-execution-tokens-for-compact-vision-language-action-policies) （9.0/10）
12. [Vision-Grounded Metric Primitives for Precise and Compositional Robotic Manipulation](/202612/15/2612.21781v1-vision-grounded-metric-primitives-for-precise-and-compositional-robotic-manipulation) （9.0/10）
13. [Think Faster, Act Better: Scaling Down Tool-Free Robot-Use Agents](/202612/15/2612.21840v1-think-faster-act-better-scaling-down-tool-free-robot-use-agents) （9.0/10）
14. [Progress-aware Visual Token Pruning for Efficient Vision-Language-Action Manipulation](/202612/15/2612.22290v1-progress-aware-visual-token-pruning-for-efficient-vision-language-action-manipulation) （9.0/10）
15. [PRIORA: Integrating Multimodal Reasoning and Learned Action Priors for Generalist Robot Manipulation](/202612/15/2612.22936v1-priora-integrating-multimodal-reasoning-and-learned-action-priors-for-generalist-robot-manipulation) （9.0/10）
16. [Scaling Native Robot Control in Foundation Models from Pre-Training to Real-Time Deployment](/202612/15/2612.22941v1-scaling-native-robot-control-in-foundation-models-from-pre-training-to-real-time-deployment) （9.0/10）
17. [Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy](/202612/15/2612.22942v1-track-action-model-repurposing-a-3d-point-tracker-as-a-generalizable-manipulation-policy) （9.0/10）

## 速读区
1. [SLA-TriMix: A RoboSynChallenge Technical Report](/202612/15/2612.14281v1-sla-trimix-a-robosynchallenge-technical-report) （8.0/10）
2. [RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models](/202612/15/2612.14342v1-raywrist-geometry-guided-wrist-token-completion-for-frozen-vision-language-action-models) （8.0/10）
3. [Bind-and-Reconstruct Post-Training for VLA In-Context Learning](/202612/15/2612.14355v1-bind-and-reconstruct-post-training-for-vla-in-context-learning) （8.0/10）
4. [MobileRUA: An Agent Framework for Household Mobile Manipulation](/202612/15/2612.14377v1-mobilerua-an-agent-framework-for-household-mobile-manipulation) （8.0/10）
5. [Reshaping Action Flow: Behavior Correction for Flow-Matching Vision-Language-Action Policies](/202612/15/2612.19798v1-reshaping-action-flow-behavior-correction-for-flow-matching-vision-language-action-policies) （7.0/10）
6. [ORTHOBASE: Learning Base-Pose Sequences for Multi-Object Mobile Manipulation from Top-Down Orthographic Scene Projections](/202612/15/2612.20144v1-orthobase-learning-base-pose-sequences-for-multi-object-mobile-manipulation-from-top-down-orthographic-scene-projections) （7.0/10）
7. [DriveDistill: A Unified Distillation Framework for Real-Time Autonomous Driving with Vision-Language-Action Models](/202612/15/2612.21380v1-drivedistill-a-unified-distillation-framework-for-real-time-autonomous-driving-with-vision-language-action-models) （7.0/10）
8. [SG-Drift: Training-Time Action Refinement for One-Step Visuomotor Policies](/202612/15/2612.21461v1-sg-drift-training-time-action-refinement-for-one-step-visuomotor-policies) （7.0/10）
9. [Tabletop Benchmarks Hide the Gap: Evaluating Frontier LLMs on Real Humanoids and Dexterous Hands](/202612/15/2612.19531v1-tabletop-benchmarks-hide-the-gap-evaluating-frontier-llms-on-real-humanoids-and-dexterous-hands) （6.0/10）
10. [Future-Action-Aware Grasp Intent Reasoning for Multi-Step Service Robot Manipulation](/202612/15/2612.19756v1-future-action-aware-grasp-intent-reasoning-for-multi-step-service-robot-manipulation) （6.0/10）
11. [Understanding Active Perception in MLLM-Based Robot Policies](/202612/15/2612.20083v1-understanding-active-perception-in-mllm-based-robot-policies) （6.0/10）
12. [TanPPO: 4-Bit Reinforcement Learning for Diffusion Models](/202612/15/2612.20643v1-tanppo-4-bit-reinforcement-learning-for-diffusion-models) （6.0/10）

---
使用键盘方向键可在日报/论文之间快速切换。
