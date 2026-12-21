简体中文 · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [Italiano](README.it.md) · [العربية](README.ar.md)

<p align="center">
  <img src="logo-full.png" alt="AI调度台" width="640">
</p>

# AI调度台

**把一群 AI 变成你的团队。**

AI调度台是一个「工作台的整合台」：把各家大模型拉进同一个空间，像带团队一样给它们派单、定规矩、看账本、做汇总——你只需要说要什么结果，调度、协调、接力、验收都由台子管。

- **中立**：不绑定任何一家模型厂商，谁强用谁，谁便宜用谁
- **省事**：一个入口管全部模型，不用在多个产品之间来回切换
- **数据不出机**：全部数据只存本地，不上云；你填的 Key 只存本机

## 当前状态（请先读）

**当前版本 V25（内部版本 3.2.0，Windows 桌面版），已正式发布，持续迭代中。** 如实说明边界：

- 已经真实打通：填自己的 Key 接入模型 → 私聊 / 群聊 → 三种派单 → 账本逐条记账，整条链已在桌面版跑通；九个专业空间（投资、编程、创作、办公、运营、调研、客服、财务、学习）全部到位；台子自带浏览器已做通（聊天里说一声，成员自己上网带回内容、带出处）
- 如实标注：千问网页登录、Windows 桌面操控**已接入、待真机复验**；语音输入改用系统听写（Win+H）；接口 Key 用系统保险箱（DPAPI）加密保存；Claude 网页登录仅支持手动聊天、不派单
- 在线更新已上线：整包更新走 electron-updater（源为本仓库 Releases 的 latest.yml），同版本小步热更新走仓库根目录的 `manifest.json`
- 已知问题仍在逐批修复；本仓库随版本持续更新，问题与进度以本页与 Release 说明为准
- macOS 版：1.7 的 dmg 已发布（见 v1.7 发布页）；2.2 的 Mac 版随后出

## 下载与打开

- **桌面版（完整功能）**：v2.2 已在 [Releases](../../releases) 发布，附件 `AIddt-Win-2.2.exe`（安装版：可选安装目录、语言与快捷方式，带卸载入口）。免注册、免激活、免上云，填入你自己在各家大模型的 Key 即可开始派单。校验值见 Release 说明
- **网页版（仅界面）**：本仓库的 [`index.html`](index.html) 是同一份单文件前端，可用浏览器直接打开查看界面；真实调用需要桌面版（前端要连本机后端）

## 界面一览

<p align="center">
  <img src="docs/screenshots/main.png" alt="主界面" width="860">
</p>
主界面：空间、成员、任务卡与派单同屏（全站唯一脸：深邃黑底、琥珀辉光；截图为早期版本，界面以现行版为准）。

<p align="center">
  <img src="docs/screenshots/arena.png" alt="同题竞技" width="860">
</p>
同题竞技：两位成员同题作答、互评打票，平局由用户点选裁定，结果卡当场落定。

<p align="center">
  <img src="docs/screenshots/leaderboard.png" alt="排行榜" width="860">
</p>
排行榜与走势：多榜可切，数据带来源与日期；走势图随每日快照累积生成，不画假线。

<p align="center">
  <img src="docs/screenshots/visual.png" alt="视觉页" width="860">
</p>
视觉页：可视化神经网络——成员在岗、任务流转实时呈现，计数可审计。

<p align="center">
  <img src="docs/screenshots/settings.png" alt="设置页" width="860">
</p>
设置页：成员接入、默认语言、动效风格都在这里管（界面风格已于 2.0 合成唯一脸，不再切换）。

## 2.2 更新日志（人话版）

【多了什么】派活会给新成员留机会了（留一成机会给还没攒够样本的成员试单，派给它的理由里如实写明是「探索单」，不再只认老成员）；断供换人的提示说人话了（成员掉线或被限流时，说清换到了谁、为什么换）。

