## start

**Response**

| 字段 | 类型 | 说明 | 取值 |
|------|------|------|------|
| api_cell_data | array | 地图所有点信息 | |
| api_rashin_flg | int | 是否需要罗盘 | 0/1 |
| api_rashin_id | int | 罗盘方向ID | |
| api_maparea_id | int | 海域ID | |
| api_mapinfo_no | int | 地图编号 | |
| api_no | int | 下一个点位编号 | |
| api_color_no | int | 点颜色 | 1~7 |
| api_event_id | int | 点事件ID | |
| api_event_kind | int | 点事件类型 | 0~15 |
| api_next | int | 是否继续前进 | 0=终点，1=继续 |
| api_bosscell_no | int | Boss点编号 | |
| api_bosscomp | int | Boss是否击破 | 0=否，1=是 |
| api_limit_state | int | 出击限制状态 | |
| api_from_no | int | 上一个点编号 | |