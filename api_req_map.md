# select_eventmap_rank

sample response
```json
{
    "api_maphp": {
        "api_now_maphp": 354,
        "api_max_maphp": 354,
        "api_gauge_type": 2,
        "api_gauge_num": 1
    },
    "api_sally_flag": [
        1,
        0,
        0
    ],
    "api_s_no": 1
}
```

关于**活动海域（Event Map）状态**的 API 响应数据（通常出现在 `api_req_map/start` 或 `api_get_member/mapinfo` 等接口中）。

各个字段的具体含义如下：

### `api_maphp`（海域血量/血条相关信息）

该对象包含了当前活动关卡血条的状态信息：

* **`api_now_maphp`**: **当前海域剩余血量（HP）**。在这里是 `354`，表示当前血条还剩 354 点。
* **`api_max_maphp`**: **海域总血量（HP上限）**。在这里是 `354`，说明此时血条是满的，战斗尚未对血条造成伤害。
* **`api_gauge_type`**: **血条类型**。`2` 通常代表这是一个 **红血条（Boss战血条/战力条）**。如果是 `3` 则通常代表运输血条（TP条）。
* **`api_gauge_num`**: **当前是第几阶段血条**。`1` 表示当前海域（或当前关卡）的**第 1 阶段血条**（很多活动海域有解密或多阶段多血条，如 E1-1、E1-2 等）。

### `api_sally_flag`（出击贴条标签）

* **`[1, 0, 0]`**: 这是一个阵列/数组，代表该海域允许哪些出击限制标签（俗称“贴条”）的舰队出击，或者代表该海域会给没有贴条的舰娘贴上哪种标签。
* 在这里，第一个元素为 `1`，意味着该海域对应的是该活动的 **第 1 种出击标签**（例如当前的“第三十一战队”贴条）。



### `api_s_no`（当前选中的正方/地图分歧点编号）

* **`api_s_no`: 1**: 代表出击的**起点编号**。在这里 `1` 通常指代地图上的第一个出发点（起点1/Start 1）。对于有多个起点的复杂地图，这个数字会对应不同的出发位置。

# start

在发送出击请求（`api_req_map/start` 或 `api_req_map/next`）时，API 返回的数据中（通常包裹在 `api_cell_id` 对应的地图格子主数据 `api_mst_mapcell`，或者直接作为当前格子的属性返回）中，**`api_color_no`（即 `color_no`）的值，代表的是当前舰队所到达的“地图点（Node）的事件/视觉类型颜色”**。

在官方的底层设计和各种辅助工具（如 Poi、ElectronicObserver）中，这个数值与游戏画面中罗盘旋转后、舰队移动到的**圆圈（点）的颜色和对应的事件**是严格一一对应的：

### `api_color_no` 核心数值对应表