【修了什么】大盘云图和信息板块恢复出数据了：板块轮动、成交额流向、时间轴在 2.1 里一直是空的（有个零件漏装进了包），这次接回来并加了出厂检查，以后每次装包前自动验；等数据超时会明说原因和上次成功时间、能直接重试，后端启动慢也不会再被误判成服务死了。删大文件不再丢东西：以前删大一点的内容，回收站存不下时会把原件和回收站两头都弄丢还报删好了，现在先把回收站存好、逐字确认无误才删原件，存不下就明说删不成、原件不动，恢复几百条内容也不再卡死界面。界面板块分得清了：明暗层次拉开、描边补回来，输入框有了自己的面，对话页和各空间的输入框统一成同一套。本地数据服务假死修好了，卡住能自己恢复。股票的提案、盘前卡、风控官并进了股票总览（顶栏按钮和独立面板撤掉，功能都在总览里）。新装打开只先放股票和设计两个空间，其余在加号里自己加，老用户现有空间一个不动。出站连接清单和长任务状态恢复显示（两段代码之前没被真正执行，已修好并加了装包前自动检查）；连接器清单和成员指南补进随包名单，首开不再目录空白。

【已知问题】安装包未签名，Windows 首次运行可能弹 SmartScreen，点「更多信息 → 仍要运行」即可；4 小时挂机长跑转真机补验；真限流（429）自动换人未验通（链已备好、三轮 640 次真调用没撞上真的限流）；标准库政策网页核查未跑通（政策类「已核查」状态先别全信）；创作空间主面三档缩放截图待真机补拍；个别小字压浅面对比偏低（观察项，不影响使用）。

## 2.1 更新日志（人话版）

【多了什么】台内网络代理（粘贴自己的订阅链接，台内流量自动走代理，界面只有粘链接、连接/断开和一行状态）；账本导出与厂商账单逐笔对账；派活按历史胜率选人；本地占用页与回收站（删掉的东西留 30 天可恢复）；手机随身入口（看进度、收成品、批拍板、语音交代）；接入成功率统计与买会员防坑指引。

【修了什么】断供自动换人补全（超时、限流、502/503/504、过载都自动换成员接着干）；数据脱敏两处漏检（诊断包导出更严）；权限判定把敏感路径读取纳入拦截；股票云图收盘口径（数据到 15:00 才算收盘定版，不再拿盘中数冒充收盘）；整包更新双源自动切换（中国镜像⇄美国直连）；任务模板二次打开无反应、派单理由不显示等空壳修复；底座 Electron 38 升到 45。

【已知问题】长跑 4 小时未在云端环境跑满，已转真机补验（安装后挂机验证）；安装包未签名，Windows 首次运行可能弹 SmartScreen，点「更多信息 → 仍要运行」即可。

## 2.0 更新日志（人话版）

多了什么——九个专业空间全部到位（投资、编程、创作、办公、运营、调研、客服、财务、学习），出厂预置九个、新建也只留这九个模板，每个空间打开第一眼就是那个行当的主场（投资是大盘云图、编程是整套编程工作台、创作是画布），不再是一排一样的对话框；多了全台总指挥口（一个聊天界面说话，选群派给那个群、不选管理员自动分发，每个空间里也有一条指挥条，同一套对话同一本账）；编程空间把 T3 Code 整个收进来（拆活、写代码、审查、交活一条线走完，用量如实记账、估算单列不混真花费）；换了新脸（深邃黑打底、琥珀色辉光，九个空间各有各的排版，动效风格在设置里四档自选：顺滑、利落、炫技、静稳）；自带浏览器做通了（聊天里说一声查什么，成员自己上网带回内容带出处，点来源链接在台子里打开不跳出去，没接口的数据也改由它实时抓）；六个空间补了真本事（财务复式记账出三张表、借贷不平会被拦，调研问卷能算可信度，学习按记忆曲线安排复习，办公块编辑能导出 Markdown，运营互动率真算，客服工单有时限和满意度盯着）。

换了什么——整包更新换新引擎（electron-updater，下载断了、装一半出问题自己退回上个能用的版本）；账本收成一本 SQLite 单账（导出能跟厂商账单逐笔对、对不上标出来）；接口 Key 进系统保险箱 DPAPI 加密存、明文清零，恢复出厂改版清得更彻底；语音改系统听写（Win+H），删掉约 2GB 旧语音包袱，图标换整套官方图标库；权限判定重做（按工具＋动作＋目标判，全权只拦真危险，批准沉淀成常设许可、可查可撤）。

修了什么——同题竞技整体不可用、个别私聊会话失效、连点两下重复建群、待拍板点「去裁决」跳错地方、视觉页上两个计数看着能点其实点不动，这五个出包关口逮到的毛病全修净；大盘云图钻取卡顿修好（单帧约 164ms 降到约 30ms），顺带修了会把钻取缩放冻住的老 bug；1.7 在真机上被点名的那批（图标不好用、管理员字找不到、多余的线、搜索缺信息、字体不协调、缩放没动效、点同意跳浏览器）逐条收口，并变成常驻考题每版复跑。

