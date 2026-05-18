# social-curator-hub — 乾淨選物誌 導流中轉頁

社群 bio／貼文連結不直接指向商品，而是先到本中轉頁：列當期推薦（以非自家好物為主體建立公信力），自家項目低調明標「（自家品牌）」、非唯一非主角，每個出站連結帶 UTM。

- **唯一真實來源**：內容由 [`social-curator-cc`](https://github.com/jinnit00/social-curator-cc) 的母艦條目長出並過 `compliance-lint` 後產出；本 repo 只放靜態頁，不自行創作未查證內容。
- **UTM 規則**：`utm_source`=來訪平台（fb/ig/threads/x，取不到則 direct）、`utm_medium`=social、`utm_campaign`=母艦 `UTM` 欄位。inbound utm 由頁面 JS 透傳到出站連結；href 亦內建預設 UTM，JS 關閉時仍帶。
- **v1 範圍**：只做點擊歸因（UTM）。銷售級漏斗為 Phase 2，本階段不實作。
- **初版說明**：連結目的地為佔位（`待查證來源更新/...`），於來源查證後更新；不杜撰商品數據／網址。

部署：GitHub Pages（main 分支根目錄）。規格見 social-curator-cc `導流/中轉頁規格.md`。
