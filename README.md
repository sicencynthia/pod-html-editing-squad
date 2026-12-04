# POD | HTML编辑 作战小组

欢迎来到我们的协作仓库！这里用于存放和管理小组的 HTML 交付件与相关代码。

## 成员加入方式

1. 确认你已收到 GitHub 的邀请邮件（或通知）
2. 登录 GitHub 后访问 <https://github.com/sicencynthia/pod-html-editing-squad/invitations> 接受邀请
3. 接受后即可直接查看和修改仓库内容

## 如何上传和修改文件

### 方式一：网页直接操作（推荐不熟 Git 的同学）

1. 打开仓库主页：<https://github.com/sicencynthia/pod-html-editing-squad>
2. 点击 **Add file → Upload files**，把文件拖进页面
3. 在下方填写一句改动说明（例如「添加首页初版」）
4. 点击 **Commit changes** 完成提交

修改已有文件：点开文件 → 右上角铅笔图标 ✏️ → 编辑 → **Commit changes** 保存。

### 方式二：本地 Git 操作

```bash
git clone https://github.com/sicencynthia/pod-html-editing-squad.git
cd pod-html-editing-squad
# 放入或修改文件后：
git add .
git commit -m "说明这次改了什么"
git push
```

## 协作约定

- **各改各的页面**：每人负责自己的模块，尽量避免同时改同一个文件
- **改动前先同步**：用 Git 的同学先 `git pull` 再开始改
- **提交说明写清楚**：例如「修复导航栏在手机端的错位」，方便大家追溯
- **重要改动走 Pull Request**：在仓库的 Pull requests 页面发起，让其他人确认后再合并

## 有问题找谁

在仓库的 **Issues** 页面提问题，或直接联系仓库管理员 @sicencynthia。
