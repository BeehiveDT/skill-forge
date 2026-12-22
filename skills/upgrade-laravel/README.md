# upgrade-laravel

將 Laravel 專案更新到目前主版本的最新版，或升級到下一個主版本。升級前會先檢查 PHP 和套件相容性，再同步官方專案範本的變更、更新 Composer 相依套件，並執行專案既有的檢查。

## 安裝

```bash
npx -y skills@latest add BeehiveDT/skill-forge -g -a codex -s upgrade-laravel
```

## 使用方式

以 Laravel 12 專案為例，更新到最新的 Laravel 12.x：

```text
/upgrade-laravel minor
```

升級到 13.x，並逐項核對官方升級指南：

```text
/upgrade-laravel 13
```

省略參數時，會先詢問要升級到哪個版本。一次只能升級一個主版本，不支援降版。

所有變更都會留在工作目錄，供你檢查後自行提交。
