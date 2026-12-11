# ok-kes 合并版（1.4.4 基础 + 定制优化）

《卡厄思梦境》自动化工具，基于图像识别，支持后台运行。

## 这是什么

把两个仓库合并成一个可直接编译打包的完整工程：

| 来源 | 贡献内容 |
|---|---|
| [hemosi/ok-kes-yyy](https://github.com/hemosi/ok-kes-yyy) | 完整工程骨架：`ok/` 框架、`src/`、`main.py`、依赖清单、构建配置 |
| [2825121734/ok-kes-custom](https://github.com/2825121734/ok-kes-custom) | 定制优化：`ok_tasks/` 全部任务逻辑、`ok/gui/tasks/` 界面控件 |

原 `ok-kes-custom` 只是一个**覆盖层**（只有 `ok_tasks/` 和 `ok/gui/tasks/`，没有框架、没有入口、没有构建配置），
设计用途是解压覆盖到已安装的 1.4.17 目录里。本仓库把它落进了源码，可以直接编译出安装包。

## 定制内容

### 界面与配置
- 主战员立绘槽横向排列（1/2/3 号位），支持从立绘库选择或手动输入
- 卡牌/装备列表改为图标选择器（带绿色序号、按选择顺序排优先级、已选置顶、分页加载）
- 装备图标分类：武器 / 护甲 / 饰品
- 配置说明补全，长说明改为悬浮提示

### 选卡与图钉
- 图钉识别：橙色方块图钉 + 橙色圆形图钉双模板，多尺度匹配
- 图钉分属多个战员时优先刷存档主战员（头像近邻 → 同排 → 卡名兜底）
- 闪光：图钉优先；无图钉按闪光列表/优先级；列表未命中兜底选第一张
- 复制：只复制带图钉的卡，没有图钉直接跳过
- 加工记忆：图钉优先

### 商店与删卡
- 「多少信用点以上在商店删卡」「商店删卡价格」两个阈值
- 商店删卡：图钉 → 移除卡牌列表 → 兜底删基础牌/咒术牌
- 删除存档：按 TB 阈值保留高价值存档，同排多战员时只认垃圾桶正左侧固定带

### 事件与赛季
- 事件选项：拉黑词条按收益上下文判断，优先刷存档主战员选项
- 赛季卡厄思「再次观测」/零式系统：校验存储数据 pt + 拉黑词条
- 创伤中心：仅优质档且为目标主战员用旅行券咨询
- 不毕业不换图：最终 Boss 前校验三个装备位是否达到优先级第 1 位

### 其他
- 卡组构筑码：按码覆盖列表，一号位手动选择的卡保持第一优先级
- 单局状态快照（`configs/chaos_run_state.json`），重启后可恢复进度
- 塞内图斯刷装备：战斗截图模板识别 + 掉落名严格匹配
- 本地图标库自动补全：识别失败的图标存入 `missing_icons/`，启动时并入图库

## 编译发布

推送 `v*` tag 自动触发 GitHub Actions，产出安装包并挂到 Release。

```bash
git tag v1.4.4-custom.1
git push origin v1.4.4-custom.1
```

产物（`pyappify_dist/`）：

| 文件 | 说明 |
|---|---|
| `ok-kes-win32-China-setup-<版本>.exe` | 离线安装包 |
| `ok-kes-win32-China-online-setup.exe` | 在线安装包（首次运行下载 Python 和依赖） |
| `ok-kes-win32-China-<版本>.zip` | 免安装便携包，解压后运行 `ok-kes.cmd` |

也可以在 Actions 页面手动触发（workflow_dispatch），只构建不发布，产物在 Artifacts 里下载。

### 开启自动更新

默认用 `use_git_url: false` 打包本地文件，产物**不能自动更新**。
需要自动更新时，编辑 `pyappify.yml` 取消 `git_url` 注释并填上你自己的公开仓库地址：

```yaml
profiles:
  - name: "China"
    git_url: "https://github.com/<你的用户名>/<你的仓库>.git"
```

之后每次推送新 tag，已安装的客户端就能拉取更新。

## 已知限制

- **卡组码导入不可用**：`deck_code_import.py` 依赖 `czn_deckcode/` 解码器，该目录在定制仓库的
  `.gitignore` 里，未随仓库发布。点击「导入游戏卡组码」会报错，其余功能不受影响。
  补上该模块即可恢复。
- **图标库为空**：`ok_tasks/assets/item_icons/` 同理未随仓库发布（体积大）。图标选择器能正常打开，
  但没有可选图标；识别失败的图标会存进 `missing_icons/`，下次启动自动并入。
- **示例任务测试可能失败**：定制版改动了 `ModifyListDialog` / `ModifyListItem` 的行为，
  `tests/TestMain.py` 里的断言可能对不上。构建流程里测试步骤不阻断打包。

## 分辨率适配

所有坐标、区域均为归一化（0~1），1920x1080 / 2560x1440 / 3840x2160 通用；模板匹配按分辨率换算缩放：

- 图钉模板：0.55~1.95 倍多尺度（覆盖 1080p 到 4K）
- 橙色圆形图钉：0.6~2.1 倍
- 塞内图斯：半分辨率基础缩放随屏宽换算（1080p 0.375、1440p 0.5、4K 0.75）
- 记忆页/场地图标模板：按 宽度/2560 换算

## 目录说明

- `ok/`：ok-script 框架（已内联，含 1.4.4 越南化 fork 的两处功能性修复）
- `ok_tasks/`：任务与核心逻辑（定制版）
- `ok_tasks/assets/images/`：识别模板
- `ok_tasks/assets/portraits/`：主战员立绘
- `ok/gui/tasks/`：配置界面控件（定制版）
- `src/`：应用入口与全局配置

## 致谢

- [ok-oldking/ok-script](https://github.com/ok-oldking/ok-script) — 底层框架
- [baoxin1100/ok-kes](https://github.com/baoxin1100/ok-kes) — 原项目（已下线）
- [hemosi/ok-kes-yyy](https://github.com/hemosi/ok-kes-yyy) — 1.4.4 基础版
- [2825121734/ok-kes-custom](https://github.com/2825121734/ok-kes-custom) — 定制优化

> 仅供个人学习与自动化研究使用。
