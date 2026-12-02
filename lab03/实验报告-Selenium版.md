# 实验三报告：QQ邮箱采集（Selenium版）

- 班级：数据1241
- 姓名：田昕媛
- 学号：112404260111
- 第1—2课时实验日期：2026-11-20
- 第3—4课时实验日期：2026-11-20
- 第5—6课时实验日期：2026-11-20
- 第7—8课时实验日期：2026-12-02
- 所用工具：Selenium
- 工具版本与运行环境：Selenium 4.x / Chromium 151.0.7922.34 / chromedriver 151.0.7922.138 / Docker 内 JupyterLab（课程可视化环境）
- 实验Notebook文件名：`qqmail_lab03.ipynb`
- GitHub原作业仓库链接：https://github.com/tian11543/bigdata-collection-labs-112404260111
- 数据来源：教师练习邮件（邮箱内为 GitHub、MathWorks、Steam 等服务的通知邮件，无私人敏感内容）




## 第一阶段：扫码登录（第1—2课时）

### 1. 环境和运行方式

- 使用的启动脚本：`start-course.bat` 启动原课程，增量包的 `install-visual.bat` 安装显示组件，每次上课运行 `start-course-visual.bat`。
- 运行位置：Docker内JupyterLab的Notebook代码单元
- 自己新建的Notebook文件名：`qqmail_lab03.ipynb`
- 所选工具版本：Selenium 4.x，Chromium 151.0.7922.34，chromedriver 151.0.7922.138。
- 启动或依赖问题及处理：容器曾因误双击 `stop-course-visual.bat` 被停止，导致 Jupyter 断连；用 `docker start` 重新启动工作区与显示容器后恢复。二维码显示在课程 VNC 可视化画面中，而非 JupyterLab 页面，需通过 `vnc.html` 画面查看。

**截图：** 环境成功运行和工具版本，注意遮挡可视化连接中的认证信息。

![单元1：启动浏览器与依赖](images/startliulanqi.png)

图1：单元1导入依赖、建立私有目录、调用 `course_visual.prepare()` 并用 chromedriver 启动浏览器，输出"浏览器已启动"说明会话建立成功。

### 2. 扫码与登录判断

- 人工完成的操作：在可视化浏览器画面中用手机QQ扫描登录二维码，并在手机上确认登录。
- 登录成功控件的定位方式和选择器：`By.CSS_SELECTOR`，收件箱入口为 `.sidebar-menu-text`（本人邮箱为英文界面 Inbox，无 `folder_1`，已按本人页面核对）。
- 等待条件与最长等待时间：`EC.presence_of_element_located((By.CSS_SELECTOR, ".mail-list-page-item[data-mailid]"))`，最长等待 600 秒（10 分钟）。
- 本次实际结果：扫码登录成功后，邮件列表元素出现，程序打印"登录成功，已进入收件箱"。

**截图：** 登录判断代码和真实成功输出；若失败，附实际报错。

![单元2：扫码与登录判断](images/login.png)

图2：单元2打开 mail.qq.com 后等待邮件列表出现，输出"请在浏览器画面中扫码"和"登录成功，已进入收件箱"，说明已由未登录态进入收件箱。

说明：程序如何区分"页面已打开"和"已经登录"？

答：`get()` 打开网页只代表页面加载完成，此时可能还停留在扫码页。程序用 `WebDriverWait(wd, 600).until(EC.presence_of_element_located((By.CSS_SELECTOR, ".mail-list-page-item[data-mailid]")))` 等待带 `data-mailid` 的邮件行出现——邮件列表只有登录成功后才会渲染。因此"邮件行出现"就是登录成功的信号，而不是"页面已打开"。

## 第二阶段：采集10封邮件并保存CSV（第3—4课时）

### 1. 页面分析与字段提取

| 目标 | 实际使用的定位方式 | 取值方法 |
|---|---|---|
| 一封普通邮件 | CSS 选择器 `ROW_CSS`（带 data-mailid 属性的父容器） | `find_elements` / `get_attribute("data-mailid")` |
| 发件人 | CSS `.cmp-account-nick` | `.text` |
| 发件人邮箱 | CSS `EMAIL_CSS`（悬停后整页出现的卡片字段） | `.text` |
| 主题 | CSS `SUBJECT_CSS`（行内主题） | `.text` |
| 列表时间 | CSS `TIME_CSS`（行内时间） | `.text` |