已知问题——视觉页在不支持 WebGPU 的老设备上如实显示「不支持」、其他页面照常用，真流转效果待 Windows 真机最后确认；多模型二审的 Gemini 一路因凭据缺位待补审（不拦发布、已登记）；DPAPI 真封存、整包真换版与中断回退、Win+H 真出字在真机清单里逐项终核；这一版先发 Windows，Mac 版随后；仍无代码签名证书，Windows 首次运行可能弹一次安全提醒。这一版没做的：连接器大目录（Composio）与 OAuth 8 家、股票专业卡灌数据与卖出通道、客户自带数据接口——顺延到 2.0 之后，已登记排期。

## 1.7 更新日志（人话版）

多了什么——派出去的活有了正经任务单（要交什么、权限多大、最多花多少、多久没动静算超时都写清，过程全程留痕，交活要过对账和审查，撤单是真停，还能并账和交接）；任务单能按接口直调、命令行、协议型三档执行；顶栏多了流转面板，聊天怎么转、任务单走到哪一步一条线看全，点一下跳回原处；多了第三个预置空间「视觉创作」（视频制作和设计制作两摊，模板选好填好点发送，管理员自动拆单分派，视频第一单先出静帧等你点头）；每个空间的总览能自己加减功能了（规则、连接器、账本、增加功能、减少功能一行齐，规则和连接器带建议）；股票空间更专业了（盘前准备、开仓提案、风控把关、纪律红线、群内观察池、收盘复盘进群聊，视觉页多了板块轮动和成交热度两个真数据视图，持仓盈亏百分比修好、多了行业分布卡、每天收盘自动攒一条净值）；数据自己会更新了（厂商从 16 家扩到 19 家、型号 31 条，目录和连接器清单走实时通道、过期如实标）；语音输入走本机独立转写链；（更正：此处原写「语音输入分了档、浏览器成员」已上线，与 1.7 实际包不符——语音分档未随 1.7 上线、后已删除，浏览器成员未接通、后已退役，2.0 改为系统听写与台子自带浏览器，2026-12-15 回改注记。）更新下载更稳了（整包先走中国代理镜像、连不上自动换美国直连、下载完自动验文件）。

修了什么——撤单不再被完成回调翻案（以前撤了单过一会儿自己又跑完还记账）；额度不够自动换人时系统记录只记一行、接手人真接着干；重启后草稿不丢（自动回填、自己清空的不复活）；第一次打开的步骤从 11 步减到 10 步；视觉创作面样式整段失效、页面顶上挂代码的问题修了并加了出厂检查；诊断包版本号不再写死报旧版；总览里资料库、已归档两张只有标题的卡修实了，归档的空间能找回。

撤了什么——总览原来的单个「加减功能」编辑入口，换成增加、减少两个窗口（能力没少）；背后的旧代码和 5 个词典死条目删净。

已知问题——股票那批专业卡（组合成绩、夏普、收益归因等 10 张）版式已摆好、数据在 1.8 接进来（行业分布已是真数据）；二审的 Gemini 一路因通道凭据缺位待补审（另两路已审完）；云端语音三家与浏览器成员待真机实测；8 家 OAuth 连接器注册中、办齐一家亮一家；Mac 版等 workflow 授权后同步出；本版仍无代码签名证书，Windows 首次运行可能弹一次安全提醒。1.6.2 升 1.7 这一跳仍走直连下载（老版本没有镜像路），装上 1.7 后再升级才走镜像。

## 1.6.2 更新日志（人话版）

多了什么——接入向导里能挑默认型号了（下拉选一个先用，全部型号照样都挂上、随时能换）；待办和自动化合到一个「事务」面板（在每个对话里点开，要你处理的事和这个对话的自动规则同处一面，不用再两个地方跑）；连接器目录里搜不到想要的能直接登记（按想要的人多少排补建先后）；检查更新改成二选一（国内镜像、国外直连，默认国内镜像，一条路不通自动换另一条，并写明走的是哪条）。

