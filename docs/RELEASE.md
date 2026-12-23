# 维护者发版流程

本仓库只保存发行文档与 Release 说明，源码在私有库。每次发版按以下顺序：

1. 在私有源码库完成改动、测试（`node tests/ledger.test.mjs`）、构建与打包。
2. 校验安装包：

   ```bash
   python -X utf8 <fangshi_plugin.py> verify "release/costnote·qi_qi233-<版本>.fsh"
   sha256sum "release/costnote·qi_qi233-<版本>.fsh"
   ```

3. 更新 `CHANGELOG.md`，新建 `release-notes/v<版本>.md`。
4. 在 GitHub 创建 Release：
   - Tag：`v<版本>`；
   - 标题：`随手记账 v<版本>（build <build>）`；
   - 说明：`release-notes/v<版本>.md`；
   - 附件：`.fsh` 安装包（`release-assets/` 已被 `.gitignore` 忽略，不要提交进 Git）。
5. 确认 Release 附件 SHA-256 与说明一致。
6. 如涉及数据结构变更，在 Release 说明里提醒用户先导出备份。
