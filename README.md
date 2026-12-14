# 程序化步態運動 · Procedural Gait Locomotion

無預錄動畫的程序化步態：步態相位偏移（四足 walk/trot/pace/gallop/bound、雙足 walk/run/march）、Raibert 式速度預測落腳點規劃、拋物線擺動軌跡、兩節 IK 解膝關節，身體高度與俯仰適應不平地形，並顯示落腳圖。

## 功能
- 身體型態／步態／速度／步頻／地形粗糙度／抬腳高度控制，播放與單步
- 側面場景（地形、IK 腿、落腳點預測虛線）與 footfall diagram
- 純函數核心（`window.__app`）：`terrainHeight`、`phaseState`、`planFootstep`、`swingPos`、`twoBoneIK`、`createState`、`stepSim`

## 免責聲明
非營利教育用途之教學模型。地形與骨骼比例為示意，簡化動力學與平衡控制，不構成專業建議。