修了什么——切页面、切群聊、页内分段全改横滑（旧的滑出去、新的滑进来，不再一下跳过去）；弹窗变大变小改成四面缩放（以中间为准、宽和高一起变，不再突然蹦高）；成员回了个空内容不再算干完（派单自动换一位接着干、私聊里如实提示重发、账照实记）；大盘云图筛选切换不再卡（找格子的算法换了）、拖太远松手会自己弹回来、格子里的字不再压出框；输入框里那层淡淡的长方形框去掉（现在就是一个干净的圆胶囊，没有框里套框）；开屏没放完弹窗不再抢跑（落定之后先向导、后更新说明，一个关了才出下一个）；还没接上模型时向导每次打开软件都会出来、接上第一个就不再弹；打开搜索、待办这些面板时顶上的星空和滚动条不再跟着冻住；账本并进日志（账目、接口调用、运行动态合成一条时间流，四档筛选，月度汇总还在里面换个看法就能看）；订阅的自选主题输入框这次真挪到了面板第一位（把 1.6.1 没挪完的半截补齐）；设置里的「成员接口」改名「成员接入」，按网页登录、API Key、CLI、代理四条路拆开摆；任务单、环境打包、审查面三个功能在装好的软件里被拦住点不开的问题修了。

撤了什么——视觉页的视图切换钮和「列表」视图（每个空间固定看自带的视图：投资空间是大盘云图、其余是神经网络，不再来回切换）。

已知问题——视觉页线束的亮度还在等真机上的最终效果，个别设备上可能觉得偏亮或偏暗，后续版本接着校准；8 家 OAuth 连接器的应用注册由产品方逐家办理中，办齐一家亮一家；本版仍无代码签名证书，Windows 首次运行可能弹一次安全提醒。

## 1.6.1 更新日志（人话版）

多了什么——大盘云图搬进投资空间视觉页（全幅默认，神经网络、列表、云图三个视图一键切换）；字体大小三档设置（标准、较大、大，全站一起变、选了记住，图标不变）；新建空间时模板自带什么视觉直接写明、空间图标按模板自动配好；订阅信息时自选主题和关键词的输入框挪到面板最前面。

修了什么——视觉页线条流转卡（画面修前修后逐像素对照零差异，绘制开销大幅下降）；大盘云图数据改由台子自己在内部拉（不再靠产品外部的工程和凭据，有网就有数，断网先显示上次数据并标明状态，行业同步与厂商对照表种子一并随包进产品自跑）；干净环境首开逮到并修掉双进程抢写同一临时文件、能把拉数进程撞死的问题；设置页标题压字、页面宽度有的拉满有的半幅（全站统一拉满）；信息带关掉后选不回来（菜单列全部类别，点一下一步补订选中）；连接器添加后在「已添加」里看不见（存好就入列、标明待授权验通，不冒充已连接）；开屏动画没放完首次向导就抢跑；账本 5 个页签合并成 3 个（账本、日志、预算管控）；第一次打开 1 秒内被关掉时预置「投资」空间出不来的问题。

撤了什么——输入框旁的换空间小钮（换空间统一走顶部切换，打字草稿保留不丢）；输入框旁的「看屏幕」按钮（想让成员看屏幕直接说「看看我的屏幕」，没有能看图的成员时先提醒、不白截）；设置里的「连接器授权应用」填钥匙表单（接口和应用钥匙由产品方配好随台子出厂，你只管点连接、登录授权；没配好的如实标「暂未开放」）；待办中心的自动化区（自动化改到每个群聊、每个成员私聊里，各管各的规则，存量规则自动归位）。

## 1.6 更新日志（人话版）

多了什么——输入框空间快切（不退列表就能换空间，草稿按空间隔离）；审查面（派单改动三栏对照：文件、逐行差异、状态时间线，边看边问）；环境打包带走（普通包不带 Key、完整包口令加密，导入先看清单、能一键退回）；导航可编排（页签拖动换位、顺序落盘）；待办中心（待拍板集中处理、可延期、到期自动回箱）；自动化搬进待办中心（独立页下线）；成员多路接入标记与逐路切换、代理接入进推荐（验通才亮）、百炼一次性码接入；8 家 OAuth 连接器凭据可在设置页填写（加密存本机、保存即生效）；投资空间大盘云图（全市场热力图 5 秒刷新、面积随涨跌流变、苹果式滚轮缩放、交易所与板块筛选、行业数据整表每日自动对账）；全站字体统一；正式安装版（1.6 起只发安装版，带安装向导与卸载入口）。

