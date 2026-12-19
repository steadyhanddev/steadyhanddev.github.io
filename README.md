# Steady Hand Dev — Legal Pages

隐私政策与使用条款的公开页面（GitHub Pages 托管）。

站点根域名：`https://steadyhanddev.github.io/`

## 页面清单

| 文件 | 公开 URL | 用途 |
|---|---|---|
| `index.html` | https://steadyhanddev.github.io/ | 导航首页 |
| `tattoo-privacy.html` | https://steadyhanddev.github.io/tattoo-privacy.html | HanziTattoo 隐私政策 |
| `tattoo-terms.html` | https://steadyhanddev.github.io/tattoo-terms.html | HanziTattoo 使用条款 |
| `hanzitattoo-privacy.html` / `hanzitattoo-terms.html` | （旧链接，自动转发到上面两个新页） | 兼容旧链接，防止 404 |
| `learncn-privacy.html` | https://steadyhanddev.github.io/learncn-privacy.html | RealChinese 隐私政策 |
| `learncn-terms.html` | https://steadyhanddev.github.io/learncn-terms.html | RealChinese 使用条款 |

`.nojekyll` 用于确保 GitHub Pages 不忽略以点开头的文件（保留即可，不用改）。

## 发布到 GitHub Pages（一次性）

仓库名必须是 `steadyhanddev.github.io`（组织 `steadyhanddev` 下），这样 Pages 才会用根域名而非带仓库路径。

```bash
cd steadyhanddev.github.io
git init
git add .
git commit -m "Add Steady Hand Dev legal pages"
git branch -M main
git remote add origin https://github.com/steadyhanddev/steadyhanddev.github.io.git
git push -u origin main
```

然后在 GitHub 仓库 Settings → Pages → Source 选 `main` 分支 `/ (root)`，保存。几分钟后以上 URL 生效。

## 应用内链接常量

HanziTattoo — `Assets/Scripts/AppConstants/AppConstants.cs`:

```
public const string PrivacyPolicyURL = "https://steadyhanddev.github.io/tattoo-privacy.html";
public const string TermsOfUseURL    = "https://steadyhanddev.github.io/tattoo-terms.html";
```

RealChinese — `Assets/Scripts/AppConstants/AppConstants.cs`:

```
public const string PrivacyPolicyURL = "https://steadyhanddev.github.io/learncn-privacy.html";
public const string TermsOfUseURL    = "https://steadyhanddev.github.io/learncn-terms.html";
```

> 若仓库或文件名改动，记得同步更新上面四个 URL，以及各自 README 里的页面清单。
