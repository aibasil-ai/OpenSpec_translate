# Github 工作流程

## 本地測試 CI

使用 [act](https://nektosact.com/) 本地測試 GitHub Actions 工作流程：

```bash
# 測試所有 PR 檢查
act pull_request

# 測試特定工作
act pull_request -j nix-flake-validate

# 乾跑查看將會執行的內容
act pull_request --dryrun
```

`.actrc` 檔案配置 act 使用適當的 Docker 映像。