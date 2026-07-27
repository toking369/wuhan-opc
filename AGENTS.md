# Repository Guidelines

本仓库为《AI 短视频分账实操 10 步法》(阿里巴巴商学院) 课程的素材与展示仓库。内容为中文。

## 项目结构

- `index.html`: 自包含的幻灯片页面(1280×720,CSS/JS 全部内联,无外部依赖)。
- `IMG_XXXX.jpg`: 课程原始截图(共 146 张),按拍摄顺序编号,直接放仓库根目录。
- `_ocr_all.txt`: 所有图片的 OCR 文本提取,按 `===== IMG_XXXX.jpg =====` 分段组织。
- `.codebuddy/`: Cloud Studio 预览配置;`integration/cloudStudio.json` 记录 `previewUrl`,`sandbox.json` 映射项目路径。

## 本地预览

无构建步骤,直接用浏览器打开 `index.html`:

```
start index.html        # Windows
open index.html          # macOS
xdg-open index.html      # Linux
```

需要 Node 服务或端口转发时,可使用 `.codebuddy/integration/cloudStudio.json` 中的 `previewUrl` 进行在线预览。

## 命名与编码规范

- 图片命名沿用相机默认 `IMG_XXXX.jpg`,不要重命名或加前缀。
- HTML 保持 `<meta charset="UTF-8">` 与 `lang="zh-CN"`,不要修改。
- 字体优先使用 `Noto Sans SC`(中文)与 `Rajdhani`(拉丁字符),已在 Google Fonts 中预连接。
- 幻灯片节点统一使用 `.slide`;入场动画用 `[data-a]` 与自定义属性 `--i` 控制延时。

## 内容更新流程

1. 新增或替换截图,直接放至仓库根目录。
2. 在 `_ocr_all.txt` 末尾追加对应 `===== IMG_XXXX.jpg =====` 分段及 OCR 文本。
3. 编辑 `index.html`,在 `.slide` 结构中新增或调整对应章节。
4. 浏览器全屏预览,确认 1280×720 比例与动画正常。

## 提交与 Pull Request

- 提交信息建议中文,前缀标注变更类型:`feat(slides):`、`fix(ocr):`、`docs:`、`chore:`。
- 一次提交聚焦一个章节或一类变更。
- PR 描述需说明影响的图片文件名(如 `IMG_3240.jpg`)与章节位置;UI 变更附前后对比截图。

## 安全与配置提示

- `cloudStudio.json` 中的 `previewUrl` 含临时会话信息,不要提交到公开分支。
- `expiredTime` 字段为时间戳,过期后需重新生成。
- OCR 文本由图片识别而来,可能含错别字,正式发布前需人工校对。
