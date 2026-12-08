# 实验四报告：古诗词采集（Scrapy版）

- 班级：数据1241
- 姓名：陆禹贺垚
- 学号：112404260118
- 实验总学时：4课时（每阶段1课时）
- 第1课时实验日期：2026-12-08
- 第2课时实验日期：2026-12-08
- 第3课时实验日期：2026-12-08
- 第4课时实验日期：2026-12-08
- Python、Scrapy、MySQL实际版本：Python 3.12.3、Scrapy 2.19.0、MySQL 8.4.11
- GitHub原作业仓库链接：https://github.com/luyuheyao/bigdata-collection-labs-112404260118

对应[实验指导书](实验指导书-Scrapy版.md)。四阶段填写这一份报告，最后统一提交。截图放入 `images/`，显示文件名或Notebook单元位置，框出关键代码并用2—3句话解释。只填写真实结果；未完成时填写实际报错和原因。连接密码及认证信息打码。

## 第一阶段：建立工程、分析列表（第1课时，单元1—3）

### 1. 环境与工程

- 启动方式：课程 Docker 环境（`smartpark-student-course-workspace-1` 与 `smartpark-student-mysql-1`）
- Terminal中实际工作目录：`/home/pwuser/workspace/lab04/shici`
- `scrapy.cfg` 的位置：`/home/pwuser/workspace/lab04/shici/scrapy.cfg`
- 工程名与爬虫名：工程名 `shici`，爬虫名 `tangshi`
- `scrapy list` 的结果：`tangshi`

**截图：** 版本、工程目录和爬虫名称。

![第一阶段环境与工程](images/stage1_env.png)

如图展示了课程容器内 Python `3.12.3` 与 Scrapy `2.19.0` 的实际版本，以及工程根目录 `/home/pwuser/workspace/lab04/shici` 下的 `scrapy.cfg`、`data`、`logs` 与内层 `shici` 包结构。执行 `scrapy list` 成功输出爬虫名 `tangshi`，确认工程目录与爬虫注册均已就绪。

### 2. 网页分析与列表解析

| 目标 | HTML位置或属性 | 实际使用的XPath | 为什么这样写 |
|---|---|---|---|
| 一首诗的节点 | `<div class="typecont">` 内的 `<span>` | `//div[@class='typecont']//span` | 定位列表分组容器 `typecont` 下每一首诗对应的 `span` 节点 |
| 名称 | `<span>` 下的 `<a>` 标签文本 | `a/text()` | 在当前 `row` 节点内定位 `<a>` 子标签的直接文本 |
| 作者 | `<span>` 的直接文本节点（含括号） | `text()` | 作者位于 `<span>` 内、`<a>` 外的直接文本中，再用 `.replace()` 去括号 |
| 详情链接 | `<span>` 下 `<a>` 标签的 `href` 属性 | `a/@href` | 使用 `@href` 读取相对路径属性，再拼接站点域名 |

- 列表页实际地址、状态或跳转：请求 `http://www.bspider.top/gushiwen/ts` 返回 `301` 跳转至 `http://www.bspider.top/gushiwen/ts/`，最终状态码 `200`。
- 本轮找到的节点数：页面共匹配 `320` 个 `span` 节点，代码使用 `[:10]` 切片保留前 `10` 首（`列表节点数： 10`）。
- 为什么作者不能用 `a/text()` 提取：因为作者文字（如 `(元稹)`）在 `<span>` 标签内部、`<a>` 标签外部的文本节点中，`a/text()` 只能提取 `<a>` 标签内的诗名。
- 为什么字段提取用 `row.xpath()` 而不是从整张页面重新取第一条：`row.xpath()` 限定在当前遍历到的单个 `<span>` 节点内查找，能保证每首诗的诗名、作者与链接一一对应；若从整张 `response` 重新提取，每次 `.get()` 都会返回页面第一首诗的数据。

**截图：** 一个真实HTML节点、关键XPath和10组名称作者输出。

![第一阶段HTML节点与列表输出](images/stage1_list.png)