修了什么——内嵌接入改真闸（只有真能执行的厂商放行、测通才落库，其余置灰注明）；API 接入补检测守卫（没检测不许报已连接）；信息板块状态改由每类自身抓取结果驱动（不再全体假装抓取中、无源如实标注）；更新框架补齐（国内镜像默认源、备用源自动轮换、断点续传、真百分比进度、发布源下拉菜单）；数据目录热更新通道落盘（过期亮标记）；审查面死循环存量 bug 修复；设置页板块 7 并 4；云电脑整套四处退场删净、建议箱移位；死代码清理约 56KB。

已知问题——视觉页已换 WebGPU 新引擎，画面与帧率以真显卡真机终判为准，不支持 WebGPU 的老设备视觉页如实显示不支持状态（其他页不受影响）；大盘云图北交所 86 只行业归属待整表通道恢复后日同步自动清零（占流通市值约 0.07%）；Agent HUD 时间线延后 1.7；8 家 OAuth 连接器待用户本人在各家后台完成应用注册（清单与填写位已备好）；数据服务统一化排 1.7；本版仍无代码签名证书，Windows 首次运行可能弹一次安全提醒。

## 1.5 更新日志（人话版）

多了什么——附件全类型（图片、文档、表格、PPT、视频和各种文件都能发，带大小上限与超限拦截）；成员工具集真接通（看屏幕等 16 个工具，成员干活时能真调用）；连接器按需添加（12 个外部服务，连接前逐项写明要什么权限）；建议箱台内直提（不用跳网页）；新开屏（5 秒、全程可跳过）；开机自启接真；成员卡新增「删除成员」，接管面板可直接重填 Key。

修了什么——视觉页卡顿专项修（画法换省力做法、画面逐像素不变、开销降下来，降级时不再冻住流动的线）；健康自检与成员卡同步打通（成员卡改了 Key，自检测的就是新 Key，并注明测的是哪一把）；成员回复加身份色背景、回复语言跟随用户；署名只显示当前型号一个名字；在岗计数改真状态；删成员没反应、云电脑面板按钮失效等一并根治；英文模式中英残留清零，一句译反的产品承诺已改正。

减了什么——判定依据面板、音量设置、星空开关、动效强度设置、提醒试听按钮撤除；设置页重排为单列＋胶囊分段；重复的「导出配置 JSON」按钮下线，导出只走一条路。

已知问题（如实列）——
1. 千问自检事故的最终归因待真机定死：成员卡与自检之间的同步结构问题已查明并在本版修复，那一次到底是「同步没送达」还是「粘贴的 Key 本身不对」，要在真机上按定位步骤走一遍才能最终定死
2. 8 个连接器（Gmail、Google 日历、Drive、Docs、Outlook 日历、Notion、Slack、GitLab）还差用开发者账号注册应用这一步，办齐前点连接会如实提示暂不可用；GitHub 现在就能连
3. 视觉页帧率与长跑待真机终判（无头环境测不了帧率）
4. 关闭提醒的 Windows 原生往返（选托盘/选退出/记住选择）待真机验
5. 英文审查后段约 1/3 为机械扫描补查（审查通道额度中途耗尽），个别英文用词排下一版继续修，中文模式不受影响

## 1.4 更新日志（人话版）

多了什么——视觉页神经网络上线（成员流转实时可见、真数据）；引用回复（真带被引内容）；一个 Key 带全部型号、面板随时切；左列可拖宽/折叠；自动化通栏排版、编辑框可拖高并记住高度。

修了什么——流式回复自动跟随滚动且不拽回；聊天文字可拖选、链接可复制地址；切型号后账本按实际型号记账；同题竞技结果不完整如实标注、不假完成；编辑框高度恢复加上限钳制；错误编号补登记（提示带人话说明与下一步）。

已知问题（如实列）——
1. 千问成员暂时连不上：台子里千问成员的 Key 被上游拒绝（不是台子的 bug），换一个有效 Key 即可恢复；恢复前千问相关的两个场景（型号子项、双成员竞技互评）还没验满
2. 英文模式还有少量中文/英文文案残留：成员通道菜单等个别浮层有中英混合，个别英文文案不够地道；已排进 1.5 一并修，中文模式不受影响
3. 同题竞技中断后会留一条「已中断」记录：不影响结果与账本
4. 设置页「提醒」卡副题有一条旧文案残留，已记 1.5 文案批
5. 神经网络视觉页帧率与长跑请在真机上看流畅度（无头环境测不了帧率）

