藏书馆上架目录
================

本目录存放站长用仓颉 skill 蒸馏的藏书 HTML。

上架流程（由 AI 助手执行）：
1. 蒸馏好的 HTML 保存为 books/<文件名>.html（建议用书的拼音或英文短名，避免特殊字符）
2. 在 index.html 的 JS 区 BOOKS 数组中追加一条：
   { file: 'books/<文件名>.html', title: '书名', desc: '一句话简介', date: 'YYYY-MM' }
3. 调用发布工具重新发布（同域名出新版本）
