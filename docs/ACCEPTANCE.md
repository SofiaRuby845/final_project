# 验收记录

Python 3.12.14，Windows。教师原版 7bb6e88，规格 7986229，测试初版 be21fa4，核心 5cb4438，报告受测项目 47bc82f。以下命令在仓库根目录运行，日志位于 docs/evidence/。历史失败输出在实现前产生，保留断言内容并省去本机工作目录前缀。

|场景|预期与实测|复现命令|证据|受测版本|
|---|---|---|---|---|
|基准与初始状态|基准 8 项中成功 7 项，空实现 0/30|python demo.py --baseline --trace 与 python run_public_tests.py|baseline.txt、before.txt|7bb6e88|
|取消补位|原返回 None，修复后依次 cancelled x、start y A，忽略旧回执|python -m unittest discover -s student_tests -v|red.txt、green.txt|be21fa4 → 5cb4438|
|截止碰撞|原返回 None，修复后 expire x、expire y、start z A，重复 tick 无动作|同上|red.txt、green.txt|be21fa4 → 5cb4438|
|自拟测试总计|6 失败、1 错误变为 7 项全过|同上|red.txt、green.txt|be21fa4 → 5cb4438|
|公开协议|每步动作与快照通过 30/30，功能项 50/50|python run_public_tests.py|public.txt|5cb4438|
|定向任务、同名恢复|发现 A/B，T1 指定 B，重复回执无效。第二条轨迹验证同名恢复|python student_tests/trace.py|trace.jsonl|47bc82f|
|故障演示|1 秒开始，3 秒改派，5 秒忽略旧回执，7 秒交付，费用 6|python frontend/console.py --demo|console.txt|47bc82f|
|交互命令|取消 x，y 执行后解锁 z，最终两节点空闲|python frontend/console.py，输入 frontend/README.md 第二段交互命令|interactive.txt|47bc82f|
|教师小规模|四个策略完成运行|python demo.py --group 1 --size 20 --seed 42 --trace|small.txt|47bc82f|
|教师混合|custom 按时交付 598/600|python demo.py --group 8 --size 600 --seed 42|mixed.txt|47bc82f|
|八类本地仿真|默认规模、种子 42，custom 经原版 Channel，无协议中断|python student_tests/groups.py|groups.txt|核心 5cb4438，输出 47bc82f|
|对照与复算|19 个点，76 次运行，45,600 条逐项收费和时间记录通过复核|python results/experiment.py，python results/check.py，python results/plot.py|audit.txt、results/ 下的数据与图片|47bc82f|

## 解释和边界

- trace.jsonl 前六行依次为注册 B、注册 A、发现、定向派发、交付和重复回执。后六行为同名节点中断与恢复。相同任务、节点和时刻的回执在协议中没有单独的尝试编号，按仿真器的当前有效执行处理。
- 活动回执只在匹配当前绑定时接受。节点下线的任务等待恢复或改派；初次无匹配立即拒绝。custom 可能保留当前没有可按时完成节点的任务，直至新注册或到期。并行依赖只有成功才唤醒。
- 教师公开生成器与自建实验仅反映本地固定输入。未运行私有种子及教师 Docker 资源限制下的评分，不能据此给出隐藏得分。报告封面专业年级、签名、日期与正文 PR 地址等待本人补充。