## 已实现的功能（1.5）

- **空间与成员**：多个空间各自独立，成员、管理员按空间配置；成员带备注、职责、实时活量状态
- **三种派单方式**：并行、接力、同题竞技；任务带进度、失败重试与中止，完成以真答案落屏并通过验收为准；竞技计票只认结构化选票，平局亮裁定依据
- **协调规矩**：指派＋确认、胜率优先、讨论熔断、认领锁、管理员裁决为准；规矩可开关、可新增
- **额度自动切换**：成员执行中撞额度不足或限流时，自动按备选链切给下一位，带上原任务和已完成部分继续
- **账本与日志**：每次调用按真实用量计价记账，调用日志、成员绩效档案可查
- **记忆与规则**：共享记忆层全员同步；规则总览、台子底线（失败如实报、敏感动作先批准、数据只存本地）
- **工具层**：CLI 真内嵌执行、浏览器操控（CDP，危险点击任何模式先批准）、看屏幕识别、技能真调用、抓取兜底（Scrapling 未就位时走公开阅读通道）；网页登录接入（千问先行）与 Windows 桌面操控已接入、待真机复验；语音输入为本地转写，首次使用时在本机安装转写环境
- **界面双脸**：A「深邃材质」与 B「编辑极简」在设置里可切换、默认 B；顶栏在任何风格下保持原样
- **信息**（顶栏搜索浮层）：模型排行榜（多榜＋走势图）、厂商动态、官方优惠信息、技能建议；数据带来源与日期，不编造；信息类别由用户自选订阅，没选的不抓
- **实时信息带**：副标题栏滚动带，内容由「信息自选」单选驱动，无缝滚动
- **视觉页**：可视化神经网络实时版（1.4 上线：成员流转实时可见、真数据）与成员星图，流转带方向带状态
- **辅助功能**：待办中心、建议箱（提交直达本仓库 Issues）、右侧预览滑窗、云电脑推荐
- **首次启动向导**：接入第一个模型 → 连通检测 → 首次启动推荐 → 选成员与管理员 → 建第一个空间 → 完成
- **在线更新**：小更新只下变化文件、校验后替换、可回滚；大版本下整包。发布源预置为本仓库 `manifest.json`（v1.3 上线，1.4 沿用）

## 技术说明

- 前端为单个 HTML 文件（全部 CSS 与 JavaScript 内含，零依赖、零构建），桌面端以同一份前端用 Electron 打包，后端只跑在本机
- 界面中英双语；信息按默认语言分地区供源（中文走国内源、英文走 GDELT 与各家官方源）
- 深色界面，设计语言「拂辉」（Whispering Radiance）：光随鼠标走，选中只靠变亮，无框无色块
- 接入形态为「内嵌」：台子作为宿主拉起各家官方 CLI 或网页版，用你自己的账号，平台不中转、不保存 Key 到云端

## Logo

<p>
  <img src="logo-icon.png" alt="AI调度台 Logo" width="160">
</p>

一笔画 Logo：一条线从左水平而来，绕圆一整圈，再向右出去——调度，就是让所有能力在一根线上流转。

---

AI调度台仍在持续开发中，本仓库随版本迭代更新。

---
---

# AI Dispatch Desk (English)

**Turn a group of AIs into your team.**

AI Dispatch Desk is an "integrator of workbenches": it brings large models from different providers into one space, where you dispatch tasks to them, set the rules, check the ledger, and review summaries — just like leading a team. You only say what result you want; dispatching, coordination, relaying, and acceptance are all handled by the desk.

- **Neutral**: not tied to any single model provider — use whoever is strongest, whoever is cheapest
- **Effortless**: one entry point for all models, no switching between multiple products
- **Your data stays on your machine**: all data is stored locally only, never in the cloud; keys you enter never leave your machine

## Current status (please read first)

**Current version: 1.5 (Windows desktop), officially released and updated continuously.** The boundaries, stated plainly:

- Working for real today: bring your own API key → connect a model → private/group chat → three dispatch modes → every call booked in the ledger; the full chain runs end to end in the desktop build, and the 16-piece tool layer is connected (see the feature list)
- Stated honestly: Qwen web-login and Windows desktop control are **connected, pending real-machine re-verification**; the voice-input transcription environment installs on this machine at first use; Claude web-login supports manual chat only, no dispatch
- Online updates are live: the update source is preset to `manifest.json` at this repository's root, so checking for updates works out of the box
- Known issues remain and are being fixed batch by batch; see this page and the Release notes for the current state
- A macOS build (same front end, packaged with Electron) is planned but not yet released

