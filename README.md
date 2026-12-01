# Ovia Inc — Agent Reach (fork of Panniantong/Agent-Reach)

<img src="docs/assets/logo-1.png" alt="Ovia Inc — logo image from the upstream project assets for Agent Reach" width="180"/>

We maintain this fork of [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach), a Python command-line tool that gives an AI agent read and search access across the internet in one install, with no API fees charged by the tool itself. Upstream credit: Panniantong and contributors. Licence: MIT (see LICENSE in this repository).

**Our main site:** https://oviainc.github.io/ai-services/

**Upstream repository:** https://github.com/Panniantong/Agent-Reach

## What this is

Agent Reach addresses a plain gap: an agent can write code, edit documents, and manage a project, yet reading a video transcript, searching a discussion forum, or opening a login-gated social post can each require a separate paid API, a separate tool, and a separate configuration. Agent Reach packages that reach as one CLI with one install instruction and a built-in health check.

At the fork point, the supported channels cover the open web and RSS feeds, YouTube subtitle extraction and video search, full-web semantic search, GitHub public repositories and search, Twitter / X reading, Bilibili search and video detail, Reddit search and reading after configuration, Facebook and Instagram through a browser session after configuration, XiaoHongShu search and reading after configuration, LinkedIn public pages, Boss Zhipin job search and job-description full text, V2EX posts, Xueqiu market and discussion reading, and Xiaoyuzhou podcast transcription. Several channels work with no configuration; the gated channels unlock after a guided setup step described in the upstream documentation.

The design underneath is routing, not a single scraper. Each platform is an ordered list of backends, a preferred route plus fallbacks, so when one access path stops working upstream can switch the next route in without a change at the point of use. The `agent-reach doctor` command reports which channels are reachable, which are not, and how to repair each one. Cookies stay on the local machine, and the package also ships an MCP server integration and skill files with task references for search, social, video, web, development, finance, and career work. The code requires Python 3.10 or newer.

## Story

Upstream opened the project under Panniantong on February 24, 2026, around a one-line proposition: give an agent eyes across the whole internet, through one CLI and no API fees. The project grew quickly in public, adding channels platform by platform and hardening each channel with fallback backends as platform access rules changed. By the fork point the channel set already spanned Western and Chinese platforms side by side, from YouTube, Reddit, and GitHub to Bilibili, XiaoHongShu, V2EX, Xueqiu, and Boss Zhipin, a breadth few single tools attempt.

We forked the project into the Oviainc collection on September 21, 2026, at the September 15, 2026 upstream snapshot. The fork sits in our collection in the knowledge and research group. Where the harness forks run agents and the data-access forks connect agents to databases, Agent Reach is the outward-facing read layer: the part that lets an agent go and look at what the public internet is actually saying before work begins.

What we evaluate here is agent research reach end to end: how the preferred-plus-fallback backend routing holds up as platforms change access rules, how far the no-API-fee claim carries across the channel set in practice, how useful the doctor diagnostic is when a channel breaks, how the local-only cookie shape fits privacy expectations, and how the MCP and skill packaging fit beside the other tool layers in the collection. Channel breadth is also the risk we evaluate: every added platform is a maintenance surface, so breadth and reliability are weighed together, never breadth alone.

After the fork point, upstream continued at pace, with 157 further commits through November 8, 2026, including fixes to Reddit, LinkedIn, and Instagram reading. That movement makes a sync a deliberate step, recorded in the sync section below, rather than a routine merge on this pass.

Where the project fits our work:

- **AI agents**: an agent that cannot read the internet works from memory alone. A single, health-checked reach layer gives research, checking, and monitoring tasks a dependable input across many platforms at once.
- **Context engineering**: reach is context supply. Which sources an agent can pull, in what form, and with what fallback when the first route fails decides the quality of the context a task starts from, before any model reasoning begins.
- **Business intelligence and data**: product reaction on social platforms, discussion-forum reports, video tutorials, job postings, and market discussion are primary sources for BI work. One CLI across those sources is the intake shape we evaluate for research and reporting.
- **Virtual production**: video platforms are part of the production research shelf: reading tutorials, transcripts, and published work on YouTube and Bilibili supports production learning and review beside the generation and capture forks.

## Modifications by Ovia Inc