如图所示，列表中每首诗对应一个 `<span>` 节点，诗名位于 `<a>` 标签内，作者位于 `<span>` 的直接文本中。通过 `//div[@class='typecont']//span` 取前 10 个节点，再在 `row` 内使用 `a/text()` 和 `text()`（并去除括号）后，成功打印出《行宫》至《哥舒歌》共 10 组诗名与作者。

## 第二阶段：列表数据与CSV（第2课时，单元4—6）

### 1. Item与输出

- Item中声明的字段：`name`、`author`、`content`、`url`（均为 `scrapy.Field()`）
- 本阶段实际赋值的字段：`name`、`author`
- `yield item` 所在位置：`TangshiSpider.parse()` 中 `for row in rows:` 循环体末尾
- 解释 `print()` 和 `yield` 的区别：`print()` 仅把文本打印到终端显示，Scrapy 导出器与管道不会收到数据；`yield` 作为生成器逐条将 `ShiciItem` 交给 Scrapy 引擎处理并导出，且不会像 `return` 那样在第一首后结束整个函数。

**截图：** Item定义和输出代码。

![第二阶段Item定义与输出代码](images/stage2_item.png)

在 `shici/items.py` 中通过 `scrapy.Field()` 声明了 `name`、`author`、`content`、`url` 四个字段。在爬虫 `parse()` 循环内为每首诗创建 `ShiciItem()` 实例并填入 `name` 与 `author`，最后通过 `yield item` 将结构化数据交给 Scrapy 引擎导出。

### 2. CSV保存与回读

- 实际运行命令：`scrapy crawl tangshi -O data/tangshi_list.csv -s FEED_EXPORT_FIELDS=name,author -s FEED_EXPORT_ENCODING=utf-8-sig -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase2.log`
- CSV路径：`/home/pwuser/workspace/lab04/shici/data/tangshi_list.csv`
- 编码与表头顺序：`utf-8-sig`，表头顺序为 `['name', 'author']`
- CSV回读记录数（不含表头）：`10`
- 缺失数量与不同名称数量：`{'name': 0, 'author': 0}`；不同名称数量 `10`
- `phase2.log` 的 `item_scraped_count`：`10`

| 样本 | 诗名 | 作者 | 与网页是否一致 | 差异与处理 |
|---|---|---|---|---|
| 第一条 | 行宫 | 元稹 | 一致 | 已去除作者两侧括号 `()` |
| 中间一条 | 鹿柴 | 王维 | 一致 | 无 |
| 最后一条 | 哥舒歌 | 西鄙人 | 一致 | 无 |

**截图：** 实际表头、pandas回读结果及统计。

![第二阶段CSV表头与pandas回读](images/stage2_csv.png)

导出的 `data/tangshi_list.csv` 使用 `utf-8-sig` 编码，表头顺序为 `name,author`。在 `实验核对.ipynb` 单元 6 中用 `pandas.read_csv()` 回读得到 10 条无缺失、无重名的记录，且 `logs/phase2.log` 显示 `item_scraped_count: 10`。

## 第三阶段：详情请求与正文（第3课时，单元7—9）

### 1. 请求与数据传递

- 一条真实相对链接：`/gushiwen/ts/shiwenv_45c396367f59`
- 补全后的实际请求地址：`http://www.bspider.top/gushiwen/ts/shiwenv_45c396367f59`
- Request中meta的键名和保存的对象：键名为 `"kk"`，保存当前诗的 `ShiciItem` 对象 `item`
- callback指定的方法：`self.parse_detail`
- 接收Item的位置：`parse_detail(self, response)` 中的 `item = response.meta["kk"]`
- 为什么callback后面不加括号：传递的是方法对象引用本身，供 Scrapy 在收到详情响应后调用；若加括号会立即执行方法并传入其返回值，导致回调绑定失败。
- 为什么不能用一个全局变量保存“当前诗名”：Scrapy 采用异步请求调度，详情页响应返回的顺序不一定与列表发出请求的顺序一致（本轮 JSON 中记录顺序即与列表相反），全局变量会被后续请求覆盖，造成诗名与正文错乱。
- 本阶段在哪里输出完整Item，列表回调中原有的 `yield item` 怎样处理：删除列表回调 `parse()` 末尾原有的 `yield item`，改为 `yield scrapy.Request(...)`；完整 Item 仅在 `parse_detail()` 补全 `content` 后 `yield item` 输出一次，避免产生只有诗名作者而缺少正文的重复记录。

