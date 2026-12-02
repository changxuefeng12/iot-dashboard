# GitHub 上传操作清单

账号：`changxuefeng12`　｜　环境：Windows + Git Bash　｜　两个项目各做一遍

---

## 第 0 步：在 GitHub 建两个空仓库（网页操作，只需一次）

1. 打开 <https://github.com/new>
2. 按下面填：

| 本地项目 | 建议仓库名 | 建议可见性 |
|---|---|---|
| `D:\buddy\代码开发` | `iot-dashboard` | Public 或 Private 均可 |
| `D:\buddy\IOT-UNIHH` | `unihh-iot` | **建议 Private**（含生产 compose 配置） |

3. **不要**勾选 `Add a README file` / `Add .gitignore` / `Add a license`，保持完全空仓库
4. 建好后复制 HTTPS 地址，形如 `https://github.com/changxuefeng12/iot-dashboard.git`

---

## 第 1 步：上传 `代码开发`（已是 Git 仓库，最简单）

```bash
cd /d/buddy/代码开发

# 可选：把提交邮箱换成 GitHub 账号邮箱（当前仓库内是 changxuefeng@localhost）
git config --local user.email "你的GitHub邮箱@example.com"

git branch -M main
git remote add origin https://github.com/changxuefeng12/iot-dashboard.git
git remote -v
git push -u origin main
```

验证：刷新 GitHub 仓库页面，应看到两个 demo HTML 文件。

---

## 第 2 步：上传 `IOT-UNIHH`（还不是 Git 仓库）

### 2.1 先补 `.gitignore`（关键，别把敏感文件传上去）

在 `D:\buddy\IOT-UNIHH\.gitignore` 末尾追加：

```
.env
.workbuddy/
.trae/
.screenshots/
demos/
```

> `target/`、`node_modules/`、`*.log` 现有规则里已忽略。`.env.prod.example` 是模板，保留上传没问题。

### 2.2 看看有没有超大文件

```bash
cd /d/buddy/IOT-UNIHH
du -sh * .[!.]* 2>/dev/null | sort -h | tail -12
```

如果某个目录超过 100 MB，先确认是否真需要上传。

### 2.3 初始化并推送

```bash
cd /d/buddy/IOT-UNIHH
git init
git config --local user.name "常学丰"
git config --local user.email "changxuefeng12@users.noreply.github.com"

git add .
git status
git commit -m "initial commit: UNIHH-IOT 平台导入"
git branch -M main
git remote add origin https://github.com/changxuefeng12/unihh-iot.git
git push -u origin main
```

`git status` 那一步扫一眼，确认列表里没有 `.env`、`node_modules`、`target`。

---

## 以后每次改完代码（三连）

```bash
git add .
git commit -m "这次改了什么"
git push
```

---

## 认证提示（本机没装 gh 命令行）

- push 时若弹出浏览器登录窗口，直接用 GitHub 账号登录即可
- 若命令行要求输入密码/token：密码栏要填 **Personal Access Token**，不是账号密码
  - 生成路径：GitHub → Settings → Developer settings → Personal access tokens → 勾选 `repo` 权限
- 本机 GitHub 连接已通，也可以直接让我建仓库并推送，省掉手工操作

---

## 常见报错速查

| 报错 | 处理 |
|---|---|
| `remote origin already exists` | `git remote set-url origin 新URL` |
| `failed to push some refs` / `non-fast-forward` | 先 `git pull --rebase origin main`，再 `git push` |
| `Author identity unknown` | 补 `git config --local user.name/user.email` |
| 认证失败反复弹窗 | 换 Personal Access Token，或用 `git credential reject` 清掉旧凭据 |