| 名称 | 图例 | api_color_no | api_event_kind | api_event_id |
| --- | --- | --- | --- | --- |
| スタート地点 | <img width="90" height="90" alt="image" src="https://github.com/user-attachments/assets/ed48df64-e726-47ae-bbc5-f1e798ab1cd2" /> | 任意 | 1 | 0 |
| 空白マス | <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/75819fe0-4341-4247-8d2b-03cb03bdc038" /> | 0 or >=16任意值 | null | null |
| 戦闘回避マス | <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/cfd6986c-4b5b-444f-a284-b5eeb49daab9" /> | 1 | null | null |
| 資源獲得マス | <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/cb4e0eed-bdfd-42a5-951a-9125e7dcc5b4" /> | 2 | null | null |
| うずしおマス | <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/29643ffb-7e44-4f17-9f0f-f46a73d9b160" /> | 3 | null | null |
| 通常戦闘マス | <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/226240bc-dbc5-47a7-aa0e-bb00f3371a09" /> | 4 | null | null |
| ボスマス | <img width="58" height="61" alt="image" src="https://github.com/user-attachments/assets/ba92c158-2f68-4e43-bf85-80cdbc7964f5" /> | 5 | null | null |
| 資源獲得マス | <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/cb4e0eed-bdfd-42a5-951a-9125e7dcc5b4" /> | 6 | null | null |
| 航空戦マス | <img width="80" height="53" alt="image" src="https://github.com/user-attachments/assets/bd80b6d3-b751-487d-80fa-aa746227dfbd" /> | 7 | null | null |
| 港湾マス | <img width="65" height="67" alt="image" src="https://github.com/user-attachments/assets/4e6035f3-9093-46c5-831c-f938fce2d218" /> | 8 | null | null |
| 航空偵察マス | <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/10936469-733c-4e01-8a88-1b921aea8498" /> | 9 | null | null |
| 空襲戦マス | <img width="76" height="44" alt="image" src="https://github.com/user-attachments/assets/e0486986-cace-4b2d-95b9-faf892583aae" /> | 10 | null | null |
| 開幕夜戦マス | <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/4fd05272-f4e4-48d5-a612-23b1d7632d13" /> | 11 | null | null |
| 払暁戦マス | <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/2bf95b03-92a7-48a3-b1b4-8bce6e2d568a" /> | 12 | null | null |
| レーダー射撃マス | <img width="52" height="55" alt="image" src="https://github.com/user-attachments/assets/c018b3b1-8787-4d12-b0b2-85bb19993393" /> | 13 | null | null |
| 戦闘回避マス | <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/cfd6986c-4b5b-444f-a284-b5eeb49daab9" /> | 14 | null | null |
| 対潜空襲戦マス | <img width="62" height="48" alt="image" src="https://github.com/user-attachments/assets/d2eb39f1-abcd-4e1a-bc27-085053c8d555" /> | 15 | null | null |
> [refer link](https://wikiwiki.jp/kancolle/%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E6%B5%B7%E5%9F%9F%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88/%E6%B5%B7%E5%9F%9FMAP%E7%94%A8%E7%B4%A0%E6%9D%90)


在 `api_req_map/start` 或 `next` 的返回数据中，`api_event_kind`（事件种类）是与 `api_event_id`（事件ID）**组合使用**的。

简单来说：**`api_event_id` 决定了大分类（比如：这是个战斗点），而 `api_event_kind` 决定了小分类（具体是什么形式的战斗，从而让前端加载不同的UI、UI背景以及阵型选择界面）。**

以下是 `api_event_kind` 最核心的数值对应表：

### 1. 当 `api_event_id = 4`（常规战斗点）时：

`api_event_kind` 用来区分遭遇战的具体模式：

* **`1`：常规昼夜战（通常战）** —— 最普通的战斗，白天打完可以追击进入夜战。
* **`2`：夜战突入战（夜战点）** —— 进点直接是纯黑夜景，直接从夜战开始打（如常规图 5-3）。
* **`3`：航空战点（纯空袭战）** —— 双方只进行航空战阶段（两次不扣除常规弹药的空袭），随后直接结算，没有炮击战。
* **`4`：敌方联合舰队战（通常战）** —— 敌方是 12 只船的联合舰队（如活动图后段），我方单舰队或联合舰队与其进行常规昼夜战。
* **`5`：敌方联合舰队空袭战** —— 敌方联合舰队对我方进行纯空袭。
* **`6`：长距离空袭战（通常空袭）** —— 区别于普通的纯航空战，这类点往往在地图上有特殊图标或多次空袭判定。
* **`7`：夜转昼战（夜昼战）** —— 特殊战斗模式，从夜战开始，若未全灭敌人则进入白天继续炮击。

### 2. 当 `api_event_id = 5`（Boss 战点）时：

其数值逻辑与上面类似，用来定义 Boss 战的模式：

* **`1`：常规 Boss 昼夜战** —— 最普通的深海旗舰 Boss 战。
* **`2`：Boss 夜战突入战** —— 直接以夜战面对 Boss 旗舰。
* **`3`：Boss 联合舰队战** —— 最终关卡中，Boss 以 12 人联合舰队姿态迎战。
* **`4`：Boss 联合舰队空袭战**

### 3. 当 `api_event_id = 2` 或 `3`（资源获取 / 损失点）时：

* **`0` / `1`：常规获取或漩涡损失** —— 正常捡到或扣除资源。
* **`2`：道具/特殊资材获取** —— 比如捡到应急修理要员（损管）、家具箱、开发资材、高速建造材或活动特殊给粮舰道具。

### 4. 当 `api_event_id = 7`（航空侦察点）时：

* **`0`：无/默认**
* **`1` / `2`：航空侦察 G 点 / H 点等类型** —— 配合特定的侦察机判定，区分当前进行的是一式还是二式航空侦察（界面表现和奖励池不同）。

---

### 总结两者的配合方式（举例）：

如果你在 API 抓包中看到：

* `api_event_id: 4`, `api_event_kind: 1` $\rightarrow$ 前端提示：**前方发现敌主力舰队（普通水面战，选阵型）**。
* `api_event_id: 4`, `api_event_kind: 2` $\rightarrow$ 前端提示：**夜间作战突入（夜战点，选阵型）**。
* `api_event_id: 5`, `api_event_kind: 3` $\rightarrow$ 前端提示：**敌深海联合舰队 主力决战（Boss 联合舰队战，亮起激昂的 Boss BGM）**。