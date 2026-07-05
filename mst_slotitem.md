> sample
```json
{
    "api_id": 61,
    "api_sortno": 61,
    "api_name": "二式艦上偵察機",
    "api_type": [
        5,
        7,
        9,
        9,
        1
    ],
    "api_taik": 0,
    "api_souk": 0,
    "api_houg": 0,
    "api_raig": 0,
    "api_soku": 0,
    "api_baku": 0,
    "api_tyku": 1,
    "api_tais": 0,
    "api_atap": 0,
    "api_houm": 3,
    "api_raim": 0,
    "api_houk": 0,
    "api_raik": 0,
    "api_bakk": 0,
    "api_saku": 7,
    "api_sakb": 0,
    "api_luck": 0,
    "api_leng": 0,
    "api_cost": 6,
    "api_distance": 5,
    "api_rare": 1,
    "api_broken": [
        3,
        1,
        0,
        13
    ],
    "api_usebull": "0"
}
```

## 🏷️ 基础信息

* api_id: 61
* 装备唯一 ID。在数据库和代码中代表“二式舰上侦察机”。
* api_sortno: 61
* 图鉴/排序编号。决定该装备在游戏图鉴及装备仓库里的显示位置。
* api_name: "二式艦上偵察機"
* 装备名称。

## 📊 分类与定位

* api_type: [5, 7, 9, 9, 1]
* 装备类型的核心分类数组（包含 5个数字，分别用于不同的判定系统）：
   * 5：大分类（如：航空机/舰载机）。
   * 7：图鉴及改修系统分类（如：舰上侦察机）。
   * 9：具体的装备小分类（如：舰上侦察机分类）。
   * 9：战斗与夜战攻击类型判定分类。
   * 1：装备图标 ID（1 代表绿色的舰载机/侦察机图标）。 [1, 2, 3] 

## ⚔️ 战斗面板属性（红/黄字属性）

* api_taik (耐久): 0
* api_souk (装甲): 0
* api_houg (火力): 0
* api_raig (雷装): 0
* api_soku (速度): 0 （通常用于舰娘，装备上恒为0）
* api_baku (爆装): 0
* api_tyku (对空): 1 （为舰娘提供 +1 对空）
* api_tais (对潜): 0
* api_atap (攻击命中): 0 （通常不用，由下面的 api_houm 控制）

## 🎯 补正与隐藏属性

* api_houm (炮击命中): 3
* 提供 +3 命中 属性。
* api_raim (雷击命中): 0
* api_houk (炮击闪避): 0
* api_raik (雷击闪避): 0
* api_bakk (爆击闪避/对空闪避): 0
* api_saku (索敌): 7
* 提供 +7 索敌 属性（舰侦的核心属性，用于地图开幕索敌和带路判定）。
* api_sakb (索敌补正/基地索敌): 0
* api_luck (运): 0
* api_leng (射程): 0 （0 代表“无”或“短射程”，不改变舰娘的基础射程）

## 🗺️ 基地航空队相关属性

* api_cost: 6
* 基地航空队出击配给消耗。当把这架飞机放到基地航空队（陆航）并出击时，每 1 队（1中队）消耗的铝资源基数。
* api_distance: 5
* 陆航航程（作战半径）。代表这架飞机的飞行距离为 5。在陆航组队时会用于计算全队的平均或最短航程。

## 📦 经济与拆解资源

* api_rare: 1
* 稀有度（1 代表 Rare 蓝底，通常 0=Common 2=Hrare 3=Srare...）。
* api_broken: [3, 1, 0, 13]
* 废弃（拆解）该装备时获得的资源量。
   * 对应的资源顺序为 [燃料, 弹药, 钢材, 铝] 。
   * 拆掉这架飞机可以获得：3 燃料、1 弹药、0 钢材、13 铝。 [3, 4] 
* api_usebull: "0"
* 是否消耗弹药。字符串格式的特殊标识（通常为 "0" 代表其作为普通装备不直接独立消耗补给）。

------------------------------
如果您需要编写浏览器扩展（如 Poi、KCV）或陆航航程/索敌计算器的 Python 脚本，想知道如何利用 api_type 数组或 api_distance 进行具体公式计算，可以随时告诉我！

[1] [[https://np-complete.gitbook.io](https://np-complete.gitbook.io/c86-kancolle-api/general)](https://np-complete.gitbook.io/c86-kancolle-api/general)
[2] [[https://kancolle.fandom.com](https://kancolle.fandom.com/wiki/Tutorial:_Troubleshooting)](https://kancolle.fandom.com/wiki/Tutorial:_Troubleshooting)
[3] [[https://kancolle.fandom.com](https://kancolle.fandom.com/wiki/User_blog:Rephira/Guide_to_reading_Raw_API_Data)](https://kancolle.fandom.com/wiki/User_blog:Rephira/Guide_to_reading_Raw_API_Data)
[4] [[https://github.com](https://github.com/kcwiki/kancolle-data/blob/master/api/api_start2.ts)](https://github.com/kcwiki/kancolle-data/blob/master/api/api_start2.ts)