上表选择器中的候选值已按本人邮箱页面在开发者工具中核对，最终使用值：`ROW_CSS=.mail-list-page-item[data-mailid]`、`SUBJECT_CSS=.mail-subject`、`TIME_CSS=.mail-time`、`SENDER/HOVER_CSS=.cmp-account-nick`、`EMAIL_CSS=.cmp-basic-email`、`AD_CSS=.gg-unread-count`。另注意 `.user-email` 是本人账号邮箱，不能用作发件人邮箱。

- 如何识别并跳过聚合入口：邮件行内若存在 `.gg-unread-count` 广告聚合标记，则 `row.find_elements(By.CSS_SELECTOR, AD_CSS)` 返回非空，`read_list_mail` 直接 `return None` 跳过，不计入采集结果。
- 如何确保邮箱属于当前邮件，而不是上一封的卡片：读取前先把鼠标移到本行的时间节点，等待旧邮箱卡片 `invisibility_of_element_located` 消失；再悬停当前发件人，等新卡片 `visibility_of_element_located` 出现后才读取，避免读到上一封残留的卡片。

**截图：** 一封邮件的父容器、关键字段定位代码，以及正确解析的一条样本。

![单元5：采集10封的解析代码与样本](images/sample.png)

图3：单元5遍历邮件ID并调用 `read_list_mail` 逐封解析，成功采集10封；下方为前两条样本的输出，可见邮件ID、发件人、主题、时间均正确对应。

说明：选择一个字段，解释从页面节点到自己代码中选择器的过程。

答（以主题为例）：在开发者工具中选中一封邮件的主题文字，查看其 DOM 节点及 class/tag，向上确认它位于带 `data-mailid` 的邮件行容器内；再用该行内唯一能定位主题的 CSS `.mail-subject` 作为 `SUBJECT_CSS`，并在控制台用 `document.querySelectorAll(SUBJECT_CSS)` 验证只匹配到本行主题。最终把验证过的值填入单元3。

### 2. CSV保存与回读

- 原始CSV本地路径：`private_data/mail_basic.csv`
- 公开CSV路径：`data/mail_basic_public.csv`
- 实际表头：发件人,邮箱,主题,时间
- 成功采集的普通邮件数：10
- CSV回读数据行数（不含表头）：10
- 是否为10条、每条4字段：是，10条记录、4字段，符合要求。

**截图：** 框出 `pd.DataFrame()`、`to_csv()`、`read_csv()`，以及 `index=False`、编码和条数统计。

![单元6：CSV保存与回读](images/csv10.png)

图4：`save_records` 用 `pd.DataFrame` 建表、`to_csv(..., index=False, encoding="utf-8-sig")` 保存，`read_records` 用 `pd.read_csv(dtype=str, keep_default_na=False)` 回读；输出"CSV记录数：10"。

### 3. 样本核对

选第一封、中间一封和最后一封，逐字段对照页面与CSV。

| 样本 | 邮件位置或代号 | 发件人、邮箱、主题、时间是否一致 | 差异与处理 |
|---|---|---|---|
| 1 | 第1封（MathWorks Trial Team / 您的试用即将结束 / Nov 10） | 一致 | 无 |
| 2 | 第5封（GitHub / personal access token / Oct 10） | 一致 | 无 |
| 3 | 第10封（service / 验证电子邮件地址 / Sep 23） | 一致 | 无 |

**截图：** 3条核对证据。

图4的 `basic_df.head(10)` 展示全部10条，可逐字段核对第1、5、10封与页面一致；三条样本的具体内容见 `data/mail_basic_public.csv`。

### 第二阶段检查记录

- [x] 扫码登录和登录状态判断完成。
- [x] 10封普通邮件采集、CSV保存和核对完成。
- [x] 源码、原始数据、截图和本报告已在本地保存。

未完成项与下一次需要继续的工作：无。