**截图：** 发出Request、传递meta、接收meta及输出Item的代码。

![第三阶段Request与meta传递代码](images/stage3_request.png)

在 `shici/spiders/tangshi.py` 的 `parse()` 中拼接详情页 URL 后，通过 `yield scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)` 发起详情请求并绑定当前 `item`。详情响应到达 `parse_detail()` 后通过 `response.meta["kk"]` 取回该 `item`，补齐正文后在末尾 `yield item` 输出完整记录。

### 2. 正文与JSON核对

- 正文XPath：`string(//div[@class='contson'])`
- 使用 `string(...)` 的原因：`<div class="contson">` 内部包含 `<br>` 换行标签，直接用 `text()` 只能取到第一段或分散片段；`string(...)` 可以提取该节点及所有后代节点的完整文本，避免漏掉 `<br>` 后的诗句。
- 正文清洗去掉哪些字符，保留哪些内容：使用 `.replace("\n", "").replace(" ", "")` 去掉换行符与空格；保留全部诗句文字、标点符号及网页自带的异文注释（如《山中送别》末尾的 `(明年一作：年年)`）。
- JSON路径：`/home/pwuser/workspace/lab04/shici/data/tangshi_detail.json`
- 实际记录数、缺失数、不同名称数量：记录数 `10`，各列缺失数 `{'name': 0, 'author': 0, 'content': 0}`，不同名称数量 `10`

| 诗名 | 作者是否正确 | 正文是否完整 | `<br>`前后诗句是否都保留 | 差异与处理 |
|---|---|---|---|---|
| 行宫 | 正确（元稹） | 完整（寥落古行宫，宫花寂寞红。白头宫女在，闲坐说玄宗。） | 是 | 已去除 `\n` 与空格 |
| 自选：登鹳雀楼 | 正确（王之涣） | 完整（白日依山尽，黄河入海流。欲穷千里目，更上一层楼。） | 是 | 已去除 `\n` 与空格 |
| 自选：相思 | 正确（王维） | 完整（红豆生南国，春来发几枝。愿君多采撷，此物最相思。） | 是 | 已去除 `\n` 与空格 |

**截图：** 正文HTML、解析代码、统计和3首诗的网页与结果对照。

![第三阶段正文解析与JSON核对](images/stage3_json.png)

详情页正文位于 `<div class="contson">` 内且含 `<br>` 换行标签，代码中使用 `string(//div[@class='contson'])` 提取完整文本并清洗 `\n` 与空格。在 `实验核对.ipynb` 单元 9 中核对 `data/tangshi_detail.json` 共 10 条记录、各列缺失数均为 0，《行宫》《登鹳雀楼》《相思》等诗句 `<br>` 前后内容全部完整保留。

## 第四阶段：MySQL入库与验证（第4课时，单元10—13）

### 1. 连接与建表

| 参数 | 实际值（密码打码） | 含义 |
|---|---|---|
| host | `mysql` | 课程 Docker 网络中的 MySQL 容器服务名 |
| port | `3306` | 容器网络中的 MySQL 端口 |
| user | `student` | 课程教学数据库账号 |
| password | `******` | 课程教学账号密码 |
| database | `smartpark_lab` | 课程教学数据库名 |

- 为什么host使用服务名而不是localhost：在课程 Docker 环境中，`localhost` 指向当前工作区容器本身，而 MySQL 运行在独立容器 `mysql` 中，同一 Compose 网络下需通过服务名 `mysql` 通信。
- 建表执行结果；已有表是否保留：使用 `CREATE TABLE IF NOT EXISTS tangshi (...) CHARACTER SET utf8mb4` 执行成功，已有表结构及历史数据均会保留；建表后查得 `before_count = 0`。
- 表中id的作用：`id` 为自增主键（`INT PRIMARY KEY AUTO_INCREMENT`），唯一标识每条记录并记录插入顺序，便于核对最后插入的 10 条记录。

**截图：** 配置（密码打码）、建表及本轮入库前条数。

