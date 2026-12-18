# Music Graph Data

獨立的公開歌曲清單。此倉庫只存資料，不包含網站程式、音檔或憑證。

[歌曲 JSON](data/songs.json) · [JSON Schema](schema/songs.schema.json) · [固定 Raw URL](https://raw.githubusercontent.com/ollielu/music-graph-data/main/data/songs.json)

## 讀取

使用 main 分支。保留分支名稱與路徑，讓同一網址讀到後續版本。初始清單只有虛構測試歌曲，故正式清單應為空。

```js
const response = await fetch("https://raw.githubusercontent.com/ollielu/music-graph-data/main/data/songs.json")
if (!response.ok) throw new Error("歌曲清單讀取失敗")
const feed = await response.json()
if (feed.schema_version !== 1 || !Array.isArray(feed.songs)) throw new Error("格式錯誤")
const published = feed.songs.filter(s => s.is_test === false && s.status === "published")
```

## 歌曲格式

根物件包含 schema_version（整數 1）與 songs（陣列）。每首歌保留所有欄位。

| 欄位 | 填寫規則 |
| --- | --- |
| id | 穩定且唯一的小寫識別碼。測試資料以 test- 開頭，正式資料建議使用小寫 UUID |
| song_title、artist | 必填歌名、演出者 |
| album、version | 專輯、錄音版本，未知填 null |
| genre | 曲風字串陣列，未知填 [] |
| spotify_track_id、spotify_url | 同一首歌的 ID 與 https://open.spotify.com/track/ 加上 ID。未核對時兩欄都填 null |
| threads_url | 可公開的原始貼文網址，移除查詢參數。未知填 null |
| recommendation | 自行撰寫的簡短摘要或 null，不複製貼文全文 |
| discovered_at | 含時區的 ISO 8601 時間。測試資料使用示意時間 |
| status、is_test | 測試用 test 和 true。實際資料用 pending、published 或 rejected 和 false |

**公開範圍**　所有狀態及提交歷史都可公開讀取。pending 僅控制前端顯示。私人審核內容留在倉庫外。

## Muse 設定與寫入流程

若 Muse 提供 GitHub App，安裝時只選 ollielu/music-graph-data。確認 Contents 讀寫與必要的 Metadata 唯讀即可，不授予網站倉庫權限。若僅支援權杖，請在 GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens 選擇短效期限、Only select repositories、此倉庫及 Contents 讀寫。只放進 Muse 專用的安全憑證欄位。若不支援安全儲存，先手動匯入。

Contents 寫入權限涵蓋此倉庫的其他一般檔案。以下路徑限制是任務規則，並非 GitHub 檔案層級權限。

- 先讀取 main 的 data/songs.json 及檔案 SHA。僅更新此檔案，保留舊資料、識別碼及審核狀態。
- 依 Spotify Track ID 去重。缺 ID 時以歌名、藝人、版本與專輯尋找疑似重複，遇到不明版本請人工確認。新歌預設 pending、is_test 為 false。
- 用 JSON Schema 驗證，再檢查 id 唯一、Spotify URL 最後一段與 ID 相符。無新增、驗證或讀取失敗時不提交。
- 使用原 SHA 更新檔案。衝突時重讀並重新合併，禁止強制覆寫。不得寫入密鑰、私人連結或完整貼文。
- 首次測試先只讀，再加一筆虛構 test 記錄，重跑確認無重複。排程能否自行寫入依 Muse 實際授權測試為準。

[GitHub Contents API](https://docs.github.com/en/rest/repos/contents) · [權杖管理](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
