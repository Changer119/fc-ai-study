# GitHub CLI (gh) 完整参考手册

GitHub CLI (gh) 是 GitHub 官方的命令行工具，可以在终端中完成几乎所有 GitHub 操作。

**当前版本：** 2.85.0

## 目录

- [安装与认证](#安装与认证)
- [命令结构总览](#命令结构总览)
- [配置](#配置)
- [仓库操作 (gh repo)](#仓库操作-gh-repo)
- [Issue 操作 (gh issue)](#issue-操作-gh-issue)
- [Pull Request 操作 (gh pr)](#pull-request-操作-gh-pr)
- [GitHub Actions](#github-actions)
- [Projects 操作 (gh project)](#projects-操作-gh-project)
- [Releases 操作 (gh release)](#releases-操作-gh-release)
- [Gist 操作 (gh gist)](#gist-操作-gh-gist)
- [Codespaces 操作 (gh codespace)](#codespaces-操作-gh-codespace)
- [搜索 (gh search)](#搜索-gh-search)
- [其他常用命令](#其他常用命令)
- [API 请求 (gh api)](#api-请求-gh-api)
- [输出格式化](#输出格式化)
- [常用工作流](#常用工作流)
- [全局参数](#全局参数)

---

## 安装与认证

### 安装

```bash
# macOS
brew install gh

# Linux (Debian/Ubuntu)
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update && sudo apt install gh

# Windows
winget install --id GitHub.cli

# 验证安装
gh --version
```

### 认证登录

```bash
# 交互式登录（默认 github.com）
gh auth login

# 基于浏览器的认证
gh auth login --web

# 使用 Token 登录
gh auth login --with-token < mytoken.txt

# 指定 GitHub Enterprise 主机
gh auth login --hostname enterprise.internal

# 指定 Git 协议
gh auth login --git-protocol ssh
```

### 认证管理

```bash
# 查看认证状态
gh auth status
gh auth status --show-token

# 切换账号
gh auth switch
gh auth switch --hostname github.com --user username

# 查看当前 Token
gh auth token

# 刷新认证范围
gh auth refresh --scopes write:org,read:public_key

# 配置 Git 凭据助手
gh auth setup-git

# 登出
gh auth logout --hostname github.com --user username
```

---

## 命令结构总览

```
gh
├── auth          # 认证管理
├── browse        # 在浏览器中打开
├── repo          # 仓库操作
├── issue         # Issue 操作
├── pr            # Pull Request 操作
├── project       # Projects 操作
├── release       # Release 操作
├── gist          # Gist 操作
├── codespace     # Codespaces 操作
├── run           # Actions 运行记录
├── workflow       # Actions 工作流
├── cache         # Actions 缓存
├── secret        # Actions 密钥
├── variable      # Actions 变量
├── search        # 搜索
├── label         # 标签管理
├── org           # 组织管理
├── api           # 通用 API 请求
├── alias         # 命令别名
├── config        # 配置管理
├── extension     # 扩展管理
├── ssh-key       # SSH 密钥
├── gpg-key       # GPG 密钥
├── ruleset       # 规则集
├── attestation   # 制品证明
├── status        # 状态总览
└── completion    # Shell 补全
```

---

## 配置

### 全局配置

```bash
# 查看所有配置
gh config list

# 获取/设置具体配置
gh config get editor
gh config set editor vim
gh config set git_protocol ssh
gh config set prompt disabled
gh config set pager "less -R"

# 清除缓存
gh config clear-cache
```

### 环境变量

| 变量 | 说明 |
|------|------|
| `GH_TOKEN` | GitHub Token（自动化场景） |
| `GH_HOST` | GitHub 主机名 |
| `GH_REPO` | 覆盖默认仓库 (owner/repo) |
| `GH_EDITOR` | 自定义编辑器 |
| `GH_PAGER` | 自定义分页器 |
| `GH_PROMPT_DISABLED` | 禁用交互提示 |
| `GH_ENTERPRISE_HOSTNAME` | 企业版主机名 |

---

## 仓库操作 (gh repo)

### 创建仓库

```bash
# 创建新仓库
gh repo create my-repo
gh repo create my-repo --public
gh repo create my-repo --private

# 带描述和配置
gh repo create my-repo \
  --description "项目描述" \
  --homepage https://example.com \
  --license mit \
  --gitignore python

# 在组织下创建
gh repo create org/my-repo

# 从当前目录创建（不克隆）
gh repo create my-repo --source=.

# 禁用特性
gh repo create my-repo --disable-issues --disable-wiki
```

### 克隆仓库

```bash
gh repo clone owner/repo
gh repo clone owner/repo my-directory
gh repo clone owner/repo --branch develop
```

### 查看与列表

```bash
# 列出仓库
gh repo list
gh repo list owner
gh repo list --public --limit 50
gh repo list --json name,visibility,owner

# 查看仓库详情
gh repo view
gh repo view owner/repo
gh repo view --json name,description,defaultBranchRef
gh repo view --web
```

### 编辑仓库

```bash
gh repo edit --description "新描述"
gh repo edit --homepage https://example.com
gh repo edit --visibility private
gh repo edit --default-branch main
gh repo edit --enable-issues
gh repo edit --disable-wiki

# 重命名
gh repo rename new-name

# 归档/取消归档
gh repo archive
gh repo unarchive
```

### Fork 与同步

```bash
# Fork 仓库
gh repo fork owner/repo
gh repo fork owner/repo --org org-name --clone

# 同步 Fork
gh repo sync
gh repo sync --branch feature --force
```

### 其他

```bash
# 设置默认仓库
gh repo set-default owner/repo
gh repo set-default --unset

# 删除仓库
gh repo delete owner/repo --yes

# Deploy Keys
gh repo deploy-key list
gh repo deploy-key add ~/.ssh/id_rsa.pub --title "服务器" --read-only
gh repo deploy-key delete 12345

# Autolinks
gh repo autolink list
gh repo autolink add --key-prefix JIRA- --url-template https://jira.example.com/browse/<num>
```

---

## Issue 操作 (gh issue)

### 创建 Issue

```bash
# 交互式创建
gh issue create

# 指定标题和正文
gh issue create --title "Bug: 登录失败" --body "复现步骤..."

# 从文件读取正文
gh issue create --body-file issue.md

# 添加标签、指派人
gh issue create --title "修复 Bug" --labels bug,urgent --assignee user1,user2

# 在指定仓库创建
gh issue create --repo owner/repo --title "标题"
```

### 列表与查看

```bash
# 列出 Issue
gh issue list
gh issue list --state all
gh issue list --state closed
gh issue list --assignee @me
gh issue list --labels bug,enhancement
gh issue list --milestone "v1.0"
gh issue list --search "is:open label:bug"
gh issue list --json number,title,state,author

# 查看详情
gh issue view 123
gh issue view 123 --comments
gh issue view 123 --web
gh issue view 123 --json title,body,state,labels

# 状态总览
gh issue status
```

### 编辑与管理

```bash
# 编辑
gh issue edit 123 --title "新标题"
gh issue edit 123 --body "新描述"
gh issue edit 123 --add-label bug --remove-label stale
gh issue edit 123 --add-assignee user1 --remove-assignee user2
gh issue edit 123 --milestone "v1.0"

# 关闭/重新打开
gh issue close 123 --comment "已在 PR #456 中修复"
gh issue reopen 123

# 评论
gh issue comment 123 --body "看起来不错！"

# 置顶/取消置顶
gh issue pin 123
gh issue unpin 123

# 锁定/解锁
gh issue lock 123 --reason off-topic
gh issue unlock 123

# 转移到其他仓库
gh issue transfer 123 --repo owner/new-repo

# 删除
gh issue delete 123 --yes

# 从 Issue 创建开发分支
gh issue develop 123 --branch fix/issue-123
```

---

## Pull Request 操作 (gh pr)

### 创建 PR

```bash
# 交互式创建
gh pr create

# 带标题和正文
gh pr create --title "功能: 新增功能" --body "本 PR 新增了..."

# 从文件读取正文
gh pr create --body-file .github/PULL_REQUEST_TEMPLATE.md

# 指定分支
gh pr create --base main --head feature-branch

# 创建 Draft PR
gh pr create --draft

# 添加审阅者、标签
gh pr create --reviewer user1,user2 --labels enhancement --assignee user1

# 关联 Issue
gh pr create --issue 123
```

### 列表与查看

```bash
# 列出 PR
gh pr list
gh pr list --state all
gh pr list --state merged
gh pr list --author @me
gh pr list --labels bug
gh pr list --search "is:open review:required"
gh pr list --json number,title,state,author,headRefName

# 查看详情
gh pr view 123
gh pr view 123 --comments
gh pr view 123 --web
gh pr view 123 --json title,body,state,commits,files

# 查看 Diff
gh pr diff 123
gh pr diff 123 --name-only

# 状态总览
gh pr status
```

### 检出与审阅

```bash
# 检出 PR 分支
gh pr checkout 123
gh pr checkout 123 --branch name-123

# 审阅
gh pr review 123 --approve --approve-body "LGTM!"
gh pr review 123 --request-changes --body "请修复这些问题"
gh pr review 123 --comment --body "一些想法..."

# 查看 CI 检查
gh pr checks 123
gh pr checks 123 --watch --interval 5
```

### 合并与管理

```bash
# 合并
gh pr merge 123 --merge        # 普通合并
gh pr merge 123 --squash       # Squash 合并
gh pr merge 123 --rebase       # Rebase 合并
gh pr merge 123 --delete-branch

# 关闭/重新打开
gh pr close 123 --comment "关闭原因..."
gh pr reopen 123

# 编辑
gh pr edit 123 --title "新标题"
gh pr edit 123 --add-label bug --remove-label stale
gh pr edit 123 --add-reviewer user1 --remove-reviewer user2

# 标记为可审阅
gh pr ready 123

# 更新分支（同步 base 分支最新代码）
gh pr update-branch 123

# 评论
gh pr comment 123 --body "看起来不错！"

# 锁定/解锁
gh pr lock 123 --reason off-topic
gh pr unlock 123

# 回退已合并的 PR
gh pr revert 123 --branch revert-pr-123
```

---

## GitHub Actions

### 工作流运行 (gh run)

```bash
# 列出运行记录
gh run list
gh run list --workflow "ci.yml" --branch main --limit 20

# 查看运行详情
gh run view 123456789
gh run view 123456789 --log
gh run view 123456789 --job 987654321
gh run view 123456789 --web

# 实时监控
gh run watch 123456789 --interval 5

# 重新运行
gh run rerun 123456789
gh run rerun 123456789 --job 987654321

# 取消/删除
gh run cancel 123456789
gh run delete 123456789

# 下载产物
gh run download 123456789
gh run download 123456789 --name build --dir ./artifacts
```

### 工作流管理 (gh workflow)

```bash
# 列出工作流
gh workflow list

# 查看工作流
gh workflow view ci.yml
gh workflow view ci.yml --yaml

# 启用/禁用
gh workflow enable ci.yml
gh workflow disable ci.yml

# 手动触发
gh workflow run ci.yml
gh workflow run ci.yml --raw-field version="1.0.0" environment="production"
gh workflow run ci.yml --ref develop
```

### 缓存 (gh cache)

```bash
gh cache list
gh cache list --branch main --limit 50
gh cache delete 123456789
gh cache delete --all
```

### 密钥 (gh secret)

```bash
gh secret list
gh secret set MY_SECRET                    # 交互输入
echo "$MY_SECRET" | gh secret set MY_SECRET  # 管道输入
gh secret set MY_SECRET --env production    # 指定环境
gh secret set MY_SECRET --org orgname       # 组织级别
gh secret delete MY_SECRET
```

### 变量 (gh variable)

```bash
gh variable list
gh variable set MY_VAR "some-value"
gh variable set MY_VAR "value" --env production
gh variable get MY_VAR
gh variable delete MY_VAR
```

---

## Projects 操作 (gh project)

```bash
# 列出/查看项目
gh project list
gh project list --owner owner
gh project view 123
gh project view 123 --web

# 创建/编辑/删除
gh project create --title "我的项目"
gh project create --title "项目" --org orgname --readme "描述"
gh project edit 123 --title "新标题"
gh project delete 123
gh project close 123

# 字段管理
gh project field-list 123
gh project field-create 123 --title "状态" --datatype single_select
gh project field-delete 123 --id 456

# 项目条目
gh project item-list 123
gh project item-create 123 --title "新条目"
gh project item-add 123 --owner-owner --repo repo --issue 456
gh project item-edit 123 --id 456 --title "更新标题"
gh project item-delete 123 --id 456
gh project item-archive 123 --id 456

# 复制/模板
gh project copy 123 --owner target-owner --title "副本"
gh project mark-template 123
```

---

## Releases 操作 (gh release)

```bash
# 列出/查看
gh release list
gh release view          # 最新 Release
gh release view v1.0.0
gh release view v1.0.0 --web

# 创建
gh release create v1.0.0 --notes "发布说明"
gh release create v1.0.0 --notes-file notes.md
gh release create v1.0.0 --target main --title "版本 1.0.0"
gh release create v1.0.0 --draft       # 草稿
gh release create v1.0.0 --prerelease  # 预发布

# 上传产物
gh release upload v1.0.0 ./file.tar.gz
gh release upload v1.0.0 ./file1.tar.gz ./file2.tar.gz

# 下载产物
gh release download v1.0.0
gh release download v1.0.0 --pattern "*.tar.gz" --dir ./downloads
gh release download v1.0.0 --archive zip

# 编辑/删除
gh release edit v1.0.0 --notes "更新说明"
gh release delete v1.0.0 --yes
gh release delete-asset v1.0.0 file.tar.gz

# 验证签名
gh release verify v1.0.0
```

---

## Gist 操作 (gh gist)

```bash
# 列出
gh gist list
gh gist list --public --limit 20

# 创建
gh gist create script.py
gh gist create script.py --desc "我的脚本" --public
gh gist create file1.py file2.py    # 多文件
echo "print('hello')" | gh gist create  # 从 stdin

# 查看/编辑/删除
gh gist view abc123
gh gist view abc123 --files
gh gist edit abc123
gh gist delete abc123

# 重命名文件
gh gist rename abc123 --filename old.py new.py

# 克隆
gh gist clone abc123
```

---

## Codespaces 操作 (gh codespace)

```bash
# 列出/创建
gh codespace list
gh codespace create --repo owner/repo --branch develop --machine premiumLinux

# 连接
gh codespace ssh
gh codespace code          # 在浏览器中打开
gh codespace code --codec  # 在 VS Code 中打开
gh codespace jupyter       # Jupyter 支持

# 管理
gh codespace stop
gh codespace delete
gh codespace rebuild
gh codespace edit --machine standardLinux

# 文件复制
gh codespace cp file.txt :/workspaces/file.txt    # 上传
gh codespace cp :/workspaces/file.txt ./file.txt  # 下载

# 日志/端口
gh codespace logs
gh codespace ports
```

---

## 搜索 (gh search)

```bash
# 搜索代码
gh search code "TODO"
gh search code "TODO" --repo owner/repo
gh search code "import" --extension py

# 搜索 Commit
gh search commits "fix bug"

# 搜索 Issue
gh search issues "label:bug state:open"

# 搜索 PR
gh search prs "is:open review:required"

# 搜索仓库
gh search repos "stars:>1000 language:python"
gh search repos "topic:api" --limit 50 --order desc --sort stars

# JSON 输出
gh search repos "stars:>100" --json name,description,stargazers

# 在浏览器中搜索
gh search prs "is:open" --web
```

---

## 其他常用命令

### 浏览器打开 (gh browse)

```bash
gh browse                 # 打开仓库首页
gh browse script/         # 打开指定路径
gh browse main.go:312     # 打开指定文件行
gh browse 123             # 打开 Issue 或 PR
gh browse --branch bug-fix
gh browse --actions       # Actions 页
gh browse --projects      # Projects 页
gh browse --releases      # Releases 页
gh browse --settings      # 设置页
gh browse --no-browser    # 仅打印 URL
```

### 标签管理 (gh label)

```bash
gh label list
gh label create bug --color "d73a4a" --description "Bug 报告"
gh label edit bug --name "bug-report" --color "ff0000"
gh label delete bug
gh label clone owner/repo  # 从其他仓库克隆标签
```

### 组织 (gh org)

```bash
gh org list
gh org list --user username
gh org view orgname
```

### SSH / GPG 密钥

```bash
# SSH 密钥
gh ssh-key list
gh ssh-key add ~/.ssh/id_ed25519.pub --title "我的笔记本"
gh ssh-key delete 12345

# GPG 密钥
gh gpg-key list
gh gpg-key add key.pub
gh gpg-key delete 12345
```

### 别名 (gh alias)

```bash
gh alias list
gh alias set prview 'pr view --web'
gh alias set co 'pr checkout' --shell
gh alias delete prview
```

### 扩展 (gh extension)

```bash
gh extension list
gh extension search github
gh extension install owner/extension-repo
gh extension upgrade extension-name
gh extension remove extension-name
gh extension browse
```

### 状态总览

```bash
gh status
```

---

## API 请求 (gh api)

```bash
# GET 请求
gh api /user
gh api /repos/owner/repo

# POST 请求
gh api --method POST /repos/owner/repo/issues \
  --field title="Issue 标题" \
  --field body="Issue 正文"

# 带头部
gh api /user --header "Accept: application/vnd.github.v3+json"

# 分页
gh api /user/repos --paginate

# jq 查询
gh api /user --jq '.login'
gh api /repos/owner/repo --jq '.stargazers_count'

# GraphQL 查询
gh api graphql -f query='
{
  viewer {
    login
    repositories(first: 5) {
      nodes { name }
    }
  }
}'

# 其他选项
gh api /user --raw       # 原始输出
gh api /user --include   # 包含响应头
gh api /user --silent    # 静默模式
gh api --input request.json  # 从文件读取请求体
```

---

## 输出格式化

### JSON 输出

```bash
# 基本 JSON
gh repo view --json name,description

# jq 过滤
gh repo view --json owner,name --jq '.owner.login + "/" + .name'
gh pr list --json number,title --jq '.[] | select(.number > 100)'
gh issue list --json number,title,labels \
  --jq '.[] | {number, title: .title, tags: [.labels[].name]}'
```

### 模板输出

```bash
gh repo view --template '{{.name}}: {{.description}}'
gh pr view 123 --template 'Title: {{.title}}
Author: {{.author.login}}
State: {{.state}}'
```

---

## 常用工作流

### 从 Issue 创建 PR

```bash
gh issue develop 123 --branch feature/issue-123
# 修改代码、提交、推送
git add . && git commit -m "Fix issue #123" && git push
gh pr create --title "Fix #123" --body "Closes #123"
```

### 批量操作

```bash
# 关闭所有 stale Issue
gh issue list --search "label:stale" --json number --jq '.[].number' | \
  xargs -I {} gh issue close {} --comment "关闭过时 Issue"

# 批量添加标签
gh pr list --search "review:required" --json number --jq '.[].number' | \
  xargs -I {} gh pr edit {} --add-label needs-review
```

### 仓库初始化工作流

```bash
gh repo create my-project --public \
  --description "项目描述" --clone --gitignore python --license mit
cd my-project
git checkout -b develop && git push -u origin develop
gh label create bug --color "d73a4a" --description "Bug 报告"
gh label create enhancement --color "a2eeef" --description "功能请求"
```

### CI/CD 工作流

```bash
# 触发工作流并监控
gh workflow run ci.yml --ref main
gh run watch "$RUN_ID"
gh run download "$RUN_ID" --dir ./artifacts
```

### Fork 同步工作流

```bash
gh repo fork original/repo --clone
cd repo
gh repo sync
```

---

## 全局参数

| 参数 | 说明 |
|------|------|
| `--help` / `-h` | 显示帮助 |
| `--version` | 显示版本 |
| `--repo [HOST/]OWNER/REPO` | 指定仓库 |
| `--hostname HOST` | 指定主机名 |
| `--jq EXPRESSION` | jq 过滤 JSON |
| `--json FIELDS` | JSON 输出指定字段 |
| `--template STRING` | Go 模板格式化 |
| `--web` | 在浏览器中打开 |
| `--paginate` | 分页获取全部结果 |
| `--verbose` | 详细输出 |
| `--debug` | 调试输出 |

---

## 参考链接

- 官方手册：https://cli.github.com/manual/
- GitHub 文档：https://docs.github.com/en/github-cli
- REST API：https://docs.github.com/en/rest
- GraphQL API：https://docs.github.com/en/graphql
