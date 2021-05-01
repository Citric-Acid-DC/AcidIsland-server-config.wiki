
    汉化日记   by Citric_Acid_DC
                              
    1.bentobox汉化:                (用">>XXX<<"注释内部需要填的参数,实际修改时不需要加">><<")(json文件用TXT格式打开)

    在 plugins --> BentoBox --> database目录下
                                                

        BiomesObject (生物群系) -->   XXXXXXXX.json  文件下

            "friendlyName": ">>想要显示的名称<<"
            "description": [
               ">>想要显示的描述<<"
              ],
            "requiredCost": >>修改为这个群系需要消耗的金钱<<,


        challenge (挑战) -->  Acidisland_XXXXXX.json 文件下

            "friendlyName": ">>想要显示的名称<<"
            "description": [>>完成这个挑战需要做些什么<<],
            "rewardText": ">>完成挑战后的奖励描述<<",
            "repeatRewardText": ">>重复完成挑战的奖励描述(只有重复完成的挑战需要设置)<<",


        challengeLevel  (挑战等级)  -->  Acidisland_XXXXXX.json  文件下

            "friendlyName": ">>显示的名称<<",
            "unlockMessage": ">>解锁之后的提示语<<",
        

        ControlPanelObject (/menu 菜单界面显示汉化) -->  AcidIsland_default.json  文件下(下面是我汉化好的,可以直接用)
            下面是全部完整的文件,可以直接把文件里面的覆盖掉

    {
      "uniqueId": "AcidIsland_default",
      "defaultPanel": true,
      "gameMode": "AcidIsland",
      "permissionSuffix": "default",
      "panelName": "&1菜单",
      "panelButtons": [
        {
          "slot": 0,
          "material": "GRASS",
          "descriptionLines": [
            "&1回到 &5 你的岛屿"
          ],
          "command": "[label] go",
          "name": "岛屿(Island)"
        },
        {
          "slot": 8,
          "material": "LAVA_BUCKET",
          "descriptionLines": [
            "打开岛屿设置"
          ],
          "command": "[label] settings",
          "name": "设置(Settings)"
        },
        {
          "slot": 3,
          "descriptionLines": [
            "列出队伍成员列表"
          ],
          "command": "[label] team",
          "name": "队伍(Team)"
        },
        {
          "slot": 1,
          "material": "WHITE_BED",
          "descriptionLines": [
            "把你的家设置在这里"
          ],
          "command": "[label] sethome",
          "name": "设置家(Set Home)"
        },
        {
          "slot": 9,
          "material": "ACACIA_STAIRS",
          "descriptionLines": [
            "岛屿等级",
            "等级: %Level_acidisland_island_level%"
          ],
          "command": "[label] level",
          "name": "查看等级(Calculate Level)"
        },
        {
          "slot": 10,
          "material": "BOOK",
          "descriptionLines": [
            "列出排名前10的岛屿"
          ],
          "command": "[label] top",
          "name": "前十名(Show top 10)"
        },
        {
          "slot": 12,
          "material": "OAK_SIGN",
          "descriptionLines": [
            "列出可用传送点(warps)"
          ],
          "command": "[label] warps",
          "name": "列出传送点(Show warps)"
        },
        {
          "slot": 5,
          "material": "BEDROCK",
          "descriptionLines": [
            "回到主城"
          ],
          "command": "[label] spawn",
          "name": "主城(Spawn)"
        },
        {
          "slot": 14,
          "material": "OAK_SAPLING",
          "descriptionLines": [
            "修改岛屿群系"
          ],
          "command": "[label] biomes",
          "name": "生物群系(Biomes)"
        },
        {
          "slot": 15,
          "material": "ENCHANTING_TABLE",
          "descriptionLines": [
            "查看挑战/成就/进度(Challenges)"
          ],
          "command": "[label] challenges",
          "name": "挑战/成就/进度(Challenges)"
        }
      ]
    }