## 第三阶段：滚动采集与邮件ID去重（第5—6课时）

### 1. 滚动与等待

- 滚动容器选择器：`SCROLL_CSS`，候选值 `.mail-list-scroll`，按本人页面核对后为 `.ui-float-scroll-body`。
- 每批开始位置如何记录：`top = wd.execute_script("return arguments[0].scrollTop", get_box())`，在解析本批之前读取当前滚动位置。
- 下一屏位置如何计算：`next_top = min(top + height, full_height - height)`，其中 height 为 `clientHeight`、full_height 为 `scrollHeight`，取"下移一屏"与"到达末尾"的较小值。
- 怎样判断新一批已更新：先记下 `old_ids = get_ids()`，滚动后等待整批ID发生变化（整批重取，避免失效元素）。**实测调整**：本人邮箱会把本页邮件一次性渲染进 DOM，滚动只移动视口、ID 集合不变，原"等ID变化"死等会超时；改为短等2秒、无新邮件即跳过，去重仍由 `seen_ids` 保证。
- 实际停止原因（完成3批 / 末尾 / 异常，说明）：第2批后到达列表末尾停止。第1批解析17封，滚动后第2批又新增5封，累计22封；再次滚动已到末尾，提前停止。

**截图：** 滚动、等待列表ID变化、停止条件的代码与真实日志。

![单元8：滚动采集三批日志](images/pages22.png)

图5：单元8运行 `collect_batches()` 的批次日志显示"第1批，新增17，累计17""第2批，新增5，累计22""已到列表末尾"，随后回读输出"CSV记录数：22、唯一ID数：22、重复ID数：0"，体现滚动加载、停止条件与去重结果。

### 2. 邮件ID与去重

- 邮件ID来自哪个属性：邮件行父容器的 `data-mailid` 属性，由 `get_attribute("data-mailid")` 取得。
- `seen_ids` 在哪里创建，怎样跨批次共用：在 `collect_batches` 内 `seen_ids = set()` 创建一次，作为同一轮3批共用的去重集合，逐批传给 `parse_batch`。
- ID何时加入集合：一条邮件成功解析（`record` 非 None）后，执行 `seen_ids.add(mail_id)`；重复ID在 `if mail_id in seen_ids: continue` 处被跳过。

**截图：** ID读取、重复跳过和集合更新代码。

去重代码位于 `collect_batches` 内的 `parse_batch`：`ids = [row.get_attribute("data-mailid") for row in rows]`（读ID）、`if mail_id in seen_ids: continue`（跳过重复）、`seen_ids.add(mail_id)`（更新集合）。该段代码见单元7；因单元7为纯函数定义、无运行输出，此处以 `mail_pages.csv` 的去重结果（图6）作为证据。

| 批次 | 本批新增唯一邮件数 | 累计唯一邮件数 |
|---|---|---|
| 1 | 17 | 17 |
| 2 | 5 | 22 |
| 3 | 0（已到列表末尾） | 22 |

- 原始CSV：`private_data/mail_pages.csv`
- 公开CSV：`data/mail_pages_public.csv`
- CSV列数及表头（应为5列：邮件ID、发件人、邮箱、主题、时间）：5列，表头为 邮件ID,发件人,邮箱,主题,时间。
- CSV数据行数：22
- 唯一ID数量：22
- 重复ID数量：0
- 在同一运行中重复采集已有批次，新增条数：0。
- 重复采集后，CSV是否增加记录：未增加（`CSV内容未变：True`）。

**截图：** 回读数量、ID唯一性核对，以及同一次运行中重复采集新增0条的证据。

![单元8：CSV回读与ID唯一性核对](images/pages22.png)

图6：单元8回读 `mail_pages.csv` 输出"CSV记录数：22、唯一ID数：22、重复ID数：0"，并通过 `page_df.head()` 展示邮件ID与各字段的对应。

![单元9：重复采集去重验证](images/replay.png)

图6-1：单元9把本次真实采集的前5封ID重放给同一个 `seen_ids`，输出"重复采集新增：0""CSV内容未变：True"，在同一次运行中直接证明邮件ID去重生效。

