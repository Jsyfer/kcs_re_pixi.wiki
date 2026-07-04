# battle

>sample
```json
{
        "api_deck_id": 1,
        "api_formation": [1, 1, 3],
        "api_f_nowhps": [25, 16],
        "api_f_maxhps": [25, 16],
        "api_fParam": [[14, 24, 13, 10], [10, 24, 9, 7]],
        "api_ship_ke": [1503],
        "api_ship_lv": [1],
        "api_e_nowhps": [24],
        "api_e_maxhps": [24],
        "api_eSlot": [[1502, 1513, -1, -1, -1]],
        "api_eParam": [[6, 16, 6, 7]],
        "api_smoke_type": 0,
        "api_balloon_cell": 0,
        "api_atoll_cell": 0,
        "api_midnight_flag": 0,
        "api_search": [4, 5],
        "api_stage_flag": [1, 0, 0],
        "api_kouku": {
            "api_plane_from": [None, None],
            "api_stage1": {
                "api_f_count": 0,
                "api_f_lostcount": 0,
                "api_e_count": 0,
                "api_e_lostcount": 0,
                "api_disp_seiku": 1,
                "api_touch_plane": [-1, -1],
            },
            "api_stage2": None,
            "api_stage3": None,
        },
        "api_support_flag": 0,
        "api_support_info": None,
        "api_opening_taisen_flag": 0,
        "api_opening_taisen": None,
        "api_opening_flag": 0,
        "api_opening_atack": None,
        "api_hourai_flag": [1, 0, 0, 0],
        "api_hougeki1": {
            "api_at_eflag": [0],
            "api_at_list": [0],
            "api_at_type": [0],
            "api_df_list": [[0]],
            "api_si_list": [[4]],
            "api_cl_list": [[2]],
            "api_damage": [[30]],
        },
        "api_hougeki2": None,
        "api_hougeki3": None,
        "api_raigeki": None,
    }
```

## ⚓ 基础与阵型信息

* api_deck_id: 1
* 出击的舰队编号。这里代表你使用的是第 1 舰队。
* api_formation: [1, 1, 3]
* 阵型与交战形态。
   * 第一个 1：我方阵型（1=单纵阵）。
   * 第二个 1：敌方阵型（1=单纵阵）。
   * 第三个 3：航向交战形态（3=反航战。其他如 1=同航战，2=反航战，4=T字有利）。

## 🚢 我方（F_Fleet）状态

* api_f_nowhps: [25, 16]
* 我方各舰船的当前 HP（血量）。当前舰队有 2 艘船，剩余血量分别为 25 和 16。
* api_f_maxhps: [25, 16]
* 我方各舰船的最大 HP。这里全满血，说明是无伤进战斗。
* api_fParam: `[[14, 24, 13, 10], [10, 24, 9, 7]]`
* 我方各舰船的基础属性四维。
   * 每艘船对应一个数组，四个数字通常代表：[火力, 雷装, 对空, 装甲]。

## 👾 敌方（E_Enemy）状态

* api_ship_ke: [1503]
* 敌方各舰船的 ID（船只代号）。1503 代表特定的深海栖舰（例如驱逐I级）。
* api_ship_lv: [1]
* 敌方各舰船的等级。这里是一只 1 级的深海栖舰。
* api_e_nowhps / api_e_maxhps: [24]
* 敌方各舰船的当前 HP 与 最大 HP。这里只有 1 艘敌舰，血量为 24。
* api_eSlot: `[[1502, 1513, -1, -1, -1]]`
* 敌方各舰船的装备槽/武器 ID。-1 代表空槽。
* api_eParam: `[[6, 16, 6, 7]]`
* 敌方各舰船的基础属性四维 [火力, 雷装, 对空, 装甲]。

## 🌫️ 环境与特殊机制

* api_smoke_type: 0
* 烟幕状态（0=未使用烟幕）。
* api_balloon_cell / api_atoll_cell: 0
* 是否为气球点或环礁点（0=否）。
* api_midnight_flag: 0
* 夜战标志。0 代表白天开始的正常战斗（1 代表直接进入夜战的夜战点）。
* api_search: [4, 5]
* 索敌结果。通常第一个数字代表我方，第二个代表敌方（例如：4=索敌成功，5=敌方索敌成功/未成功等状态码）。
* api_stage_flag: [1, 0, 0]
* 航空战各阶段触发标志。[航空对空战, 航空对地/对舰攻击, 额外阶段]。这里只有第一阶段对空索敌触发了。