Documentation only. Upstream code and content are unchanged from the fork point, except for documentation notes added in November 2026: a modification reference on November 4, 2026, replaced by this expanded treatment (Ovia section, story, and picture) on November 15, 2026. Where a later commit in this repository says otherwise, that commit governs.

## Sync status

Synced to upstream on November 30, 2026. This fork was taken on September 21, 2026 at the September 15, 2026 upstream snapshot (upstream commit a19a171, the Boss Zhipin channel addition) and carried documentation commits of our own from November 2026 (a modification reference on November 4, 2026, replaced and expanded on November 15, 2026). Upstream moved ahead by 162 commits after the fork point. On November 30, 2026 the fork was synced to upstream Panniantong/Agent-Reach by merging the upstream main branch, and the fork now stands at 0 behind upstream. The Ovia header above was preserved through the sync and re-applied on top of the current upstream README, so the upstream README below is the current upstream version, not the fork-point version.

## Related repositories

- [ai-services](https://github.com/Oviainc/ai-services): our flagship site: AI agents, machine learning in production, and AI products for business
- [mcp-toolbox-ovia-inc](https://github.com/Oviainc/mcp-toolbox-ovia-inc): the data-access layer of the collection: databases for agents, where Agent Reach covers the public internet for agents
- [agents-cli-ovia-inc-studio-labs](https://github.com/Oviainc/agents-cli-ovia-inc-studio-labs): the agent lifecycle tooling in the collection, beside the reach layer evaluated here
- [artificial-intelligence](https://github.com/Oviainc/artificial-intelligence): our learning and reference hub, with guides across agents, context engineering, data, and virtual production

## Working with us

Start from our site: https://oviainc.github.io/ai-services/, the contact form there is the fastest way to reach us.

## Licence

MIT: see LICENSE in this repository. Upstream credit remains with Panniantong and the upstream contributors.

---

Ovia Inc — Artificial Intelligence & Context Engineering. Based in Canada, working wherever the work is.

## Languages

The OVIA header in French and Spanish follows; the upstream body below stands in its original English.

### OVIA en français

# Ovia Inc — Agent Reach (bifurcation de Panniantong/Agent-Reach)

Nous maintenons cette bifurcation de [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach), un outil en ligne de commande Python qui donne à un agent IA un accès de lecture et de recherche à travers Internet en une seule installation, sans frais d'API facturés par l'outil lui-même. Crédit en amont : Panniantong et les contributeurs. Licence : MIT (voir LICENSE dans ce dépôt).

**Notre site principal :** https://oviainc.github.io/ai-services/

**Dépôt en amont :** https://github.com/Panniantong/Agent-Reach

#### Ce que c'est

Agent Reach répond à un vide simple : un agent peut écrire du code, modifier des documents et gérer un projet, et pourtant lire la transcription d'une vidéo, chercher dans un forum de discussion ou ouvrir une publication sociale protégée par une connexion peut exiger chaque fois une API payante distincte, un outil distinct et une configuration distincte. Agent Reach empaquette cette portée en une seule CLI, avec une seule instruction d'installation et un bilan de santé intégré.

Au point de bifurcation, les canaux pris en charge couvrent le Web ouvert et les flux RSS, l'extraction de sous-titres YouTube et la recherche vidéo, la recherche sémantique sur tout le Web, les dépôts publics GitHub et leur recherche, la lecture de Twitter / X, la recherche et le détail vidéo Bilibili, la recherche et la lecture Reddit après configuration, Facebook et Instagram par une session de navigateur après configuration, la recherche et la lecture XiaoHongShu après configuration, les pages publiques LinkedIn, la recherche d'emplois et le texte complet des descriptions de poste sur Boss Zhipin, les publications V2EX, la lecture des marchés et discussions Xueqiu, et la transcription des balados Xiaoyuzhou. Plusieurs canaux fonctionnent sans aucune configuration; les canaux protégés se débloquent après une étape de configuration guidée décrite dans la documentation en amont.

Le principe sous-jacent est le routage, et non un seul extracteur. Chaque plateforme est une liste ordonnée de dorsales, une route préférée plus des solutions de repli, de sorte que lorsqu'une voie d'accès cesse de fonctionner, l'amont peut activer la route suivante sans changement au point d'utilisation. La commande `agent-reach doctor` signale quels canaux sont joignables, lesquels ne le sont pas, et comment réparer chacun. Les témoins restent sur la machine locale, et le paquet livre aussi une intégration de serveur MCP et des fichiers de compétences avec des références de tâches pour la recherche, le social, la vidéo, le Web, le développement, la finance et la carrière. Le code exige Python 3.10 ou plus récent.

#### Récit

L'amont a ouvert le projet sous Panniantong le 24 février 2026, autour d'une proposition en une phrase : donner à un agent des yeux sur tout l'Internet, par une seule CLI et sans frais d'API. Le projet a grandi vite en public, ajoutant les canaux plateforme par plateforme et durcissant chaque canal avec des dorsales de repli à mesure que les règles d'accès des plateformes changeaient. Au point de bifurcation, l'ensemble des canaux couvrait déjà les plateformes occidentales et chinoises côte à côte, de YouTube, Reddit et GitHub à Bilibili, XiaoHongShu, V2EX, Xueqiu et Boss Zhipin, une ampleur que peu d'outils uniques tentent.

Nous avons bifurqué le projet dans la collection Oviainc le 21 septembre 2026, à l'instantané en amont du 15 septembre 2026. La bifurcation siège dans notre collection, dans le groupe connaissances et recherche. Là où les bifurcations de harnais font tourner les agents et où les bifurcations d'accès aux données relient les agents aux bases de données, Agent Reach est la couche de lecture tournée vers l'extérieur : la partie qui permet à un agent d'aller voir ce que l'Internet public dit réellement avant que le travail commence.

Ce que nous évaluons ici, c'est la portée de recherche des agents de bout en bout : comment le routage route préférée plus repli tient à mesure que les plateformes changent leurs règles d'accès, jusqu'où l'affirmation d'absence de frais d'API se vérifie dans la pratique sur l'ensemble des canaux, l'utilité du diagnostic doctor quand un canal se brise, l'adéquation de la forme témoins locaux seulement aux attentes de confidentialité, et l'adéquation de l'empaquetage MCP et compétences à côté des autres couches d'outils de la collection. L'ampleur des canaux est aussi le risque que nous évaluons : chaque plateforme ajoutée est une surface d'entretien, donc l'ampleur et la fiabilité se pèsent ensemble, jamais l'ampleur seule.

Là où le projet s'insère dans notre travail :

- **Agents IA :** un agent qui ne peut pas lire Internet travaille de mémoire seulement. Une couche de portée unique et vérifiée par bilan de santé donne aux tâches de recherche, de vérification et de surveillance un intrant fiable sur de nombreuses plateformes à la fois.
- **Ingénierie de contexte :** la portée est l'approvisionnement en contexte. Quelles sources un agent peut tirer, sous quelle forme, et avec quel repli quand la première route échoue décide de la qualité du contexte avec lequel une tâche commence, avant tout raisonnement du modèle.
- **Intelligence d'affaires et données :** la réaction aux produits sur les plateformes sociales, les rapports des forums de discussion, les tutoriels vidéo, les offres d'emploi et les discussions de marché sont des sources primaires pour le travail d'intelligence d'affaires. Une seule CLI sur ces sources est la forme d'admission que nous évaluons pour la recherche et les rapports.
- **Production virtuelle :** les plateformes vidéo font partie de l'étagère de recherche en production : lire les tutoriels, les transcriptions et les œuvres publiées sur YouTube et Bilibili soutient l'apprentissage et l'examen en production, à côté des bifurcations de génération et de capture.

### OVIA en español

# Ovia Inc — Agent Reach (bifurcación de Panniantong/Agent-Reach)

Mantenemos esta bifurcación de [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach), una herramienta de línea de comandos en Python que da a un agente de IA acceso de lectura y búsqueda en todo Internet con una sola instalación, sin tarifas de API cobradas por la propia herramienta. Crédito original: Panniantong y los colaboradores. Licencia: MIT (ver LICENSE en este repositorio).

**Nuestro sitio principal:** https://oviainc.github.io/ai-services/

**Repositorio original:** https://github.com/Panniantong/Agent-Reach

#### Qué es esto

Agent Reach responde a un vacío sencillo: un agente puede escribir código, editar documentos y gestionar un proyecto, y sin embargo leer la transcripción de un video, buscar en un foro de discusión o abrir una publicación social protegida por inicio de sesión puede requerir cada vez una API de pago distinta, una herramienta distinta y una configuración distinta. Agent Reach empaqueta ese alcance en una sola CLI, con una sola instrucción de instalación y una comprobación de estado integrada.

En el punto de bifurcación, los canales admitidos cubren la web abierta y los canales RSS, la extracción de subtítulos de YouTube y la búsqueda de videos, la búsqueda semántica en toda la web, los repositorios públicos de GitHub y su búsqueda, la lectura de Twitter / X, la búsqueda y el detalle de videos de Bilibili, la búsqueda y lectura de Reddit tras la configuración, Facebook e Instagram mediante una sesión de navegador tras la configuración, la búsqueda y lectura de XiaoHongShu tras la configuración, las páginas públicas de LinkedIn, la búsqueda de empleo y el texto completo de las descripciones de puestos en Boss Zhipin, las publicaciones de V2EX, la lectura de mercado y debates de Xueqiu, y la transcripción de pódcast de Xiaoyuzhou. Varios canales funcionan sin configuración alguna; los canales protegidos se desbloquean tras un paso de configuración guiado descrito en la documentación original.

El diseño subyacente es el enrutamiento, no un único extractor. Cada plataforma es una lista ordenada de respaldos, una ruta preferida más alternativas, de modo que cuando una vía de acceso deja de funcionar, el proyecto original puede activar la ruta siguiente sin cambios en el punto de uso. El comando `agent-reach doctor` informa qué canales están accesibles, cuáles no, y cómo reparar cada uno. Las cookies permanecen en la máquina local, y el paquete también incluye una integración de servidor MCP y archivos de habilidades con referencias de tareas para búsqueda, redes sociales, video, web, desarrollo, finanzas y empleo. El código requiere Python 3.10 o posterior.

#### Historia

El proyecto original se abrió bajo Panniantong el 24 de febrero de 2026, en torno a una propuesta de una frase: dar a un agente ojos en todo Internet, mediante una sola CLI y sin tarifas de API. El proyecto creció rápido en público, añadiendo canales plataforma a plataforma y reforzando cada canal con respaldos alternativos a medida que cambiaban las reglas de acceso de las plataformas. En el punto de bifurcación, el conjunto de canales ya abarcaba plataformas occidentales y chinas lado a lado, desde YouTube, Reddit y GitHub hasta Bilibili, XiaoHongShu, V2EX, Xueqiu y Boss Zhipin, una amplitud que pocas herramientas únicas intentan.

Bifurcamos el proyecto dentro de la colección Oviainc el 21 de septiembre de 2026, en la instantánea original del 15 de septiembre de 2026. La bifurcación está en nuestra colección, en el grupo de conocimiento e investigación. Donde las bifurcaciones de arnés ejecutan agentes y las bifurcaciones de acceso a datos conectan agentes con bases de datos, Agent Reach es la capa de lectura orientada al exterior: la parte que permite a un agente ir a ver lo que el Internet público está diciendo en realidad antes de que empiece el trabajo.

Lo que evaluamos aquí es el alcance de investigación de los agentes de principio a fin: cómo se mantiene el enrutamiento de ruta preferida más alternativa a medida que las plataformas cambian las reglas de acceso, hasta dónde llega en la práctica la afirmación de ausencia de tarifas de API en todo el conjunto de canales, qué tan útil es el diagnóstico doctor cuando un canal se rompe, cómo encaja la forma de cookies solo locales con las expectativas de privacidad, y cómo encaja el empaquetado MCP y de habilidades junto a las demás capas de herramientas de la colección. La amplitud de canales es también el riesgo que evaluamos: cada plataforma añadida es una superficie de mantenimiento, así que amplitud y fiabilidad se pesan juntas, nunca la amplitud sola.

Dónde encaja el proyecto en nuestro trabajo:

- **Agentes de IA:** un agente que no puede leer Internet trabaja solo de memoria. Una capa de alcance única y con comprobación de estado da a las tareas de investigación, verificación y monitoreo una entrada confiable en muchas plataformas a la vez.
- **Ingeniería de contexto:** el alcance es suministro de contexto. Qué fuentes puede obtener un agente, en qué forma y con qué alternativa cuando falla la primera ruta decide la calidad del contexto con el que empieza una tarea, antes de cualquier razonamiento del modelo.
- **Inteligencia de negocios y datos:** la reacción a los productos en plataformas sociales, los informes de foros de discusión, los tutoriales en video, las ofertas de empleo y los debates de mercado son fuentes primarias para el trabajo de inteligencia de negocios. Una sola CLI sobre esas fuentes es la forma de entrada que evaluamos para investigación e informes.
- **Producción virtual:** las plataformas de video forman parte del estante de investigación de producción: leer tutoriales, transcripciones y obras publicadas en YouTube y Bilibili apoya el aprendizaje y la revisión de producción, junto a las bifurcaciones de generación y captura.

---


<h1 align="center">👁️ Agent Reach</h1>

<p align="center">
  <strong>让 AI Agent 够得着它自己上不去的互联网</strong>
</p>

<p align="center">
  让你的 Agent 直接搜索和阅读 X、Reddit、YouTube、小红书……
</p>

<p align="center">
  <a href="https://trendshift.io/repositories/24387"><img src="https://trendshift.io/api/badge/repositories/24387" alt="Trendshift GitHub Trending #1 Repository of the Day"></a>
  <a href="https://star-history.com/#Panniantong/Agent-Reach&Date"><img src="https://api.star-history.com/badge?repo=Panniantong/Agent-Reach" alt="Star History Rank" width="196" height="55"></a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge" alt="MIT License"></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10+-green.svg?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+"></a>
  <a href="https://github.com/Panniantong/agent-reach/stargazers"><img src="https://img.shields.io/github/stars/Panniantong/agent-reach?style=for-the-badge" alt="GitHub Stars"></a>
</p>

<p align="center">
  <a href="#快速上手">快速开始</a> · <a href="docs/README_en.md">English</a>
</p>

<p align="center">
  <a href="https://discord.gg/FN6hpGrYKg"><img src="https://img.shields.io/badge/Discord-加入社区-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="加入 Agent Reach Discord 社区"></a>
</p>

<p align="center">
  💬 有问题、想要新平台、或者想看看别人怎么用？来 <a href="https://discord.gg/FN6hpGrYKg">Discord</a> 聊聊。
</p>

---

## ❤️赞助商

> [想出现在这里？](mailto:pnt01@foxmail.com)

<details>
<summary>点击展开</summary>

<table>
<tr>
<td width="180" align="center"><a href="https://get.brightdata.com/bdenai"><img src="docs/assets/sponsors/brightdata.png" alt="Bright Data 亮数据" width="150"></a></td>
<td><a href="https://get.brightdata.com/bdenai">Bright Data 亮数据</a> | 全球领先的数据采集基础设施。Scraper Studio 智能爬取器让你用自然语言一键生成爬虫，无需写代码；Unlocker 网站解锁器自动绕过反爬虫机制，轻松采集 Amazon、Google、LinkedIn、TikTok 等复杂网站数据。内置 350+ 现成 API 集成，覆盖电商、社交、搜索、地图等全品类数据源，直接调用开箱即用。1.5 亿+ 全球真实住宅 IP 保障采集稳定性。每月免费 5,000 次请求，<a href="https://get.brightdata.com/bdenai">立即免费注册</a>。</td>
</tr>
<tr>
<td width="180" align="center"><a href="https://www.rapidproxy.io/?ref=pann"><img src="docs/assets/sponsors/rapidproxy.png" alt="Rapidproxy" width="150"></a></td>
<td><a href="https://www.rapidproxy.io/?ref=pann">RapidProxy</a> 是专为开发者打造的数据采集代理解决方案，提供稳定可靠的住宅代理服务。拥有 9000 万+ 全球住宅 IP，覆盖 200+ 国家和地区，支持智能轮换与精准地理定位，可用于网页抓取、AI 数据采集与训练、SEO 监控、电商数据分析等场景，帮助提升数据采集效率与稳定性。支持 Playwright、Selenium、Puppeteer 等主流自动化框架，流量永久有效，价格低至 $0.55/GB，<a href="https://www.rapidproxy.io/?ref=pann">支持免费测试</a>。</td>
</tr>
<tr>
<td width="180" align="center"><a href="https://www.browseract.ai/Agent"><img src="docs/assets/sponsors/browseract.png" alt="BrowserAct" width="150"></a></td>
<td><a href="https://www.browseract.ai/Agent">BrowserAct</a> 支持从 Amazon、LinkedIn、X、Google Maps 等复杂网站提取你需要的任意数据。你只需用自然语言描述抓取需求，Agent 就会基于真实浏览器自动探索并测试页面流程，生成可靠、可复用的数据采集 Bot，并返回结构化结果。无需手动构建爬虫，无需编写代码。BrowserAct 内置隐身浏览、验证码处理和高质量住宅代理，帮助你更稳定地完成复杂网页数据采集。新用户注册即送 1000 积分，<a href="https://www.browseract.ai/Agent">立即免费试用</a>。</td>
</tr>
<tr>
<td width="180" align="center"><a href="https://www.tencentcloud.com/act/pro/intl-openclaw?referral_code=G76Y819A&amp;lang=zh&amp;pg="><img src="docs/assets/sponsors/tencent-cloud.svg" alt="腾讯云 OpenClaw" width="150"></a></td>
<td>在腾讯云 Lighthouse 秒级部署 OpenClaw 全能助手，可通过对话丝滑接入 Agent Reach，给你的 OpenClaw 一键装上互联网能力。</td>
</tr>
</table>

</details>

---

## 为什么需要 Agent Reach？

**Agent Reach 让你的 Agent 真正连上互联网，用上它自己够不着的平台和能力。**

Claude Code、Codex、Hermes Agent、OpenClaw 这类 CLI Agent 自带搜索和网页读取，但下面这些它们基本够不着：

- **要登录才能用的功能**：在小红书搜笔记、在 X 查账号动态、读职位详情等。
- **视频里的内容**：B站和 YouTube 的字幕，以及 YouTube 视频、小宇宙播客的语音转文字。
- **中文平台**：B站、小红书、V2EX、雪球，通用搜索覆盖很差。
- **干净的结构化数据**：雪球行情、V2EX 帖子和回复、GitHub 仓库和 issue，拿到的是整理好的内容。

Agent Reach 把这些平台背后的工具替你装好、测好，Agent 一条命令就能用：

```bash
agent-reach channels                          # 有哪些渠道、每个渠道能做什么
agent-reach bilibili search "大模型"           # agent-reach <渠道> <动作> [参数]
agent-reach read https://www.v2ex.com/t/123   # 按链接自动选渠道
```

### ✅ 在你用之前，你可能想知道

- **适用于哪些 Agent？** 一切 Agent 都能用。
- **会碰我的浏览器和账号吗？** 要登录的平台用 Agent Reach 自己的专用浏览器，在后台运行、不弹窗。第一次用某个网站时，会把你 Chrome 里这个网站的登录复制一份过去，原浏览器不变，不读密码库。复制过来的通常是主账号，建议换成小号，做法见下面的"安全性"。详见[会话配置](agent_reach/skill/references/sessions.md)。

---

## 支持的平台

下表是当前版本的情况。

| 渠道 | 等级 | 能做什么 | 需要什么 |
|---|---|---|---|
| bilibili | 默认 | 搜索、视频信息、热门、字幕 | 无；字幕需要登录（扫码） |
| v2ex | 默认 | 热门、节点、帖子和回复、用户 | 无 |
| github | 默认 | 搜仓库、读仓库/README、读 issue 和 PR（含评论） | 无 |
| youtube | 默认 | 视频信息、搜索、字幕、语音转文字 | 无；转文字需要 Groq 或 OpenAI Key |
| web | 默认 | 网页搜索、网页阅读（保底） | 无 |
| xiaohongshu | 可选 | 搜笔记、读正文、看评论 | 登录 |
| xueqiu | 可选 | 实时行情、搜股票、热帖、热股 | 行情不用登录；热帖、热股要登录 |
| boss | 可选 | 搜职位和 JD | 登录 |
| xiaoyuzhou | 可选 | 播客转文字 | Groq Key |
| linkedin | 可选 | 搜职位、读职位详情 | 公开职位不用登录；站内搜索要登录 |
| reddit | 可选 | 搜帖子、读正文、看评论、看版块 | 登录 |
| twitter | 实验 | 搜推文、用户资料、用户推文、读推文串 | 登录 |
| facebook | 实验 | 搜索、主页资料 | 登录 |
| instagram | 实验 | 搜用户、主页资料、用户帖子 | 登录 |

- **默认**：装好就能用；不想要也可以去掉，以后更新不会再加回来。
- **可选**：说一句"帮我加上 XX"就开启，需要的软件会自动装好。
- **实验**：能用，但平台反爬更严，可能随时失效。

---

## 快速上手

把这句话发给你的 Agent：

```
帮我安装 Agent Reach：https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md
```

无论是安装还是升级，都只需要这一条命令就行了。

剩下的 Agent 自己做完。过程中你可能会被问到：

- **允许它执行命令**：如果 Agent 说自己不能运行命令，去它的设置里打开"允许执行命令"。
- **装 uv**：uv 是一个安装命令行程序的小工具，不需要管理员密码。电脑上没有的话 Agent 会先装它，会跟你说一声。
- **要不要加可选渠道**：装完后 Agent 会告诉你哪些已经能用（B站、V2EX、GitHub、YouTube、网页），以及还能加哪些。你选了再加，也可以以后随时说"帮我加上小红书"，一条命令就装好。

关于登录：部分平台会直接复用你电脑上已有的登录。想换成某个特定账号（比如小号），跟 Agent 说一声就行。Agent 从不替你登录，也不会要你的密码。

> ⚠️ PyPI 上叫 `agent-reach` 的包不是本项目，请勿从 PyPI 安装，只用 install.md 里的 GitHub 地址。

---

## 装好之后怎么管

Agent Reach 装的所有东西（各渠道的工具、登录、设置）都放在你电脑上同一个文件夹里（`~/.agent-reach/`），不散落到别处。所以升级、管理、删除都很省事，一句话就行。

直接用大白话跟 Agent 说：

| 你说 | 它会做什么 |
|---|---|
| "看看 Agent Reach 状态" | 告诉你每个渠道现在能不能用，哪些是上次还好、现在坏了 |
| "加上小红书" / "去掉小红书" | 开启并装好它需要的一切 / 关掉它，清掉它的登录和专用工具 |
| "小红书登录过期了" / "换个账号" / "退出登录" | 打开登录窗口，由你本人登录 / 清掉这个网站的登录 |
| "升级 Agent Reach" | 一次更新程序和各渠道的工具，并告诉你还需要做什么 |
| "卸载 Agent Reach" | 先列出要删的东西，你确认后再删 |
| "让另一个 AI 也能用" | 给那个 AI 也放一份使用说明 |

出了问题，Agent 会告诉你是哪个平台、什么原因、下一步怎么做。常见问题见 [troubleshooting.md](docs/troubleshooting.md)。

---

## 设计理念

### 🔌 每个平台 = 首选 + 备选的有序工具列表

每个平台的每个动作都有一个按顺序尝试的工具列表。比如读 B站视频先用 bili-cli，失败了自动换 B站公开接口；读网页先用 Jina Reader，再用 Exa。

```mermaid
flowchart LR
    A[Agent] -->|agent-reach 渠道 动作| B[Agent Reach]
    B --> C{按顺序尝试}
    C -->|首选| D[上游工具 1]
    C -->|失败时备选| E[上游工具 2]
    D --> F[结果]
    E --> F
    F --> A
```

平台改版、工具失效是常态。换工具只是调整这个列表，Agent 的用法不变。

---

## 安全性

- **只读**：只搜索和读取，不发帖、不评论、不点赞、不私信。
- **从不替你登录，也不要你的密码。** 部分平台会复用你电脑上已有的登录（只复制这一个网站，原浏览器不变）；确实需要重新登录时才打开专用窗口，由你本人完成。
- **专用浏览器只对你这台电脑开放**，别的电脑连不上它。
- **建议用小号登录。** 复用过来的通常是主账号，而平台可能限制自动访问的账号。想换成小号，跟 Agent 说一声就行。
- **Key 不要发在聊天里**：在你自己的终端里运行 `agent-reach configure groq-key` 填写。

### 🗑️ 卸载

跟 Agent 说"卸载 Agent Reach"。它会先列出要删的东西，你确认后再删。只删 Agent Reach 自己装的东西，你的其他文件和浏览器都不动。最后它会告诉你怎么删掉程序本身。

---

## ⭐ 为什么值得 Star

这个项目我自己每天在用，所以我会一直维护它。

- 有新需求或者大家提了想要的渠道，我会陆续加上
- 每个渠道我会尽量保证**能用、好用、免费**
- 平台改了反爬或者 API 变了，我会想办法解决

Star 一下，下次需要的时候能找到。⭐

---

## 致谢

[OpenCLI](https://github.com/jackwener/opencli) · [bili-cli](https://github.com/public-clis/bilibili-cli) · [boss-agent-cli](https://github.com/can4hou6joeng4/boss-agent-cli) · [yt-dlp](https://github.com/yt-dlp/yt-dlp) · [Jina Reader](https://github.com/jina-ai/reader) · [Exa](https://exa.ai)

## 联系

- 📧 **Email:** pnt01@foxmail.com

## 业务合作 / 交流群

有相关合作，或者想加交流群，加我微信，或直接加入 Discord 社区：

<p align="center">
  <img src="docs/wechat-group-qr.jpg" width="280" alt="WeChat QR">
  &nbsp;&nbsp;
  <a href="https://discord.gg/FN6hpGrYKg"><img src="https://img.shields.io/badge/Discord-加入社区-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="加入 Agent Reach Discord 社区"></a>
</p>

> Bug 反馈和功能请求请用 [GitHub Issues](https://github.com/Panniantong/Agent-Reach/issues)，更容易跟踪。

## 防骗提醒

Agent Reach 没有官方代币、币、投资产品、领取手续费活动、钱包连接，也没有 Solana/Pump.fun 项目。任何借用 Agent Reach 名字、GitHub 地址或作者身份的加密项目都与本仓库无关，请勿据此连接钱包或领取任何费用。

## License

[MIT](LICENSE)

## 友情链接

[Agent Skills Hub](https://agentskillshub.top/) — 找 Claude 技能和 MCP 服务器，不用猜哪个安全：133,000+ 个条目全部安全分级、质量评分，每 8 小时刷新。

[AtomGit 镜像](https://atomgit.com/qq_51337814/Agent-Reach) — Agent Reach 的 AtomGit 同步镜像，便于国内访问与克隆。

## Star History

<a href="https://www.star-history.com/?type=date&repos=Panniantong%2FAgent-Reach"><picture><source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=Panniantong/Agent-Reach&type=date&theme=dark&legend=top-left&sealed_token=K3_u-LJQTVURYu-38Tqa_VWJOSqMf_HbAw-QKSdGwEq6seqznugdIpXdSeztEdOutT40IBXwVxTmg8wS_OSygb5UWf1x8e-Fai6aygrjq6QH8vU09EcqQCN7atp-76HmxX-j9fnZ9NiSrLDNzK98TnXBFJ_Wb_y80I0nWr3O8DdGnLXFhAJgoNK3Jz8D" /><source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=Panniantong/Agent-Reach&type=date&legend=top-left&sealed_token=P2746KOq7grpS8Q-nrqEzci1-Z0-dOw-M3KEqju-l3TyF24NMyRDR7TnxdReJWlXyomoT4mjjqC28-2-c2G6CnzmS1hgYdEDiGPmLkmEqKP5tgjORXshdrUFxoSxTqmIKEMFFmGZUX1v3ec-q_XMyftTVWzluiQH7CvKoZ1uDKU3PJN05mO22u7qlLeG" /><img alt="Star History Chart" src="https://api.star-history.com/chart?repos=Panniantong/Agent-Reach&type=date&legend=top-left&sealed_token=P2746KOq7grpS8Q-nrqEzci1-Z0-dOw-M3KEqju-l3TyF24NMyRDR7TnxdReJWlXyomoT4mjjqC28-2-c2G6CnzmS1hgYdEDiGPmLkmEqKP5tgjORXshdrUFxoSxTqmIKEMFFmGZUX1v3ec-q_XMyftTVWzluiQH7CvKoZ1uDKU3PJN05mO22u7qlLeG" /></picture></a>