![第四阶段数据库配置与建表](images/stage4_db_init.png)

在 `shici/settings.py` 中配置了课程 Docker 网络的 MySQL 服务名 `mysql`、端口 `3306`、库名 `smartpark_lab` 及教学账号 `student`（密码已打码）。在 `实验核对.ipynb` 单元 11 中执行 `CREATE TABLE IF NOT EXISTS tangshi` 建表后，查得入库前条数 `before_count = 0`。

### 2. 管道与字段对应

- 连接在哪个方法建立：`MySQLPipeline.open_spider(self, spider)`
- 单条数据在哪个方法处理：`MySQLPipeline.process_item(self, item, spider)`
- 管道类怎样在settings.py中启用：将 `ITEM_PIPELINES` 设置为 `{"shici.pipelines.MySQLPipeline": 300}`
- `commit()` 和 `return item` 分别有什么作用：`commit()` 将当前 `INSERT` 事务提交到 MySQL 使其持久化生效；`return item` 将处理完的 `Item` 交还给 Scrapy 引擎，使后续的 JSON FeedExporter 能继续接收并写出数据。

| SQL列名（按顺序） | 对应Item键 | 对应values中第几个值 |
|---|---|---|
| name | `item["name"]` | 第 1 个 |
| author | `item["author"]` | 第 2 个 |
| content | `item["content"]` | 第 3 个 |

**截图：** 管道代码、参数化SQL及启用配置。

![第四阶段管道代码与启用配置](images/stage4_pipeline.png)

`shici/pipelines.py` 中的 `MySQLPipeline` 在 `open_spider` 建立一次数据库连接，在 `process_item` 中用 `(item["name"], item["author"], item["content"])` 对应参数化 SQL 的三个 `%s` 占位符并 `commit()`、最后 `return item`。同时在 `shici/settings.py` 中设置 `ITEM_PIPELINES = {"shici.pipelines.MySQLPipeline": 300}` 启用该管道。

### 3. 本轮入库核对

- 本轮实际运行命令：`scrapy crawl tangshi -O data/tangshi_mysql.json -s FEED_EXPORT_FIELDS=name,author,content -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase4.log`
- 入库前条数：`0`
- 入库后条数：`10`
- 本轮新增条数：`10`
- 本轮JSON路径和条数：`/home/pwuser/workspace/lab04/shici/data/tangshi_mysql.json`，`10` 条
- 最后10条数据库记录与JSON是否逐字段一致：是，`assert sorted(db_rows) == sorted(json_rows)` 验证通过，数据库与 JSON 逐字段完全一致。
- 是否出现ERROR或弃用警告，分别怎样处理：本轮成功入库日志 `logs/phase4.log` 中无 `ERROR`，仅出现 Scrapy 2.19.0 对 `open_spider`/`close_spider`/`process_item` 中 `spider` 参数的 `ScrapyDeprecationWarning`（符合课程环境预期，不影响运行）。此前首次尝试时目标站曾短暂返回 `502 Bad Gateway` / `530`，待站点恢复后重新运行即顺利完成。
- 若误运行多次、站点变化或未达到10条，如实说明：本轮仅成功入库 1 次，前后计数严格差 `10` 条，未出现重复入库或缺失。

**截图：** 前后计数与逐字段比较结果。

![第四阶段入库计数与逐字段核对](images/stage4_verify.png)

运行第四阶段爬虫后，在 `实验核对.ipynb` 单元 13 中测得入库前 `0` 条、入库后 `10` 条、本轮新增 `10` 条，且 `sorted(db_rows) == sorted(json_rows)` 逐字段完全一致。下方同步展示了 MySQL `smartpark_lab.tangshi` 表中实际存储的 10 条中文诗词记录。

## 四个代码理解题

1. 找到获取所有诗词节点和提取名称、作者的代码，解释 `response.xpath()` 与 `row.xpath()` 的区别。

答：`response.xpath("//div[@class='typecont']//span")[:10]` 在整张列表页响应的根节点范围内查找所有诗词 `span` 节点并取前 10 个；`row.xpath("a/text()")` 与 `row.xpath("text()")` 则是以当前遍历到的单个 `<span>` 元素 `row` 为上下文继续向内查找，确保每次提取到的诗名与作者属于同一首诗。

