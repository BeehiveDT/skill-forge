# agri-build-note

一個比較 **上一次版本 bump 到這一次 bump** 之間所有變更的 Claude Code Skill，產生 Keep a Changelog 風格的 Markdown 變更紀錄並直接寫入 `CHANGELOG.md`（若不存在則自動建立）。

適用於在 Laravel 專案中使用 [`ninthday/version`](https://packagist.org/packages/ninthday/version) 管理版本（`config/version.yaml`）的情境，也支援其他常見版本檔格式。

> 這份 README 是給人看的說明文件，Skill 執行時不會載入它；實際規則以同資料夾的 `SKILL.md` 為準。

---

## 安裝

```bash
npx -y skills@latest add BeehiveDT/skill-forge -g -a codex -s agri-build-note
```

---

## 這個 Skill 做什麼

- 讀取版本檔，取得目前版本 `V_current`。
- 往回追出「版本值上一次不同」的那個 commit，作為錨點 `A`。
- 列出 `A..HEAD` 之間的所有 commit，歸類整理成版本變更區塊。
- 直接將該版本區塊寫入 `CHANGELOG.md` 的第一個 `# ` 大標題之後（檔案不存在時自動建立），並在對話中回報路徑、版本號與寫入內容。

## 這個 Skill 不做什麼

- **不需要 git tag**。它的錨點是版本檔，不是 tag。你可以完全不打 tag。
- 不會修改版本檔、不會幫你 bump 版本。
- 範圍內無變更時不會建立或修改 `CHANGELOG.md`；遇到既有相同版本號時也會先停下來詢問，不會直接覆寫。
- 不是對外的 release notes 產生器——它**保留**內部變更（見下方分類說明）。

---

## 錨點機制（最重要的觀念）

**錨點 = 版本檔中語意版本上次改變的那個 commit。**

```
                   錨點 A                              HEAD
                     │                                  │
  ──o───o───o───────[o]───o───o───o───o───o───o───o────[o]──
                  v1.3.2                              v1.3.3
                  bump 進版本檔                    (剛 bump 完，工作目錄)
                     └───────────  比較範圍  ───────────┘
```

輸出的標題就會是 ``## `v1.3.3` (2026-08-09)``，底下列出這段區間的變更。

### ⚠️ 執行時機（唯一容易踩雷的地方）

**要在「這輪程式碼都已 commit，且版本檔已經改成新版本」之後執行。** 僅版本檔本身的 bump 可以留在工作目錄未 commit；其餘未 commit 的程式碼變更不會納入統計（因為範圍只統計到 `HEAD`）。

若你在**改版本號之前**就跑，`V_current` 還是舊值，錨點會往前多抓一格，範圍就會涵蓋到上上次 bump。

---

## 版本檔支援

依下列層級順序自動偵測第一個存在且含版本值的檔案：

| 順序 | 檔案 | 取值方式 |
| --- | --- | --- |
| 1 | `config/version.yaml` / `.yml` | `ninthday/version` 格式，見下方（Laravel 專案預設） |
| 2 | `pyproject.toml` | `[project].version` 或 `[tool.poetry].version` |
| 3 | `package.json` | `.version` |
| 4 | `Cargo.toml` | `[package].version` |
| 5 | `SEMVERSION` / `VERSION` / `version.txt` | 整個檔案內容（shell script 專案使用 `SEMVERSION`，如 `1.3.2`） |

跨層級同時存在多個版本檔（例如 Laravel + Vue 專案同時有 `config/version.yaml` 與 `package.json`）時，會自動依上表優先序取較高層級者。僅當都找不到、或**同一層級**多個檔案（例如 `config/version.yaml` 與 `.yml`，或 `SEMVERSION`、`VERSION` 與 `version.txt`）並存且版本不一致時，Skill 才會停下來問你以哪個為準。你也可以在提問時直接指定檔案。

> **注意**：Laravel 專案的 `composer.json` 通常**沒有** `version` 欄位，所以不在偵測清單中。

### `ninthday/version` 版本組裝規則

以這個檔案為例：

```yaml
current:
  label: v
  major: 1
  minor: 3
  patch: 3
```

版本值只由 `current` 區塊組成 `{label}{major}.{minor}.{patch}`，並會自動去掉前導 `v`/`V` 正規化為 `V_current`（例如 `label: v` + `1.3.3` → **`1.3.3`**）。輸出標題固定補上單一 `v` 前綴（`## \`v1.3.3\``），避免出現 `vv1.3.3`。

**其他欄位一律忽略**，包含 `build.number`、`build.git-local`、`cache`、`format` 等。這點很關鍵：`build` 區塊會在一般建置時變動，如果比對整個檔案就會一直誤判成 bump；只比語意版本才不會。

---

## 使用流程

1. 這一輪要納入的 commit 都已進入分支。
2. 修改 `config/version.yaml` 的 `current`，bump 到新版本（例如 `1.3.2` → `1.3.3`）。
3. **執行 Skill**（版本檔已改，commit 與否皆可），Skill 會直接寫入 `CHANGELOG.md` 並在對話中回報結果與寫入內容。

### 觸發方式

此 Skill 設定了 `disable-model-invocation: true`，不會依對話內容自動觸發，需由使用者手動呼叫（例如輸入 `/agri-build-note`）。需要時可在呼叫時一併附上說明：

- 指定輸出語言：`/agri-build-note 用繁體中文輸出`
- 指定版本檔：`/agri-build-note 使用 package.json`
- 保留瑣碎變更：`/agri-build-note 保留 lockfile 與格式化變更`

---

## 輸出格式

- 直接寫入 `CHANGELOG.md`（若無重複版本號），完成後在對話中回報建立或更新的檔案路徑、版本號，並以一段 fenced Markdown code block 附上剛寫入的內容。
- 開頭是版本與日期標題 ``## `v<V_current>` (<YYYY-MM-DD>)``（保證只有單一 `v` 前綴），日期為執行當日的 ISO 8601 日曆日期。
- 只包含**非空**的分類，顯示順序固定為 `Added → Changed → Deprecated → Removed → Fixed → Security → Internal`。
- breaking change 放進最相關的分類，bullet 前綴 `**Breaking:**`，不另開分類。

範例：

```markdown
## `v1.3.3` (2026-08-09)

### Added

- 匯出報表新增 CSV 格式

### Fixed

- 修正登入頁在 Safari 無法送出的問題

### Internal

- 將感測器讀值邏輯抽成獨立 service
```

### 寫入 `CHANGELOG.md` 規則

- 預設寫入 repo 根目錄的 `CHANGELOG.md`（除非使用者另行指定路徑）。
- `<Repo-name>` 來源：優先由 `git remote get-url origin` 解析 repo 名稱（去掉網址前綴與 `.git`，保留原大小寫）；若無 `origin` remote，退回使用 git 根目錄名稱。
- **檔案不存在**：自動建立 `CHANGELOG.md`，開頭為 `# <Repo-name> Changelog`，空一行後填入新版本區塊。
- **檔案已存在**：
  - 先檢查是否已有相同版本號（`v<V_current>`）的 `## ` 區塊；若有，停下來詢問使用者要取代該版本區塊或中止。
  - 嚴格插入在第一個 `# ` 大標題之後（前後以空行分隔）。
  - 若既有檔案沒有任何 `# ` 大標題，先在檔案最上方補上 `# <Repo-name> Changelog`，空一行後填入新版本區塊，其後保留原有內容。

### 分類與內部變更

前六個分類沿用 [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/)。第七個 `Internal` 是本 Skill 為「內部 bump 比較」新增的，**不屬於** Keep a Changelog 規範，用來收重構、工具、依賴、CI 等沒有外部行為改變的項目。當安全修補同時符合 `Fixed` 與 `Security` 時，分類上以 `Security` 優先（輸出順序仍維持 `Fixed` 在 `Security` 之前）。

因為這是內部比較而非對外發布，Skill **會保留**內部變更——這通常正是你 review 時想看到的。以下項目會自動略過：僅異動版本檔或 `CHANGELOG.md` 的純 bump commit、在同一區間內已被 revert 且無淨變更的項目，以及真正瑣碎的雜訊（純空白／格式化、只動 lockfile；若希望保留雜訊，執行時直接說明即可）。若排除後剩餘 0 筆有效變更，會直接走空區間輸出。

### 語言規則

輸出語言依以下優先序決定：

1. 使用者明確指定的語言。
2. 否則，比照現有 `CHANGELOG.md` 的語言。
3. 否則，預設英文。

**分類標題與 `**Breaking:**` 標記永遠保持英文**，即使 bullet 被翻譯成其他語言也一樣；bullet 描述與空區間提示訊息皆跟隨上述輸出語言規則。

---

## 邊界情況

| 情況 | Skill 的行為 |
| --- | --- |
| **改版本號之前就執行** | 錨點往前多抓一格，範圍會涵蓋到上上次 bump。請務必先改版本再跑。 |
| **有未 commit 的程式碼變更** | 範圍只統計到 `HEAD`，未 commit 的程式碼不會納入（僅版本檔可未 commit）。 |
| **已先 commit 純 bump 變更** | 僅動到版本檔或 `CHANGELOG.md` 的 commit 會自動略過；若混合實質程式變更則保留程式變更。 |
| **同區間內改動已被 revert** | 以 `git diff <A>..HEAD` 確認無淨變更後自動略過。 |
| **範圍內無 commit 或過濾後為空** | 不輸出 code block，且不建立也不修改 `CHANGELOG.md`；依輸出語言回傳單行純文字（英文範例：`No changes since the previous bump (v<V_current>).`），不會硬湊內容。 |
| **第一次記錄 bump（找不到更早的版本）** | 以完整歷史為範圍，省略首次 bump 額外提示語，標題仍使用 ``## `v<V_current>` (<YYYY-MM-DD>)``。 |
| **只有 `build.number` 變動** | 不算 bump，會被自動跳過，不影響錨點判斷。 |
| **版本檔異動未進 git 歷史** | 錨點靠 git 歷史尋找，若舊版本從未 commit 過就找不到錨點，會退回完整歷史。 |
| **多個版本檔並存** | 跨層級時自動採用優先序較高者；僅同層級並存且版本不一致時停下來詢問。 |
| **大型 diff** | 先看 `--stat`，必要時才讀特定檔案的完整 diff，避免灌爆 context。 |
| **`CHANGELOG.md` 不存在** | 自動建立，開頭為 `# <Repo-name> Changelog`，空一行接新版本區塊。 |
| **既有 `CHANGELOG.md` 沒有 `#` 大標題** | 先在最上方補上 `# <Repo-name> Changelog`，再插入新版本區塊並保留原有內容。 |
| **既有 `CHANGELOG.md` 在 `#` 後有前言文字** | 嚴格插入在第一個 `# ` 大標題正後方（前言之前）。 |
| **既有 `CHANGELOG.md` 已有相同版本號** | 停下來詢問使用者要取代既有版本區塊或中止，不會直接覆寫或重複插入。 |

---

## 關於 git tag（選配）

這個 Skill **不需要 tag** 就能運作，`ninthday/version` 的 build number 走 `git rev-parse HEAD` 也不靠 tag。因此打不打 tag 純粹看你其他需求（例如方便在 GitHub 上切換版本、或別處要用 `git describe`）。

若你決定要打，建議這樣分層：

- **正式發布** → annotated tag（`git tag -a v1.3.0 -m "Release 1.3.0"`）。
- **例行 bump** → lightweight tag（`git tag v1.3.3`）即可。

這樣分層的好處是：`git describe` 不帶 `--tags` 時**只認 annotated tag**，所以工具與建置流程仍只會看到真正的發布，例行 bump tag 不會干擾，需要時再用 `--tags` 撈出來。

大量 lightweight tag 不會讓 repo 變大（它只是一行 ref，會被打包進 `packed-refs`），主要代價是 tag 清單變吵、以及日後要清理時得逐一 `git push --delete`、協作者還需 `git fetch --prune-tags` 才會同步。

推送 tag 記得：`git push --follow-tags`（annotated）或 `git push origin <tag>`（單一 tag）。

---

## 關於名稱

`name` 目前是 `agri-build-note`。Skill 現在做的是「bump 間的變更比較」，與農業無關、也不是 build note。若要改成更貼切的名稱（例如 `bump-diff`），記得**資料夾名與 `name` 一併修改**，並注意這會改變它在 skill 清單中的顯示與叫用方式。
