# 菲尔透明立绘修正 v19

> 历史版本记录。v20 起只保留本版六套服装的 neutral 全身 PNG；另外30张非 neutral 全身 PNG 已由原图头肩像替代，并在旧素材清理中删除。以下36张及其 SHA256 描述的是 v19 当时的成品，不是当前游戏的文件清单。当前显示方案见 [FIO-BUST.md](FIO-BUST.md)，删除清单见 [PORTRAIT-CLEANUP.json](PORTRAIT-CLEANUP.json)。

版本：`native-seam-edge-v19`。保留用户选定的六套服装、每套六种表情，共36张完整透明PNG；旧 `fio-swim-*` 六槽继续别名到游泳后湿装。

本轮沿用现有姿势、衣服、头发和脸部外轮廓。面部只修复原表情局部覆盖的肤色接缝及旧笔画残留，表情细节来自既有认可图。边缘只清理纸底残留和已确认的发丝空隙，并保护深色轮廓、白衣、眼睛高光及湿装水滴；同一服装六种表情共用完全一致的透明度及身体。未生成新人物图。

游戏直接绘制每个表情的一张完成PNG，避免运行时叠加局部表情再次产生接缝。原图、视区和分层信息保留作来源记录；背景、CG、吉娜、波鲁克及剧情未因本轮接入而改变。

干泳装恢复为用户选定的白色上衣、蓝色短裤、手持格纹衬衫原图。游泳后仍使用湿发、白色短裤的独立湿装。

36张PNG的最终文件SHA256、透明通道SHA256、来源图SHA256及视区见 [FIO-NATIVE.json](FIO-NATIVE.json)。最终SHA为本版本的固定母版凭据，后续修图应另立版本，不覆盖本凭据。

- 面部局部修复范围与统计：[FIO-FACE-REPAIR.json](FIO-FACE-REPAIR.json)
- 纸边、发丝孔洞、内区及水滴保护记录：[FIO-EDGE-REPAIR.json](FIO-EDGE-REPAIR.json)
- 认可原图及蓝短裤干泳装来源：[APPROVED-PORTRAITS.json](APPROVED-PORTRAITS.json)

当前 `python3 scripts/test-fio-native.py` 检查六张 neutral 母版未变、30张原图头肩像、42个槽位、干湿分离及透明通道。离线和托管打包另由对应测试检查PNG已收集并只绘制一次。静态与VM检查不代表浏览器画面检查。
