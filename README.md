# CHIP Ask · 政策问答版（独立仓库）

与 CHIP Daily 完全分离，建议新建 `chip-ask` 公共 GitHub 仓库。

## 部署
1. 新建 GitHub 仓库 `chip-ask`（Public）。
2. 上传 `index.html` 和本文件到仓库根目录。
3. Settings > Pages > Deploy from a branch > main / (root) > Save。
4. 预计网址：`https://fengqing-lainey.github.io/chip-ask/`（以GitHub Pages实际显示为准）。

## V0.1 能力与限制
- 网页顶端支持政策原始网址和政策原文输入；**仅填网址不会自动抓取**。
- 用户粘贴政策原文后，本地规则提取日期线索、条款摘录、关键词、核实清单，并生成简短播报稿；不是AI全文解读。
- 浏览器可以朗读，但不是云健MP3。
- 用户粘贴的内容不发送到服务器，不存入GitHub。

## 下一阶段接口设计
- `POST /api/analyze`：提交URL或政策原文，需要单独部署安全后端、访问控制及URL安全校验。
- AI分析模板：事实、变化、实施范围、市场准入影响、产品关联、待核实事项。
- 将审核后的播报稿交给云健TTS，生成每篇独立MP3和静态分享页。
- 政策来源网址可能存在403/412、动态加载、版权及访问限制；必须提供粘贴原文兜底。

安全提醒：不要在公开GitHub仓库中放API密钥、AZ内部策略或其他保密资料。若未来启用公开输入接口，应配置认证、限流、SSRF防护与滥用防护。