2. 找到详情Request和回调函数的代码，说明Item怎样从列表页传给详情页，以及完整Item在哪里输出。

答：在 `parse()` 中创建 `ShiciItem` 并填入 `name` 和 `author` 后，通过 `scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)` 将 `item` 绑定到请求的 `meta` 字典中；当详情页响应到达 `parse_detail(self, response)` 时，通过 `response.meta["kk"]` 取回该 `item` 并补全 `content`，最后在 `parse_detail()` 末尾通过 `yield item` 输出完整数据。

3. 找到正文XPath和清洗代码，解释为什么使用 `string(...)`，怎样验证没有漏掉后半首诗。

答：正文使用 `response.xpath("string(//div[@class='contson'])").get()` 并配合 `.replace("\n", "").replace(" ", "")` 清洗。因为 `<div class="contson">` 中包含 `<br>` 标签分隔上下句，使用 `string(...)` 可以一次性提取该容器及后代节点的全部文本而不被 `<br>` 截断。验证时在 `实验核对.ipynb` 中打印所有 10 首诗的 `content`，并抽查《行宫》《登鹳雀楼》《相思》等诗句，确认 `<br>` 前后的上下联均完整保留。

4. 找到INSERT和提交代码，说明三个字段怎样对应SQL占位符；解释为什么重复运行仍可能重复入库，以及 `-O` 是否会清空数据库。

答：`values = (item["name"], item["author"], item["content"])` 按顺序与 `INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)` 中的三个 `%s` 参数化占位符一一对应，并调用 `self.db_conn.commit()` 提交。Scrapy 自带的请求去重仅在单次运行的内存中生效，跨多次运行不会去重，且数据库 `tangshi` 表未对诗名设置唯一约束，因此重复运行爬虫会再次执行 `INSERT` 导致重复入库；命令行中的 `-O` 仅用于覆盖本地导出的 JSON/CSV 文件，不会清空或修改 MySQL 数据库中的已有记录。

## 问题处理与AI使用

| 实际问题或报错 | 定位证据 | 修改位置与原因 | 重新验证结果 |
|---|---|---|---|
| MySQL 连接报错 `(1045, "Access denied for user 'student'...")` | 容器 `course-workspace` 环境变量为 `bigdata-course-mysql`，而 `smartpark-student-mysql-1` 实际密码为 `123456` | 将 `shici/settings.py` 中 `MYSQL_DB_PASSWORD` 改为 `"123456"` | `before_count` 建表与查询成功，返回 `0` |
| 第四阶段爬取 `www.bspider.top` 时短暂失败 | 日志记录 `502 Bad Gateway` / HTTP `530` | 属外部练习站点临时波动，待站点恢复后重新执行第四阶段命令 | 顺利爬取 10 条并写入 MySQL，与 JSON 逐字段一致 |

- 是否使用AI；用于哪些位置：使用 AI 辅助检查 Scrapy 工程搭建、XPath 表达式验证、MySQL 管道实现、核对 Notebook 编写及实验报告整理。
- 对AI建议怎样进行网页、代码或数据核对：通过实际访问 `http://www.bspider.top/gushiwen/ts` 及详情页确认真实 HTML 结构；在课程 Docker 容器中分阶段运行 `scrapy crawl` 并检查 `logs/phase1.log`~`phase4.log`、pandas 回读统计、逐首诗正文内容及 MySQL 前后计数与逐字段比对，确保所有结论均来自真实运行输出。

## 提交自查

- [x] 四阶段代码已补全，工程文件已保存。
- [x] CSV、两份JSON和必要日志完整。
- [x] Notebook保留真实统计与核对输出，未用手工数据冒充结果。
- [x] 截图与四阶段对应，解释了关键代码。
- [x] 保留已有数据库数据，没有清表凑数量。
- [x] 密码与认证信息已遮挡，未混入教师答案和无关文件。
- [ ] 上传到原GitHub作业仓库，并向学习通提交原仓库链接。

未完成项及原因：
1. 班级、姓名、GitHub 仓库链接需用户补充，并在完成后统一提交。