说明：为什么这项验证能证明去重，而仅仅关闭程序后重新覆盖CSV不能证明？

答：单元9把本次真实采集过的 `replay_ids`（前5封）交给**同一个** `seen_ids` 集合再次处理。因为这些ID已在集合中，`parse_batch` 会在 `if mail_id in seen_ids` 处全部跳过，`replayed` 为空，重新保存后CSV字节内容完全不变（`before == page_path.read_bytes()`）。这直接在内存中验证了去重逻辑生效。而关闭程序会丢失 `seen_ids`，重新启动再采集会把同一批邮件当作新邮件写回，覆盖CSV只是重写文件，并不能说明去重机制起作用——两种情况的"CSV没变"成因完全不同，前者才是去重的证据。本次单元9已实测通过，输出"重复采集新增：0""CSV内容未变：True"（见图6）。

## 第四阶段：邮件详情与正文采集（第7—8课时）

本阶段已实测完成：先试采3封验证，再接入批次循环正式采集23封正文，均无重复。

### 1. 进入详情并返回

- 试采CSV本地路径：`private_data/mail_details_trial.csv`
- 先行测试的3封邮件代号：ZC0025_6HbNJL…（Steam Support，正文长度165）、ZC0010_e~XNhRq…（MathWorks Trial Team，258）、ZC0002_J7nNiRa…（GitHub，225）。
- 点击详情的定位方式：在邮件行内点击主题控件 `row.find_element(By.CSS_SELECTOR, SUBJECT_CSS).click()`。
- 正文容器选择器：`BODY_CSS`，候选值 `.qmbox` 经本人详情页探测后改为实测值 `.mail-list-page-reader-body`（详情页正文区域容器）。
- 返回列表和恢复位置的方法：`finally` 中点击 `BACK`（候选 `.mail-back-btn` 经探测改为实测 `.left-wrap .xmail-ui-btn`，英文界面 Back 按钮），等待滚动容器出现，再把 `scrollTop` 恢复为进入详情前记录的 `top`，最后等待该 `data-mailid` 的行重新出现。
- 怎样重新定位滚动后的元素：不复用进入详情前保存的元素对象，而是每次用 `get_row(mail_id)` 按 `ROW_CSS[data-mailid="..."]` 重新查询，并用 `WebDriverWait` 等待其出现，从而规避 `StaleElementReferenceException`。

**截图：** 进入详情、读取正文、返回和恢复列表位置的关键代码。

![单元11：先试3封正文](images/trial3.png)

图7：单元11先试采3封，输出"第1批，新增3，累计3"，并列出3封邮件的邮件ID与正文长度（165、258、225），说明进入详情、读取正文、返回列表并继续的流程成功。

### 2. 接入批次循环并核对

- 计划采集批次（通常3批；提前到末尾时说明）：第1批新增17、第2批新增6、累计23，第2批后到列表末尾提前停止。
- 正文CSV列数及表头（7列：邮件ID、发件人、邮箱、主题、时间、正文、附件文件）：7列，表头为 邮件ID,发件人,邮箱,主题,时间,正文,附件文件。
- 实际保存正文记录数：23
- 有可见文字的正文数：23（全部非空）
- 空正文或失败数及原因：0；首轮试采曾因选做附件下载开关未关闭而报 `NoSuchElementException`，关闭 `DOWNLOAD_ATTACHMENTS` 后正文采集正常。
- 与阶段3邮件ID范围不同的原因（相同时写"一致"）：基本一致，正文采集在第2批又加载出1封，故为23封（阶段3为22封）。
- 原始CSV：`private_data/mail_details.csv`
- 公开CSV：`data/mail_details_public.csv`

**截图：** CSV回读数量、正文长度的核对样本。

![单元12：正式采集正文CSV](images/detail23.png)

图8：单元12以 `include_details=True` 接入批次循环，输出"第1批，新增17，累计17""第2批，新增6，累计23""已到列表末尾""正文CSV记录数：23""重复ID数：0"，证明正文已随批次循环完整采集并去重。

说明：怎样确认保存的是正文，而不是主题、摘要或整个页面？正文含换行时怎样统计邮件记录数？

