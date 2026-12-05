# Changelog

## v1.1.1 — 2026-12-05

### Docs
- 加 `LICENSE`：CC BY 4.0（`ISO與範本.md` 的評分表項目屬原單位，不在授權範圍內，README 有寫）。
- 加 GitHub Actions `secret-scan.yml`：每次 push／PR 用 gitleaks 掃有沒有誤放密碼、金鑰。
- `README.md`：安裝步驟移到前面，前面加「需要什麼、要不要錢」；新增「限制」「授權」「Support 支持」段。
  程式與家教內容沒有改。

## v1.1.0 — 2026-11-17

- `check_citations.py` 新增「查文獻」：每一筆參考文獻用 DOI／PMID／篇名查 doi.org、CrossRef、PubMed，
  一筆一行回報【相符】【不符】（列出篇名、第一作者、年份、期刊哪裡不同）【找不到】【沒查】。
  只用 Python 標準函式庫；連不上網時照樣完成「對引用」，並提醒改用瀏覽器查。`--offline` 只對引用、`--abstracts` 加印摘要。
- 修正：中文敘述式引用（例「國內黃等（2024）」）會被誤抓成作者「國內黃」。
- `SKILL.md`、`規則.md`、`README.md`、`怎麼裝起來.md` 同步說明程式查什麼、不查什麼（不判斷內文結論有沒有被原文支持）。
- 測試 7 → 23 個（網路部分用假回應）。

## v1.0.0 — 2026-10-27

- 第一版：照花蓮慈濟護理部評分表帶新人寫讀書報告、實證報告、Grand round（Claude 技能／ChatGPT 專案）。
