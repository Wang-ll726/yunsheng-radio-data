# yunsheng-radio-data

云声收音机（复古网络收音机）云端增量电台表。

- `meta.json`：版本号 `v`、增量总条数 `count`、增量文件列表 `files`
- `add-YYYYMMDD.jsonl`：每行一个电台，字段 `n`（名称）/`u`（流地址）/`m`（备用源数组）/`p`（省份）/`c`（分类）

App 每日最多检查一次 `meta.json`，版本变化时拉取全部 `files` 合并到内置 1822 台之上。