答：正文取自详情页专门的正文容器 `BODY_CSS`（实测 `.mail-list-page-reader-body`），用 `get_attribute("innerText").strip()` 读取其可见文字，而不是列表行的主题/摘要，也不是整页文本；核对时把该值与详情页肉眼可见的正文逐封比对。本次试采3封的正文长度分别为165、258、225，均明显长于列表摘要，可确认取到的是详情正文。正文含换行时，CSV 中一条记录会跨多个文本行，因此**不能**按文本行数统计邮件数，而应用 pandas 回读后用 `len(detail_df)`（DataFrame 的记录数）统计；`utf-8-sig` 编码和 pandas 的 CSV 解析会正确处理字段内的换行与引号。本次回读记录数23、重复ID数0，与批次日志一致。

### 3. 选做：附件下载

- 是否选做：未选做
- 选做试采CSV：`private_data/mail_attachments_trial.csv`（未生成）
- 使用的无敏感练习附件类型：无
- 成功下载文件数：0
- 文件大小及完成状态：无
- 没有附件的邮件如何处理：`cards` 为空时 `return ""`，正文列照常保存，附件文件列留空。

未选做，无截图。

## 问题与解决

- 遇到的问题、定位过程、修改及实测结果（没有可写"无"）：
  1. **首版 Notebook 代码挤成一行**：生成 ipynb 时每行漏了行尾换行符，Jupyter 拼接成一行报 SyntaxError。修复为每行补 `\n` 后重新生成，14/14 代码单元编译通过。
  2. **二维码看不到**：二维码在课程 VNC 可视化画面而非 JupyterLab，通过 `vnc.html` 画面找到并扫码。
  3. **误停容器**：误双击 `stop-course-visual.bat` 导致 Jupyter 断连、会话失效，用 `docker start` 恢复两个容器。
  4. **VNC 地址误入代码**：曾把带密码的 VNC 地址粘进 `wd.get()`，触发页面 alert 报错且泄露凭据；已改回 `https://mail.qq.com/`，并确认两处 Notebook 无凭据残留。
  5. **收件箱控件定位失败**：本人邮箱为英文界面，无 `folder_1`，单元2死等；实测探测后改为 `.sidebar-menu-text` 与"等邮件行出现"。
  6. **浏览器窗口失效**：重跑单元1会新建 chromedriver 空壳会话，`wd` 连到它后报 `NoSuchWindowException`/`ConnectionRefused`；增加"急救单元"自动扫描端口、只连能读到邮件的收件箱会话，无需重新扫码。
  7. **滚动等待超时**：邮箱一次性渲染本页邮件，滚动不改变ID集合，等"ID变化"死等超时；改为短等2秒、无新邮件即跳过。
  8. **详情页选择器不符**：候选 `BODY_CSS=.qmbox`、`BACK=.mail-back-btn` 与本人英文界面不符；探测详情页后改为 `.mail-list-page-reader-body` 与 `.left-wrap .xmail-ui-btn`，试采3封成功。
  9. **试采正文报 `NoSuchElementException`**：选做附件下载开关 `DOWNLOAD_ATTACHMENTS` 在单元13被置 True 后因报错未复位，导致必做正文阶段误触发附件下载；强制关闭该开关后正文采集正常。附件下载为选做，本次未做。
- 尚未解决的问题或未完成步骤（没有可写"无"）：无（选做附件下载未做，已在第四阶段第3节如实说明）。

## 思考题

1. 人工扫码完成了什么？程序如何判断已经登录？为什么不能只用固定等待？

   答：人工扫码在手机上完成了账号身份认证，使浏览器从"未登录的扫码页"变为"已登录的邮箱主页"，并获得登录态。程序用等待"带 `data-mailid` 的邮件列表出现"判断已登录，因为邮件列表只在登录成功后渲染。不能用固定 `sleep`：扫码耗时因人而异（快则几秒、慢则几分钟甚至不扫），固定时间太短会在尚未登录时误判失败，太长则浪费时间且仍无法保证页面已就绪；基于控件的条件等待能自适应真实进度，登录一完成就立即继续。