## ✈️ 航空战阶段（api_kouku）

* api_plane_from: [None, None]
* 双方派出飞机的基地/舰船位置（这里为 None，代表没有飞机起飞）。
* api_stage1: 航空战第一阶段（制空权争夺）
* api_f_count / api_f_lostcount: 我方飞机总数与击落数（均为 0）。
   * api_e_count / api_e_lostcount: 敌方飞机总数与击落数（均为 0）。
   * api_disp_seiku: 制空权状态（1=制空权确保）。
   * api_touch_plane: 触接状态（[-1, -1] 代表双方均未触发飞机触接）。
* api_stage2 / api_stage3: None
* 因为没有飞机进行后续的对空防御和投弹攻击，所以这两个阶段为 None（无）。

## ⚔️ 战斗开始前阶段

* api_support_flag / api_support_info: 0 / None
* 支援舰队标志。0 且为 None 代表本场战斗没有触发支援。
* api_opening_taisen_flag / api_opening_taisen: 0 / None
* 开幕反潜阶段标志（0=未触发）。
* api_opening_flag / api_opening_atack: 0 / None
* 开幕雷击（鱼雷）阶段标志（0=未触发）。

## 💥 炮击与雷击战阶段（核心战斗伤害）

* api_hourai_flag: [1, 0, 0, 0]
* 后续战斗阶段触发标志。
   * 这里四个数字分别代表 [白天炮击战第一轮, 白天炮击战第二轮, 白天炮击战第三轮(长射程等), 雷击战]。
   * 1 代表只有第一轮炮击战触发了，后面几轮和雷击战都没有发生。
* api_hougeki1: 第一轮炮击战的详细数据：
* api_at_eflag: [0] -> 攻击方阵营（0=我方攻击，1=敌方攻击）。这里是我方在攻击。
   * api_at_list: [0] -> 攻击方在舰队中的位置（0 代表我方第 1 艘船/旗舰发起攻击）。
   * api_at_type: [0] -> 攻击类型（0=普通攻击）。
   * api_df_list: `[[0]]` -> 被攻击方（防御方）的位置（0 代表敌方第 1 艘船）。
   * api_si_list: `[[4]]` -> 使用的装备/武器 ID（4 代表某种小口径主炮）。
   * api_cl_list: `[[2]]` -> 暴击标志（0=MISS，1=普通命中，2=暴击/Critical）。
   * api_damage: `[[30]]` -> 造成的伤害。这里我方旗舰一炮对敌方 1 号舰轰出了 30 点暴击伤害。
* api_hougeki2 / api_hougeki3 / api_raigeki: None
* 第二轮、第三轮炮击以及最后的雷击战全部为 None，因为敌方只有 1 艘 24 血的船，在第一轮炮击里被我方旗舰一炮打了 30 血，直接当场击沉（大破/沉没），战斗直接结束了。

------------------------------
# battleresult

> sample
```json
{
    "api_ship_id": [
        1505,
        1501,
        1501
    ],
    "api_win_rank": "A",
    "api_get_exp": 15,
    "api_mvp": 1,
    "api_member_lv": 120,
    "api_member_exp": 56103372,
    "api_get_base_exp": 50,
    "api_get_ship_exp": [
        -1,
        150,
        50,
        -1,
        -1,
        -1,
        -1
    ],
    "api_get_exp_lvup": [
        [
            72,
            100,
            300
        ],
        [
            204,
            300
        ]
    ],
    "api_dests": 2,
    "api_destsf": 1,
    "api_quest_name": "鎮守府正面海域",
    "api_quest_level": 1,
    "api_enemy_info": {
        "api_level": "",
        "api_rank": "",
        "api_deck_name": "敵主力艦隊"
    },
    "api_first_clear": 0,
    "api_mapcell_incentive": 0,
    "api_get_flag": [
        0,
        1,
        0
    ],
    "api_get_ship": {
        "api_ship_id": 1,
        "api_ship_type": "駆逐艦",
        "api_ship_name": "睦月",
        "api_ship_getmes": "睦月です。<br>はりきって、まいりましょー！"
    },
    "api_get_eventflag": 0,
    "api_get_exmap_rate": 0,
    "api_get_exmap_useitem_id": 0,
    "api_escape_flag": 0,
    "api_escape": null
}
```

## 🏆 胜负与核心战果

