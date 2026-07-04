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
如果您需要编写相关的数据解析脚本（例如 Python），或者想了解如何提取特定数值，可以告诉我，我能为您提供对应的代码示例！