2. 为什么按邮件ID去重，而不按发件人或主题？结合自己的实测说明。

   答：邮件ID（`data-mailid`）是每封邮件在系统中唯一且稳定的标识，同一封邮件跨批次、跨滚动位置始终是同一个ID，用它去重能精确判断"是否已采过"。发件人和主题都不唯一：同一发件人会发多封不同邮件，不同邮件也可能主题相同（如"回复："或通知类），按它们去重会把本应保留的邮件误判为重复而漏采。结合本人实测：`mail_basic.csv` 中有两封主题同为"重置 MathWorks 帐户密码"的邮件，但邮件ID不同，均被正确保留；`mail_pages.csv` 22封邮件的ID各不相同，去重后仍为22封、重复0。

3. 列表摘要和详情正文有什么区别？返回列表后如何避免失效元素和漏采？

   答：列表摘要是收件箱列表行里显示的开头片段，用于预览，通常被截断且不含完整内容与格式；详情正文是点开邮件后在详情页正文容器里的完整文字，可能很长、含换行。本实验要保存的是后者。返回列表后，页面重新渲染，进入详情前保存的元素对象会失效（Selenium 抛 `StaleElementReferenceException`）。规避方法：返回后等待滚动容器和目标行重新出现、恢复原 `scrollTop`，并且不复用旧元素，而是每次用 `get_row(mail_id)` 按 `data-mailid` 重新定位，配合 `WebDriverWait` 等待，从而既不因失效元素报错，也不因定位不到而漏采。本次实测按该方法连续采集23封正文、重复ID数0，未出现失效元素报错或漏采。

4. 结合所选工具，说明一次真实问题的定位与修改。若使用AI，写明哪些建议经过自己的运行核对。

   答：真实问题之一：单元2一直卡在等待收件箱控件。定位过程：连到课程容器的浏览器会话，用 JS 探测页面元素，发现本人邮箱是英文界面、不存在候选的 `folder_1`，邮件列表实际是 `.mail-list-page-item`，左侧菜单是 `.sidebar-menu-text`。修改：把收件箱等待条件改为"等带 `data-mailid` 的邮件行出现"，实测扫码后瞬间打印"登录成功，已进入收件箱"，问题解决了。另一个问题是滚动等待超时：探测发现邮箱一次性渲染本页邮件，滚动不改变ID集合，于是把"等ID变化"改为短等2秒容错，实测采到22封、重复0。AI 帮助补全了 Notebook 的填空结构与原理讲解；上述选择器是由本人在页面实测核对后填入的，扫码、采集条数（10/22/23）、CSV 结果均为本人真实运行所得。第四阶段首次试采时报错 `NoSuchElementException`，定位到是选做附件下载开关未关闭，关闭后正文采集成功；正文容器与返回按钮的选择器也由本人探测详情页后改为实测值。

## 最终统一提交检查

- [x] 四阶段在同一份报告中，已区分必做和选做；选做附件下载未做，已如实说明。
- [x] 原仓库 `lab03/` 中包含自己补全的 `qqmail_lab03.ipynb`、三份公开CSV（阶段4已生成）、报告和截图。
- [x] 原始邮件和私人附件保留在本地，未上传Cookie、登录态文件、账号密码、`.env`或认证连接地址。
- [x] Notebook输出已检查；CSV与截图均已核对。
- [ ] 四阶段结束后统一上传实验三，学习通提交原作业仓库链接。

各CSV之间怎样保持ID及字段对应关系：三份CSV都以 `邮件ID`（data-mailid）为关联键：`mail_basic_public.csv` 为10封基础字段，`mail_pages_public.csv` 为22封去重后的分页字段，`mail_details_public.csv` 为23封正文字段，三者通过 `邮件ID` 对应，便于逐封核对。

如使用AI，简述它帮助了什么，以及自己编写、修改、运行和核对了什么：AI 帮助补全了代码结构与填空、解释了等待与去重原理、协助排查容器/会话/选择器问题；选择器（由本人页面实测确认）、扫码、采集条数（10/22/23）、CSV 回读结果等均为本人真实运行所得；各阶段结果均以本人运行截图为证。
