## Hi, I'm Qichang Zheng (郑其昌)

AI Agent platform lead in Shanghai. I build the environment AI agents run in, and a platform for developers to orchestrate many agents working together on complex projects.

Most of my work lives in private repositories, which is why the contribution graph below is busy and the public repo list is not. There is a two-minute film and an animated tour of the four systems at [qichangzheng.net](https://www.qichangzheng.net).

### What I work on

- **North Agent Cloud** (core developer, leading a team of 10): a one-stop cloud platform for building, running, and launching AI agents. Scheduling, sandbox isolation, egress control, credential custody, and end-to-end tracing. The runtime and the sandbox scale separately, which fits about 10x more sandboxes on the same resources. In production across several deployments.
- **North Sandbox** (core developer): an E2B-compatible sandbox service for agents, model training, and RL. Warm pools make claiming a sandbox take milliseconds, and restoring from a template's memory snapshot cuts the start of heavy environments, such as chip simulation, from about 50 seconds to about 1. Its high-density design follows DeepSeek's DSec paper: sandboxes share image layers (OverlayFS + EROFS) and host memory (pmem + DAX), so one bare-metal host carries 3x as many microVMs, with 1,250+ running at once in tests.
- **North Firewall** (built solo): a transparent egress firewall. HTTPS is audited per request, access is denied by default, and agents only ever see placeholder credentials; the gateway swaps in the real key once policy allows the request.
- **Agent Team** (built solo, 8,300+ commits): a platform that schedules many coding agents across machines to work in parallel and talk to each other. A board tracks each large task as a whole while agents take its subtasks. Every user gets an isolated container; agents sleep when idle and wake on a message, from the web, the mobile app, Feishu, or WeChat. Nothing counts as done until a second agent has tried, end to end, to prove it broken. Since I started working through it, my merged pull requests went from 41 to 552 a month.

### Open source

- [libkrun](https://github.com/libkrun/libkrun/pulls?q=is%3Apr+is%3Amerged+author%3AQichangZheng) (virtualization-based process isolation): made macOS VMs give free memory back to the host, and fixed a guest memory leak in the balloon device.
- [open-connector](https://github.com/oomol-lab/open-connector/pull/954) (auth gateway connecting SaaS providers to agents): fixed a memory leak in the MCP server.
- [nexau-cookbook](https://github.com/hzhua/nexau-cookbook): agent examples and fixes for the NexAU platform.
- [mechanism-animation](https://github.com/QichangZheng/mechanism-animation): an agent skill that explains a mechanism as a step-by-step animated web page.

### Papers

- [NorthCUA Technical Report: Turbocharging Computer-Use Agents through Experience at Scale](https://arxiv.org/abs/2611.02102) (co-author), 2026
- More on [Google Scholar](https://scholar.google.com/citations?user=Ou5NnWwAAAAJ)

### Before that

AI Scientist at Devz AI (US): enterprise agents, a general-purpose web agent, and fine-tuned domain LLMs.
MA in Computational Social Science, University of Chicago.

### Contact

[qichangzheng.net](https://www.qichangzheng.net) · [LinkedIn](https://www.linkedin.com/in/qichang-zheng/) · qichang.zheng2000@gmail.com
