# Z-AI V1.4 release

> **Z-series open-source navigation**: this project is part of the Z-series open-source ecosystem. Project entry [zpascal.net](https://zpascal.net/) · Capability and download overview [zpascal.net](https://zpascal.net/) · Desktop workbench [Z-Studio](https://zpascal.net/zstudio.html) · GitHub [@PassByYou888](https://github.com/PassByYou888) · Feedback [Issues](https://github.com/PassByYou888/Z-AI1.4/issues)

> Chinese version: [README.md](README.md) | English version: [README_en.md](README_en.md)

> **Development philosophy: human-centered, AI-assisted.** All of Lao Zhang's projects follow this principle: without AI, people can still competently take over and continue the existing development. For example, you can take a repository's code and carry on development completely independently of AI, relying on the source code, documentation and standard engineering workflows; AI is a force that accelerates development, not a barrier to taking over a project.

**Quick introduction**

- Backed by ZNet, ZDB2, the Code model, AI-Tech 2022 and many other new technology systems.
- Compared with the 1.3 line, this is an upgrade close to a rewrite.
- The production modeling toolchain approaches 400 tools.
- Close to 150 AI-related demos.
- No AI modeling restrictions.
- For more, read the [details](https://zpascal.net/ZAI%201.4%E6%9B%B4%E6%96%B0%E6%97%A5%E5%BF%972023_7.pdf).

# Open-source positioning

**The open-source edition can be obtained freely for free modeling and for solving recognition problems yourself; the project framework design, foundation, platformization and deployment are not open source and come with no documentation.**

# 1.4 AI algorithm system

The algorithm system consists of algorithm APIs plus algorithm support. Algorithm support means the conditions for running algorithms — for example the modeling system and the algorithm application approach: the dnn-thread system is one kind of algorithm support, a sample database is another, and modeling tools built on a sample database are support as well.

The algorithm API part is the CV + recognition open-source projects you meet on GitHub. ZAI does contain some original innovations, while its algorithmic ideas and directions are basically in line with those open-source projects — some open-source projects even have more advanced algorithms and higher recognition rates than ZAI. When watching open-source projects, watch the intensity of updates: only sustained strong updates push a project into real production and application; otherwise time washes it away.

Early ZAI versions (1.2/1.3) cared a lot about building the algorithm system and added a large batch of new algorithms on almost every update. Once the release edition was done, those algorithms together amounted to dozens of open-source projects, yet most of them were never applied. That is awkward: only object detection, object classification and scene classification get used; the remaining algorithms are basically never applied. Adding another few dozen algorithms — or even adding yolov7 — would change nothing. Integrating multiple algorithms of the same kind in the compute engine is meaningless: it changes neither the application model nor the modeling outcome or the success of a project.

In fact, algorithms match real projects only very slightly; the AI solutions used by companies such as Baidu, ArcSoft and SenseTime are the result of painstaking engineering, and the difference is not at the algorithm level. Those companies have their own technology systems and application-layer thinking. Algorithms are a resource; the fate of an algorithm is to be filtered and rebuilt by a technology system. The algorithmic (scheme) share is very small; the systems around algorithms are what AI companies actually live on. Put another way, AI companies live on the dividend of the era: algorithms are the food they eat, and frameworks plus algorithm-support systems are their digestive system, which finally outputs all kinds of application solutions.

Once the nature of algorithms is clear, come back to ZAI's algorithm system: its core is the algorithm support system; after that comes building application-layer frameworks and landing them.

ZAI's algorithm-support system has gone through three years of refinement, and ZAI is now walking its own path.

---

## 1.4 AI database system

The AI database system only applies to the modeling system. For example, a scene classifier needs at least tens of thousands of 720p/1080p samples, and with a little scaling these samples reach the million scale. Big-data management and efficient access then require server hardware — large memory, >20-core CPUs — which places certain demands on database technology.

The AI database system is not a traditional database but program-level data structures, all of which support multithreaded acceleration and Large-Scale (TB-level big-data support). PCs used for traditional MIS/ERP development cannot handle AI databases: once the sample scale grows, memory is insufficient and you must simplify or manage the database in a Large-Scale way, wasting a lot of time fighting hardware.

AI database structure = structures fitting every model's data requirements + sample-chain structure + sample-chain matrix structure.

AI database system = Z.AI.Common (AI database) + Z.AI.Editor (AI toolchain replica database) + *.dproj (the whole modeling toolchain system, about 20-30 modeling-support tools); these databases make heavy use of DFE, ZDB1 and ZDB2 toolkit-style support libraries at the storage level.

The AI database system does not distinguish target models: whatever data any model needs is supported in the AI database system, including API support, normalization support and toolchain support.

---

## 1.4 AI toolchain system

Throughout the project's development, the AI toolchain has been updated as an internal build.

At the time of writing, the toolchain has built close to 150 versions, with many fixes and updates.

Version history: 1.4 Eval1..Eval9 (about 90% of the version count went here).

Then Beta1..Beta3 (by then the release date planned for June 2023 was close).

---

## 1.4 AI platform and foundation system

Note: **the open-source edition does not include platform support technology.**

Put simply: **you can only use AI modeling and recognition; landing the application is up to you.**

---

## 1.4 Introducing the ZDB2 system

First, clarify ZDB2's future route: the foundation of the big-data low-level layer.

Second, clarify how big-data problems are solved: database engines must obey how computers work; database application scenarios are never fixed, and one system will not solve every data problem. ZDB2 holds that solving database problems means designing your own database engine — every project should use its own uniquely designed database engine.

**Review of the ZDB2 technical route**

1. Provide the ZDB2 low-level spatial-table support system: create/delete/store/modify data blocks.
2. Try small-scale applications on top of the spatial-table system, such as UserDB and FileDB in the C4 system; the results were mediocre.
3. Self-reflection follows, then a threaded storage engine system; seen from the low-level mechanisms, ZDB2 now has large-scale storage capability.
4. After threaded storage-engine support, apply it to real projects: build the database into a data-center server cluster.
5. During data-center operations ZDB2 went through hell-level ordeals and gained new properties: scalability, data safety and enhanced custom database design. In the 6th-generation monitoring system, ZDB2 drove PB-scale daily data and ran for 3 months without restart or shutdown in an unattended environment.
6. Out of hell, facing the sun: keep to the underlying logic that a database = a custom data engine.

### ZDB2 next steps: continuous updates in the future

There is no plan to promote it front and center for now, but ZDB2 will be open sourced along with some related demos. The underlying reason is that I am a programmer and my relationship with the world is that the world needs my contribution while it is always calculating and plagiarizing me — but the world cannot stop my contributing. For a long time the world and I have been walking a balance beam together, which is the original intent of open-sourcing only technology rather than projects: embrace technology and build an open-source filter mechanism.

Because ZDB2 has big-data support capability, it will very likely, when certain conditions hold, become an excellent data foundation at the low level in the future. Only a custom data engine can handle every need.

---

## 1.4 Introducing and heavily optimizing the ZNet system

ZNet represents the whole backend server system, with upper-layer architectures built on ZNet.

- See GitHub for details: https://github.com/PassByYou888/ZNet
- p2pVM is the next-generation communication layer: replacing physical sockets.
- C4 represents large-scale servers: replacing two-channel interaction and providing the large-scale backend foundation.

From a macro view: C4 system + ZDB2 system + BigList system + Core system.

This combination is only available in 1.4 or future versions.

The data engine of the ZDB2 backend system is unique; the ZNet backend server works almost entirely on a thread model (any request with latency above 100ms is pulled by a thread); the BigList system brings large-capacity gains to the data chain; C4 provides an advanced architecture for the server backend.

In the Pascal community many programmers work via design patterns and bring beginner-friendly backend frameworks to newcomers; they have very deep computer-science backgrounds. That creates a situation where user and designer are in a dependency relation, not mutual dependence: when the designer cannot improve, the user is left passive. In real life and work, when signs of something new appear, many people notice it, but if the designer cannot master it, users downstream of the designer have nowhere to start.

Take some of Delphi's programmers and designers: their job is to maintain and develop Delphi. In 2016 I saw them still struggling with OpenGL basics, clearly having missed the historic shift from OpenGL 1.x (fixed pipeline) to OpenGL 2.0 (programmable pipeline); Delphi took the commercial route of acquiring DXScene and pushed FMX to the front — a passive move, not a pioneering one. If a designer hits self-imposed limits halfway, the project cannot reach the bar and users become very, very passive.

Summary: ZNet represents the entire future backend server system; stay open, keep upgrading.

---

## 1.4 Introducing and optimizing the computer-graphics system

DrawEngine (DE for short) is positioned as lightweight + standardized; it needs a render-output interface and sits at the front-end user layer.

Graphics API standards come from Khronos, and software/hardware vendors have their own conventions; most of these show up in pixel layout, pixel optimization and API optimization.

There are also many graphics APIs — Metal, OpenGL, GLES, Vulkan, D3D — which means a renderer that supports every platform and API needs a large number of interfaces, and those interfaces upgrade very quickly, making render engines hard to develop and maintain. DE's positioning avoids those standard interfaces and platformization: it is middleware — renderer APIs may differ widely, but as long as the renderer supports at least one API family on the target platform, that is fine.

FMX's low level is a renderer and does a decent job of multi-platform API support; it can be used for games and VR. DE uses FMX as an output interface but is not limited to FMX. DE is not a renderer.

DrawEngine does not simply let a program write the whole pipeline, because rendering needs data sources — video, images, various wireframes — and most of the time these are supported by toolchains, backends and content-production systems. A pure-code route cannot handle that.

On the other hand, DE has a certain global view of computer graphics and walks its own path.

In the 1.4 update, DrawEngine's render scheduling was heavily optimized.

**Computer-graphics solution components**

### Raster system

- Agg branch: libraries prefixed Agg, solving line smoothness.
- Projection branch: composed of the raster-font branch, the scaling branch and the API-support branch.
- CV branch: composed of the morphology branch and the pixel-segmentation branch.

### Rendering system

- Text rendering: colored text, skewed text, custom fonts, scripted text.
- Image rendering: without an output interface it goes through the raster path; with one it goes through the renderer path.
- Wireframe drawing and filling: atomic operations on points, lines and circles, extended with many high-level APIs.
- Command queue: separates render-API calls from physical output drawing, using at least two threads for speed.
- Particles: an important branch for effects and visual work.
- Motion engine: motion is a subsystem any render engine must support; it unifies conventions and reduces motion-rendering code. The motion engine is a branch newly introduced in 1.4.
- Scene support: for complex projects such as 2D games and AI modeling systems, scenes are a standard convention a render engine must support; in DE, scene rendering is used through APIs such as DrawInScene.

# Deployment and build

1. **First deploy the modeling toolchain; the open-source toolchain is confirmed to support modeling on your own**
[Modeling and production toolchain deployment](https://zpascal.net/%E9%A6%96%E6%AC%A1%E4%BD%BF%E7%94%A8%E5%BC%80%E6%BA%90%E7%89%88%E5%B7%A5%E5%85%B7%E9%93%BE.pdf)
2. **Prepare the compute engine**
[Compute engine deployment](https://zpascal.net/%E4%BD%BF%E7%94%A8%E5%BC%80%E5%8E%9F%E7%89%88%E8%AE%A1%E7%AE%97%E5%BC%95%E6%93%8E.pdf)
3. **Build instructions**
[Build instructions](https://zpascal.net/%E7%BC%96%E8%AF%91ZAI1.4%E5%BC%80%E6%BA%90%E7%89%88%E6%9C%AC%E6%BA%90%E7%A0%81.pdf)

---

## Deploying the AI-Demo runtime data

- The runtime data AI-Demo needs: unzip it into `Z-AI1.4\AI-demo\Binary\` [download](https://pan.baidu.com/s/1Lr9MIOFqeS1-73igPUwKwQ?pwd=8888); both the archive password and the extraction password are **8888**.
- Unzip the runtime data first and then overwrite with the compute engine; reversing the order can lead to unpredictable results.

# Modeling primer and guide

Please read: [the 1.34 legacy documentation](https://zpascal.net/OLD_Index.html)

# GPU support

Please read: [details](https://zpascal.net/GPU_Support.htm)

# Delphi build results (tested with XE10.4.2 and XE11.3)

- **x86** — AI-Demo, tools, Net-tools, Net-Advance-Demo, Net-C4-Demo, Net-demo all pass
- **x64** — AI-Demo, tools, Net-tools, Net-Advance-Demo, Net-C4-Demo, Net-demo all pass
- **MKL64** — AI-Demo, tools, Net-tools, Net-Advance-Demo, Net-C4-Demo, Net-demo all pass
- **CUDA10** — AI-Demo, tools, Net-tools, Net-Advance-Demo, Net-C4-Demo, Net-demo all pass
- **CUDA11** — AI-Demo, tools, Net-tools, Net-Advance-Demo, Net-C4-Demo, Net-demo all pass
- **CUDA12** — AI-Demo, tools, Net-tools, Net-Advance-Demo, Net-C4-Demo, Net-demo all pass

# FPC build results

**The FPC compiler passes every library in the `source` directory; subdirectories of `source` are platform-specific and not supported by FPC.**

# Questions are welcome in the zAI machine-learning group

- QQ group: 811381795
- Or add the author directly: QQ 600585

End

2023-7-26

---

## Project dependencies

- Toolchains, third-party components, models and other dependencies needed for building and running are described in the sections above.
- Related repositories and projects:[ZNet](https://github.com/PassByYou888/ZNet)。

---

## Technology Systems

Classified by source files:

- AI (S17)
- Rendering and graphics (S09)
- Algorithms (S10)
- Server: low-level networking and I/O engine (S03), legacy ZNet direct-connect network (S04), C4 server (S05)
- Foundation library (S01)
- Object data and storage (S02)
- H.264 video codec (S13)

---

## Code Statistics

- Code lines (non-empty, non-comment): 1,144,174
- Physical lines: 1,487,626
- Code files: 1,504
- Language breakdown: Pascal 1,135,873 (99.3%); C/C++ 6,942 (0.6%); ASM 1,231 (0.1%); Shell/Bat/PS 128 (0.0%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and, based on statistical estimates, an average of 3 or more failed attempts per project; here we conservatively assume 3 failures (1 success + 3 failed retries = 4 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.
>
> No project is conjured out of thin air: every project is built through repeated failures, setbacks, and retries, which is the normal way an AI agent develops software. Before agents and the AI era became mainstream, the author also frequently overturned his own designs and architectures; each overturn was a step forward, and each overturn meant starting over from scratch. Traces of this evolution can be seen in projects such as ZServer4D and in the path from ZNet to ZNetV2.

- Source size: about 14,180,241 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 283,604,820 input tokens, about 113,441,928 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥5,615（$791）
- Claude (Claude Sonnet 5.5/5.6): about ¥12,082（$1,702）
- GPT (GPT-6.2 Sol): about ¥12,082（$1,702）

---

## Licensing and legal risk self-assessment checklist

> This checklist is an engineering self-assessment. It is not legal advice and does not warrant clean title; read the root `LICENSE`, `THIRD_PARTY_NOTICES.md` and `LICENSES/` before use or distribution.

- **Root license**: MIT (see the root `LICENSE`); third-party components (if any) retain their own licenses.
- **Source redistribution**: keep the root `LICENSE`, copyright notices, source-file headers and third-party license notices; when modifying third-party files, keep the original notices and state the changes.
- **Binary and model distribution**: ship this repository's license and third-party notices with the package; if Release assets contain third-party libraries or models, attach their full license texts and attribution as required upstream.
- **Commercial / closed-source distribution**: you may use the original parts after retaining the copyright and license notices; if GPL/LGPL/proprietary third-party files are included, check their obligations item by item and replace them or obtain a license first.
- **Patents and standards**: where codecs, algorithms, models or industry standards are involved, the repository license grants no patent license; perform your own FTO / patent assessment before commercial distribution.
- **No warranty**: the software is provided "as is", without warranties of merchantability, fitness for a particular purpose or non-infringement; use at your own risk.
- **Conclusion**: if you cannot accept any residual risk above, replace the relevant components, obtain a license, or stop using or distributing the project.

## About the author

**Lao Zhang (QQ: 600585)** — independent developer (PassByYou888), long-time maintainer of the Z-series open-source projects. Projects and feedback: <https://github.com/PassByYou888>.
