# 房间电路 3D 查看器（BIM Sketch-to-3D 原型）

不用学 Revit / AutoCAD。**你用一句话描述房间，就能在浏览器里看到可旋转、可缩放的 3D 电路图。**

## 怎么用

1. 双击打开 `index.html`（任意现代浏览器，手机也行，需要联网加载 Three.js）。
2. 顶部下拉选一个**示例房间**，立刻就能看到 3D 效果。
3. 想做自己的房间：**用文字把房间描述给我（Claude）**，我帮你生成下面这种 JSON，
   你粘到右侧文本框，点「渲染 3D」即可。

> 工作分工：**你说人话 → 我（Claude）翻译成 JSON → 网页渲染 3D**。
> 你不需要手写 JSON，自然语言描述就行，比如：
> “一个 4×3.5 米、层高 2.8 的卧室，门在南墙、窗在北墙，配电箱在南墙角，
> 四面墙各放几个插座，床头来个高位插座，天花板中间一盏主灯，开关在门边。”

## 操作

- 拖动 = 旋转 · 滚轮 = 缩放 · 右键拖动 = 平移
- 右侧可切换：墙体 / 线路 / 标注 / 地面网格
- 「视角复位」回到默认角度

## 数据格式（JSON Schema）

```jsonc
{
  "name": "主卧",
  "room": { "width": 4.0, "depth": 3.5, "height": 2.8 },   // 米

  // 门窗（可选）
  "openings": [
    { "type": "door",   "wall": "south", "offset": 1.4, "width": 0.9, "height": 2.05 },
    { "type": "window", "wall": "north", "offset": 1.2, "width": 1.6, "height": 1.3, "sill": 0.9 }
  ],

  // 电气元件
  "fixtures": [
    { "id": "panel1",  "type": "panel",  "wall": "south", "offset": 0.3, "height": 1.5 },
    { "id": "sw_main", "type": "switch", "wall": "south", "offset": 2.45, "height": 1.3, "label": "主灯开关" },
    { "id": "o1",      "type": "outlet", "wall": "west",  "offset": 0.6, "height": 0.3 },
    { "id": "L1",      "type": "light",  "x": 2.0, "z": 1.75, "label": "主灯" }
  ],

  // 布线：自动从配电箱沿天花板连到每个元件
  "wiring": { "source": "panel1" }
}
```

### 字段说明

| 字段 | 含义 |
|------|------|
| `room.width/depth/height` | 房间宽 / 进深 / 层高，单位米 |
| `wall` | 元件所在墙：`north` `south` `east` `west` |
| `offset` | 沿该墙从“左端”起算的距离（米）。north/south 左端在 x 最小处；west/east 左端在 z 最小处 |
| `height` | 元件离地高度（米）。插座默认 0.3，开关约 1.3 |
| `type` | `outlet` 插座 / `switch` 开关 / `light` 灯具 / `panel` 配电箱 |
| `light.x / light.z` | 灯具在天花板的平面坐标（从房间左下角 0,0 起算，米） |
| `wiring.source` | 起点配电箱的 `id`，留空则自动找第一个 panel |

## 路线图

- [x] 文字描述 → 单房间 3D 电路（当前版本）
- [ ] 拍照手绘草图 → 自动识别成 JSON
- [ ] 加水路（进水/排水/热水）
- [ ] 多房间 / 多楼层
- [ ] 导出 `.glb` 模型 / 材料清单 / IFC（BIM 标准格式）

## 技术

- 纯前端，零安装：`Three.js`（CDN）+ 原生 JS，单个 `index.html`。
- 中间层是一份简单的结构化 JSON——输入方式（文字/草图/图纸）和输出方式（网页/导出）
  都围绕它扩展，互不影响。
