# HNCH 发行工具台 V7.4 常用入口增强版

本版本在 V7.3 基础上继续精修，核心目标是更符合游戏发行业务实际使用：打开页面后优先看到「常用入口」和高频业务流程，而不是单纯工具列表。

## 主要改动

1. 新增「常用」分类，并作为默认打开页面。
2. 新增顶部「常用入口」业务区：
   - 提审常用：隐私政策 → APK 检测 → 渠道提审检测
   - 素材常用：全渠道素材 → 商店五图 → Icon 修剪 → Banner 裁剪
   - 版本文档：大灵王版本表 → 隐私合规文档
3. 底部快捷入口继续保留，方便快速打开最高频工具。
4. 新增本机入口时，可以勾选「加入常用入口」和「加入底部快捷入口」。
5. `tools.json` 已拆出，团队正式新增工具时优先修改这个配置文件。
6. 保留 V7.3 的紧凑、轻量、不卡方向。

## 文件结构

```text
index.html
assets/favicon.svg
tools.json
README_DEPLOY.md
```

## 部署方式

把整个目录上传到 `tools.hnchpower.cn` 的网站根目录即可。

必须保留：

```text
index.html
tools.json
assets/favicon.svg
```

如果只本地预览 `index.html`，浏览器可能无法读取 `tools.json`，页面会自动使用内置备用工具列表，不影响预览。

## 新增团队工具

编辑 `tools.json`，增加一项：

```json
{
  "id": "media-report",
  "name": "投放日报",
  "desc": "每日投放消耗与回收查看",
  "url": "https://example.hnchpower.cn/",
  "category": "other",
  "icon": "custom",
  "color": "gray",
  "external": false,
  "dock": false,
  "recommend": false,
  "common": true,
  "keywords": "投放 日报 消耗 回收"
}
```

字段说明：

- `category`：`materials` 素材 / `review` 提审 / `docs` 文档 / `other` 其他
- `common`：是否加入默认「常用入口」
- `dock`：是否加入底部快捷入口
- `recommend`：是否加入右侧推荐入口