## Download

- **Desktop (full features)**: v1.5 is published under [Releases](../../releases) as `AI-Dispatch-Desk-1.5-win-x64.exe` (portable, no install). No registration, no activation, no cloud — enter your own provider keys and start dispatching. Checksums are in the Release notes
- **Web (interface only)**: [`index.html`](index.html) in this repository is the same single-file front end and opens directly in a browser for a look at the interface; real model calls require the desktop edition (the front end talks to a local back end)

## Screenshots

<p align="center">
  <img src="docs/screenshots/main.png" alt="Main window" width="860">
</p>
Main window: space, members, task card and dispatch in one view (default face B, "Editorial Minimal").

<p align="center">
  <img src="docs/screenshots/arena.png" alt="Same-task arena" width="860">
</p>
Same-task arena: two members answer the same task, vote on each other; a tie is decided by your pick and the result card lands immediately.

<p align="center">
  <img src="docs/screenshots/leaderboard.png" alt="Leaderboards" width="860">
</p>
Leaderboards and trend chart: multiple boards, every figure carries a source and a date; the trend line accumulates from daily snapshots — no fabricated lines.

<p align="center">
  <img src="docs/screenshots/visual.png" alt="Visual page" width="860">
</p>
Visual page: the visual neural network — members on duty and task flow in real time, with auditable counters.

<p align="center">
  <img src="docs/screenshots/settings.png" alt="Settings" width="860">
</p>
Settings: two switchable faces (Deep Material / Editorial Minimal), member connections, default language and sounds are managed here.

## What's new in 1.5 (in plain words)

New — attachments of every type (images, documents, spreadsheets, slides, videos and other files, with size limits and over-limit blocking before send); the member tool set is truly connected (16 tools including screen viewing, callable by members while they work); connectors added on demand (12 external services, each stating up front what permissions it needs); the suggestion box posts straight from inside the app; a new 5-second splash screen (skippable at any point); launch-on-boot truly wired; member cards gain "delete member", and the takeover panel can re-enter an API key directly.

Fixed — a dedicated fix for visual-page stutter (a cheaper drawing method, pixel-for-pixel identical output, lower cost, and degradation no longer freezes the flowing lines); the health self-check and member cards are now in sync (edit a key on the card and the self-check tests the new key, labelled with which key and when it was saved); member replies carry an identity-colour background and answer in the user's language; names show only the current model's official name; on-duty counts follow real connection state; deleting a member doing nothing and dead buttons on the cloud-PC panel are fixed at the root; English-mode Chinese/English leftovers are cleared, and one mistranslated product promise is corrected.

Removed — the verdict-basis panel, the volume setting, the starfield switch, the motion-strength setting, and the reminder preview button; Settings is rearranged into a single column with capsule segments; the duplicate "Export config JSON" button is gone, leaving one export path.

Known issues, stated honestly —
1. The final attribution of the Qwen self-check incident awaits a real-machine verdict: the sync-structure root cause between member cards and the self-check back end is identified and fixed in this version, but whether that one incident was "the sync never arrived" or "the pasted key itself was wrong" can only be settled by walking the pinpointing steps on a real machine
2. 8 connectors (Gmail, Google Calendar, Drive, Docs, Outlook Calendar, Notion, Slack, GitLab) still need one last step — registering an app with a developer account and allowlisting the callback — before they can truly connect; until then, clicking connect honestly says "not available yet". GitHub connects today
3. Visual-page frame rate and long runs await a real-machine verdict (a headless environment cannot measure frame rates)
4. The close-prompt's native round trip on Windows (choose tray / choose quit / remember the choice) awaits real-machine verification
5. Roughly the last third of the English review was covered by mechanical scanning (the review channel ran out of quota midway); a few English strings may still be less than idiomatic and are scheduled for the next version — Chinese mode is unaffected

## What's new in 1.4 (in plain words)

New — the visual-page neural network is live (member flow visible in real time, real data); quoted replies that actually carry the quoted content; one key brings all of a provider's models, switchable anytime in the panel; the left column can be widened, narrowed, or collapsed; automations use a full-width layout, and the editor box can be dragged taller and remembers its height.