* api_win_rank: "A"
* 本场战斗的评价（Rank）。这里是 A胜（其他常见评级有 SS/S/A/B/C/D/E）。
* api_dests: 2
* 击沉敌舰的总数量。你在本场战斗中一共击沉了 2 艘敌方船只。
* api_destsf: 1
* 是否击沉敌方旗舰。1 代表成功击沉敌方旗舰（0 代表未击沉）。

## 📈 提督（玩家）经验值

* api_get_exp: 15
* 提督（玩家账号）获得的经验值。本场战斗为提督增加了 15 点经验。
* api_member_lv: 120
* 提督当前的等级。此时提督等级为 120 级。
* api_member_exp: 56103372
* 提督当前的累积总经验值。

## ⚓ 舰娘经验值与升级

* api_get_base_exp: 50
* 本场战斗的基础经验值。这是计算各个位置舰娘实际获得经验的基数（例如：S胜/A胜、旗舰加成、MVP加成都会在这个基数上进行乘法计算）。
* api_mvp: 1
* 获得 MVP 的舰娘位置。1 代表你舰队中的 第 1 艘船（旗舰） 获得了 MVP（注：API 中的索引通常从 1 开始对应舰队位置）。
* api_get_ship_exp: [-1, 150, 50, -1, -1, -1, -1]
* 舰队中各位置舰娘实际获得的经验值。
   * 数组长度通常对应舰队最大位置（或包含游击部队/联合舰队的占位）。-1 代表该位置没有船。
   * 这里显示：2号位舰娘获得了 150 点经验，3号位舰娘获得了 50 点经验。
* api_get_exp_lvup: `[[72, 100, 300], [204, 300]]`
* 舰娘距离下一次升级（Level Up）所需的经验值数据。
   * 每个内部数组对应一艘获得了经验的船，里面的数字通常代表 [当前升下一级还差多少经验, 下一级总需经验, 再下一级总需经验...]，用于客户端结算界面动画的条形图显示。

## 🎁 掉落舰娘信息

* api_get_flag: [0, 1, 0]
* 掉落物品/舰娘的类型标志。第二个数字为 1，代表成功掉落了新舰娘。
* api_get_ship:
* 本场战斗掉落（打捞）到的舰娘详细信息：
   * api_ship_id: 1 -> 该舰娘的图鉴 ID（1号是睦月）。
   * api_ship_type: "駆逐艦" -> 舰种为驱逐舰。
   * api_ship_name: "睦月" -> 舰娘名字。
   * api_ship_getmes: "睦月です。
   はりきって..." -> 获得该舰娘时，屏幕上显示的台词（带 HTML 换行符 <br>）。

## 🗺️ 海域与敌方信息

* api_quest_name: "鎮守府正面海域"
* 当前出击的地图名称（这里是 1-1 地图：镇守府正面海域）。
* api_quest_level: 1
* 海域难度等级。
* api_enemy_info:
* 敌方舰队的信息：
   * api_deck_name: "敵主力艦隊" -> 敌方舰队的名称（显示在结算界面）。
   * api_level / api_rank: 均为空字符串 ""（通常敌方舰队整体等级在结算中不单独显示）。

## ⚔️ 敌方阵容（用于图鉴或历史记录）

* api_ship_id: [1505, 1501, 1501]
* 敌方本场战斗的真实配置 ID 列表。代表你刚刚击败的敌军是由一只 ID 为 1505 的深海栖舰和两只 1501 的深海栖舰组成的（例如驱逐ハ级、驱逐イ级等）。

## 🛡️ 特殊机制与活动标志

* api_first_clear: 0
* 是否是首次通关该地图（0=否，1=是。如果是 1 客户端会播放海域突破动画）。
* api_mapcell_incentive: 0
* 地图格子额外奖励标志。
* api_get_eventflag: 0
* 活动海域奖励标志（0 代表非活动图或未触发活动特殊奖励）。
* api_get_exmap_rate / api_get_exmap_useitem_id: 0 / 0
* Extra Operation（EO 勋章图）血条扣减比例 或 相关道具 ID。这里为 0 说明不是 EO 图或者血条没变化。
* api_escape_flag / api_escape: 0 / null
* 舰队退避机制标志。当携带了“舰队司令部设施”且有驱逐舰大破时，用于记录是否有船只在战斗后触发了护卫退避。这里为 0 和 null 代表没有触发退避。

------------------------------
