# Kindle HA Dashboard CN

面向老款 Kindle（原设计 KT2）的 HA-IPaper 中文墨水屏界面。当前为 0.1.0 发布候选稿，不是独立 HA 应用。基于 [HA-IPaper](https://github.com/o0Zz/ha-ipaper)；保留其 MIT 许可证。新增代码拟采用 MIT，发布前由作者确认授权。

## 实机运行效果

以下照片均为 Kindle KT2 实际运行拍摄，非模拟效果。

### 首页与智能暖气控制

<table>
<tr>
<td align="center" width="50%">
<img src="screenshots/home.webp" width="400">
<br><b>智能家居首页</b>
</td>
<td align="center" width="50%">
<img src="screenshots/living-workday.webp" width="400">
<br><b>客厅暖气控制</b>
</td>
</tr>
</table>

### 分时控制与环境监测

<table>
<tr>
<td align="center" width="33%">
<img src="screenshots/living-holiday.webp" width="260">
<br>节假日设置
</td>
<td align="center" width="33%">
<img src="screenshots/water-dispenser.webp" width="260">
<br>饮水机控制
</td>
<td align="center" width="33%">
<img src="screenshots/environment.webp" width="260">
<br>空气质量趋势
</td>
</tr>
<tr>
<td align="center">
<img src="screenshots/dining.webp" width="260">
<br>餐厅暖气
</td>
<td align="center">
<img src="screenshots/master.webp" width="260">
<br>主卧暖气
</td>
<td align="center">
<img src="screenshots/second.webp" width="260">
<br>次卧暖气
</td>
</tr>
<tr>
<td align="center">
<img src="screenshots/bathroom.webp" width="260">
<br>卫生间及洗浴模式
</td>
<td align="center">
<img src="screenshots/other.webp" width="260">
<br>其它房间温度趋势
</td>
<td></td>
</tr>
</table>

> 以上为作者家庭实际运行版本。公开版本暂未包含完整离线农历数据，部分功能需要根据个人 Home Assistant 实体及自动化配置进行适配。

## 功能
- 时钟、公历、六列天气预报（最多七天）、十个室内环境卡片。
- 客厅、餐厅、主卧、次卧、卫生间、其它页面；饮水机、环境趋势、运行模式、分时设置。
- 农历接口预留：公开候选稿暂不含来源待核实的历表。可私下使用自己的原模块。
- 可选北京时间趋势图补丁。

## 安装
1. 按上游 README 安装与配置 HA-IPaper；先备份现有配置。不同版本模板接口可能不同，本项目基于原设计的 1.0.3 环境，未在其他版本实机验证。
2. 将 html-template 复制到 HA-IPaper 配置目录。若已有同名文件先备份，勿覆盖运行中的系统来试验。将 config.example.yaml 的 menu 和 html_templates 配置合并进自己的 config.yaml；根据上游版本检查菜单格式。自行填写 HA URL 和本地 token，不要提交 config.yaml。示例地址不可实际连接。
3. 编辑 components/_settings.html，只修改字典右边的值（短实体 ID，不带 sensor. 等域名前缀）。city 修改为所在城市。不存在的监测实体显示缺失值。
4. 将 weather.example.yaml 中的 weather.home_weather 替换为实际天气实体，合并到 HA configuration.yaml 的 template 列表，检查配置后重新加载模板或重启。天气数据单位应为摄氏度、mm、km/h；实际天数取决于天气服务。
5. 在局域网访问 HA-IPaper 自己的地址及端口（示例 8081），先用电脑浏览器检查，再在 Kindle 浏览器访问。越狱、全屏与自动重载工具不在本项目内；根据设备型号与固件参考相应工具官方教程。不要将控制端口暴露到互联网。
6. 控制页需要 HA 中已有的 helpers 和自动化，不会自行创建暖气逻辑。见下节。先使用无真实负载的测试实体验证，再连接设备。不要依赖本面板作为温控或消防保护。

## 控制实体约定
`_settings.html` 中各 `*_mode` 对应 input_select；`override` 对应 input_select，`workday` 对应 binary_sensor，`bath_temp` 对应 input_number。目标温度传感器通过 friendly_name 查找，例如“客厅当前目标温度”。

时段 helper 使用 `{area}_{kind}_p{n}_{suffix}`：area=living,dining,master,second,wc,water；kind=workday,holiday。start/end 为仅时间的 input_datetime；temp 为 input_number（摄氏度、步长0.1，安全上下限由用户设定）；enable 为 input_boolean。主卧/次卧不使用 enable，饮水机不使用 temp 和 enable。各页面段数由其 hp_count 控制。工作日覆盖和运行模式的自动化需用户自行实现；界面仅写入 helper，不代表设备已动作。

## 北京时间曲线（可选）
patches/graph.py 是上传的 HA-IPaper router 修改版，使用 ZoneInfo 与 Matplotlib 的日期 locator/formatter。只在确认对应版本模块接口一致时应用，备份原 router 后在自己维护的构建中替换；不建议直接改容器内临时文件。patches/matplotlibrc 内容为 timezone: Asia/Shanghai；需要让 Matplotlib 读取该目录（例如应用环境 MPLCONFIGDIR=/config）。仅复制文件不保证生效。

## 安全与授权
不含真实 token、原始配置、家用设备序列式 ID 或截图。请勿发布真实配置；已外泄的 token 应撤销。上游 MIT 原始声明见 LICENSE。农历数据的来源备注为 ICU Chinese calendar / Swiss Ephemeris Moshier，生成过程及再分发条件尚待确认，因此公开候选稿只提供空接口。完整原模块不在此包中。第三方越狱工具及字体未打包。未完成完整的 HA/Kindle 实机、设备控制或安全审计。