Fixed — streaming replies follow the scroll and no longer yank you back to the bottom; chat text can be selected and link addresses copied; after switching models, the ledger books the model actually used; incomplete arena results are labelled as such instead of being shown as fake-completed; editor height restore is capped; a missing error code was registered (prompts carry a plain-language explanation and a next step).

Known issues, stated honestly —
1. The Qwen member cannot connect for now: its key is rejected by the provider (not a bug in this app); a valid key restores it. Until then, two Qwen-related scenarios (model sub-items, two-member arena cross-review) are not fully verified
2. English mode still has a few Chinese/English leftovers in a handful of overlays such as the member-channel menu, and a few English strings are not fully idiomatic; scheduled for 1.5, Chinese mode unaffected
3. An interrupted arena run leaves one record marked "interrupted"; results and the ledger are unaffected
4. One subtitle on the Settings "Reminders" card is leftover old copy; scheduled for the 1.5 copy pass
5. Visual-page frame rate and long-run smoothness should be judged on a real machine (a headless environment cannot measure frame rates)

## Implemented in 1.5

- **Spaces and members**: multiple fully independent spaces; members and admins are configured per space; members carry a note, a role, and a live activity status
- **Three dispatch modes**: parallel, relay, and same-task arena; tasks show progress, failure retry, and abort; a task counts as done only when a real answer lands on screen and passes acceptance; arena voting accepts structured ballots only, and ties show their deciding basis
- **Coordination rules**: assignment + confirmation, win-rate first, discussion circuit breaker, claim lock, and the admin's call is final; rules can be toggled and new ones added
- **Automatic quota failover**: when a member hits a quota limit or rate limit mid-task, the work is automatically handed to the next member in the fallback chain, carrying the original task and the part already completed
- **Ledger and logs**: every call is priced from real usage and booked; call logs and member performance records are available for review
- **Memory and rules**: a shared memory layer synced to all members; a rules overview, plus the desk's baseline rules (report failures honestly, sensitive actions need approval first, data stays local only)
- **Tool layer**: true embedded CLI execution, browser control over CDP (dangerous clicks always need approval first), screen understanding, real skill invocation, and a fetch fallback (a public reading channel while Scrapling is not in place); web-login connections (Qwen first) and Windows desktop control are connected, pending real-machine re-verification; voice input transcribes locally, with its environment installed on this machine at first use
- **Two faces**: A "Deep Material" and B "Editorial Minimal" can be switched in Settings (B is the default); the top bar stays unchanged under every face
- **Information** (the top-bar search overlay): model leaderboards (multiple boards + trend chart), vendor news, official offers, and skill suggestions — all data carries a source and a date, nothing is fabricated; categories are subscribed by your own choice, and unselected ones are never fetched
- **Live information ticker**: a scrolling band in the subtitle bar, driven by a single "information of your choice" selection, scrolling seamlessly
- **Visual page**: the visual neural network, live in 1.4 (member flow visible in real time, real data) and the member star map, with directed, stateful flow lines
- **Supporting features**: a to-do center, a suggestion box (submissions go straight to this repository's Issues), a right-side preview pane, cloud PC recommendations
- **First-run wizard**: connect your first model → connectivity check → first-run recommendations → choose members and an admin → create your first space → done
- **Online updates**: small updates download only changed files, verify, replace, and can roll back; major versions download the full package. The update source is preset to this repository's `manifest.json` (live since v1.3, continued in 1.4)

## Technical notes

- The front end is a single HTML file (all CSS and JavaScript inline, zero dependencies, zero build); the desktop edition packages the same front end with Electron, and the back end runs only on your machine
- The interface is bilingual (Chinese / English); information sources are routed by default language (domestic sources for Chinese, GDELT and official publisher feeds for English)
- Dark interface; the design language is "Whispering Radiance": light follows the mouse, selection is shown by brightening alone, no frames and no color blocks
- Connections are "embedded": the desk acts as a host that launches each provider's official CLI or web version under your own account; the platform does not relay traffic and does not store keys in the cloud

## Logo

<p>
  <img src="logo-icon.png" alt="AI Dispatch Desk Logo" width="160">
</p>

A one-stroke logo: a single line comes in horizontally from the left, loops a full circle, and exits to the right — dispatching is letting every capability flow along one line.

---

AI Dispatch Desk is under active development, and this repository is updated as versions iterate.
