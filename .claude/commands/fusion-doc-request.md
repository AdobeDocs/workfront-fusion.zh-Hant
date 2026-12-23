---
name: fusion-doc-request
description: 處理來自的Fusion檔案請求 #fusion-documentation Slack template - update the relevant Fusion docs article(s) in this repo, then create a matching task in the Product Documentation Workfront project with the feature description and a formatted release note filled in on the custom form. Use when the user shares a Slack documentation-request thread/message for a Fusion feature, or says something like "please update and create a task" for one.
source-git-commit: fbb9fcd2a18859005b6fa6740f28da95647e2dc8
workflow-type: tm+mt
source-wordcount: '1992'
ht-degree: 0%
---

# Fusion檔案要求

這是命令(`.claude/commands/fusion-doc-request.md`)，不是技能。 當使用者指向時，請閱讀此檔案並直接關注它。

處理`#fusion-documentation` Slack頻道中張貼的循環「來自{person}的新檔案請求」模式：讀取請求、更新檔案，然後在用於先前每種此類請求的相同Workfront自訂表單上建立追蹤任務。

這是與`fusion-release-notes`技能不同的工作流程。 此技能可更新參考文章和建立Workfront任務；它不會在此存放庫中建立或更新每週Fusion版本注意事項頁面，即使請求顯示「需要公告：是」。 只有在使用者分別要求每週發行說明時，才使用`fusion-release-notes`。

## 步驟1：取得請求詳細資料

如果指定了Slack連結，請從URL剖析`channel_id`和`message_ts`，並擷取執行緒（`slack_get_thread_replies`或`slack_read_thread`，視所連線的Slack MCP工具而定 — 如果其中一個失敗，請嘗試兩者）。 保留對話串的永久連結/URL — 步驟4中需要它。

此環境中的Slack連線不穩定（權杖已過期，工作階段期間中斷連線）。 如果擷取失敗：
- 重試一次。
- 如果仍然失敗，請直接告訴使用者擷取失敗，並要求他們直接貼上請求內容。 不要猜測內容，也不要不假思索地放棄。

請求範本有下列欄位 — 擷取每個欄位：

* **功能標題**
* **說明**
* **要新增至檔案的點** *（有時顯示 — 要求者要涵蓋的特定區段/詳細資訊；視這些為必要，若有提供則為選用）*
* **預計發行日期**
* **需要宣告** *(是/否 — 僅供參考；請參閱上面的備註。 不要在此欄位上動作。)*

如果要求連結至具有完整規格的Confluence Wiki頁面，請先擷取該頁面(`get_wiki_content`)，然後再撰寫檔案。 請勿僅仰賴Slack摘要來取得技術細節（確切的欄位名稱、步驟、UI標籤），請在連結時從Wiki規格提取這些內容。

如果請求指出功能的運作方式與其他現有功能相同，或應像其他現有功能一樣記錄（例如「與Azure DevOps和SharePoint的應用程式API連線相同」），請閱讀分支上的這些同層級文章，並為這些文章建立新檔案的模型。 請勿前往Wiki索取此資訊；Wiki聯結器可能無法使用(401)。

如果請求改為連結到非Confluence次要來源（例如Experience League社群貼文、支援文章、AI產生的摘要）而不是權威規格，您可能會使用它來填入Slack文字缺少的技術細節，但將其視為低於Slack請求本身的信賴度。 當它與Slack文字衝突或新增時（相同按鈕/欄位的不同名稱，Slack中完全未提及的細節），請勿無訊息地選擇一個 — 使用Slack請求的措辭作為主要來源寫入檔案，並根據步驟3中的指南在HTML註解內標示差異（例如`<!-- BECKY CHECK ME: Slack calls this "Activate," but the linked community post calls it "Reactivate" - confirm against the live UI. -->`）。

## 步驟2：建立請求的分支

在接觸任何檔案之前，請為此請求建立新的Git分支並將其簽出。 從目前的預設分支(`main`)中分支，而不是從要取出的任何分支中分支。

如果使用者已建立並命名分支，請使用該分支而非建立新分支，並在步驟4的工作的`Documentation Branch`欄位中記錄該名稱。

為分支`becky-{short-kebab-case-description}`命名（衍生自&#x200B;**功能標題**） — 第一個字必須是`becky`，符合此存放庫的現有分支慣例（例如`becky-webhook-update`、`becky-storage-beta-sos`）。 簡短 — 幾個字，不是完整的標題。

如果工作樹狀結構不乾淨（來自不相關工作的未認可變更），請停止並告訴使用者，而不是將其分支。 在Windows上，行尾的差異會讓幾乎所有檔案在`git status`中看起來都經過修改。 在判定樹狀結構不乾淨之前，請檢查`git diff --ignore-cr-at-eol --stat`是否有真正的變更，且不要將行尾雜訊視為不相關的工作。

此技能絕對不會認可、推播或開啟提取請求。 使用者會檢閱變更，並自行完成所有變更。

## 步驟3：更新檔案

在此存放庫中尋找相關的現有文章（相關模組名稱、UI標籤或設定名稱的問候 — 請勿猜測檔案）。 依照該文章的現有結構、標題層級和房屋樣式，更新它們以反映變更。

* 請勿發明不在Slack要求或連結Wiki規格中的技術細節（確切欄位名稱、許可權範圍、設定步驟）。 如果某專案未確認，請將其內嵌標示為HTML註解（例如`<!-- BECKY CHECK ME: confirm the exact permission scope before publishing -->`），而非猜測 — 不要將它標示為可見的圖說文字。 它不得在已發佈的頁面上呈現。
* 如果這需要全新的文章檔案（不僅是對現有文章檔案的編輯），請遵循此存放庫的現有慣例：前端內容中沒有偽造的`exl-id`/`TQID`，並在建立檔案後將其轉換為CRLF/no-BOM （`Write`工具預設為LF）。
* 將新頁面連線到「目錄」中意指兩者兼而有之，而不僅僅一個 — 頁面可以從子索引連結，同時讀者仍然看不到：
  - 產品區域的主要導覽檔案（例如`help/workfront-fusion/TOC.md`） — 這是實際驅動已發佈導覽樹狀結構的專案。
  - 任何內容中的子索引/登陸頁面也會連結至此類文章（例如，新聯結器模組頁面的`apps-and-modules-toc.md`）。
    明確檢查兩者，並確認新專案位於相同的清單中、位於相同的巢狀層級，因為其最接近的同層級文章位於每個檔案中 — 請勿假設將其新增至一個會遮蓋另一個專案。
* 讓分支上的檔案變更保持未認可。 絕對不要執行`git commit`或`git add`，即使要求中間工作「完成」 — 使用者在檢閱變更後認可。
* 此存放庫中的現有文章使用CRLF行結尾。 編輯時，保留CRLF。 `Edit`工具可能無法比對CRLF檔案中的多行文字，因此請使用指令碼進行變更（例如Python，讀取和寫入位元組並將`\n`轉換為`\r\n`），然後使用`git diff --ignore-cr-at-eol --stat`確認僅變更了預期的行。
* 撰寫每個表格列和欄位說明，讓它獨立顯示。 讀者不可閱讀文章的其餘部分，因此請勿使用「該認證」、「上述」或「如先前所述」等參考資料。 重複該專案，例如「Adobe Developer Console伺服器對伺服器認證」，或透過連結指向它，例如「如[區段名稱] (link)中所述」。
* 如果使用者分享UI熒幕擷圖，例如連線對話方塊，請使用該熒幕擷圖確認確切的標籤和欄位，並解析開啟的`BECKY CHECK ME`標幟。 這僅是參考資料，不會進入文章。

## 步驟4：建立Workfront工作

專案： **產品檔案任務 — 需要傳訊的開發問題**。 使用`insights_find_id_by_name` （實體`project`）解析其ID，而非將其硬式編碼，以防其變更 — 請參閱下列已知值以瞭解最後解析的ID。

工作列位：

| 欄位 | 值 |
|---|---|
| `name` | `Becky - {Feature Title}` |
| `projectID` | 從上述專案查詢中 |
| `parentID` | 父系任務識別碼（`parentID`，系統欄位 — 無`DE:`首碼） — 請參閱下面的已知值。 這會使新任務成為子任務，而不是專案中的最上層任務。 |
| `assignedToID` | 目前的使用者，來自`insights_get_current_user` |
| `categoryID` | 產品檔案自訂表單ID — 請參閱以下已知值。 如果不清楚，請在此專案中查詢任何最近同層級任務的`task.task_categoryID`以進行確認。 |
| `description` | **完成Slack訊息文字** （請求範本中的所有欄位，而非轉譯），後面接著連結Slack交談 |
| `DE:Release notes` | 格式化的發行說明，請參閱下方的格式 |
| `DE:Preview Date Known` | `Yes`，預設 |
| `DE:Preview Date` | 預設為原始Slack訊息中引用的日期（請求的&#x200B;**預期發行日期**） |
| `taskConstraint` + `constraintDate` | 將`taskConstraint`設為`MFO` （必須完成日期），其中`constraintDate` =原始Slack訊息中引用的日期（請求的&#x200B;**預期發行日期**），因此任務的計畫完成日期也符合該日期。 |
| `DE:Articles to update` | 您為此請求建立或更新之文章的清單（請參閱下文） |
| `DE:Documentation Branch` | 檔案變更所在的Git分支名稱（請參閱下文） |
| 產品/區域 | 選取`Fusion` （[產品檔案]表單上的列舉欄位；若不清楚，請使用`insights_search_fields`確認確切的欄位名稱） |

`DE:Articles to update` （產品檔案表單上的文字欄位）會列出您在步驟3中建立或變更的每個文章檔案，每行一個存放庫相對路徑（例如`help/workfront-fusion/manage-scenarios/explain-errors-with-ai.md`）。 包含新文章（在路徑後新增`(new)`）以及您編輯的任何TOC或索引檔案。 由於檔案編輯會在步驟3中進行，因此清單會在建立任務時已知，因此在相同的建立呼叫中設定它。 如果使用者要求您在不編輯檔案的情況下建立任務，請將該欄位留空，並在編輯檔案後進行更新。

`DE:Documentation Branch` （產品檔案表單上的文字欄位）包含檔案編輯所在的Git分支的確切名稱，例如`becky-explain-errors-with-ai`。 使用名為的使用者分支，或您編輯的存放庫中的目前出庫的分支；不要發明名稱。 將其設定在與其他欄位相同的建立呼叫中。 如果使用者要求您在不編輯檔案的情況下建立任務，並且還沒有分支，請將該欄位留空並稍後更新。

將預覽日期欄位和計畫完成日期設定為此相同建立呼叫的一部分 — 請勿將其留待稍後或等待詢問。 如果使用者稍後提供不同的日期，或說日期尚未實際知道，請據此更新，但預設為每次都填寫。

新任務預設為持續時間為0的「儘快」限制，其中`plannedStartDate`/`plannedCompletionDate`為排程器衍生，對其中一個的直接寫入會無訊息捨棄（沒有錯誤，日期不會變更）。 以`constraintDate`設定`taskConstraint: "MFO"`是將計畫完成日期釘選到Slack訊息中所引用日期的可靠方式。 在此寫入之前讀取`workfront://knowledge/task/update` — 它是根據MCP伺服器的規則排程/日期欄位。

`description`欄位有4000個字元的硬性限制。 如果完整的Slack訊息文字不符：

1. 首先改用簡短的`description`建立任務：功能標題、預計發行日期、需求公告、請求的一行摘要、指出完整請求文字已發佈為任務上的第一個註解的備註，以及Slack對話串連結。
1. 接著，透過`comment-stream_create_comment` （`objectCode` `task`，`objectID`新任務的ID），將完整、逐字的Slack訊息文字（所有範本欄位，而非轉譯）張貼為新建立之任務的註解 — 此工具沒有可比較的長度限制。 同時包含`content` （純文字）和`contentHTML` （以標題/清單建構，而不只是空的`<p>`標籤）。

`DE:Release notes`欄位的版本注意事項措辭：以使用者權益開始說明，格式為「到{benefit}，我們有{change}」。 例如，「為了防止您的整合在某人離開您的公司時中斷，我們已新增……」。

`DE:Release notes`欄位的發行說明格式。 一律從`***FUSION***`開始於自己的行，然後是空白行，然後是標題 — 這會一目瞭然地將附註標籤為屬於Fusion （與核心Workfront相反）：

```markdown
***FUSION***

## {Feature Title}

{Description of what changed and why it matters, in second person. A sentence or two is enough for a simple change - use multiple paragraphs and/or a bulleted list for anything with several parts or steps, the same way a full weekly release note would.}

For more information, see [{Article title}](/help/workfront-fusion/{path-to-article}.md).
```

在建立呼叫之前，使用`workfront://tools/create-any-object`呼叫`read_workflow_docs` — 此呼叫會設定自訂欄位和列舉值(`DE:Preview Date Known`)，這需要MCP伺服器的規則。

## 步驟5：確認返回使用者

簡單報告：

* 您處理的分支（沒有任何已認可、已推送或已開啟的提取請求 — 步驟2）。
* 您變更了哪些doc檔案以及新增了哪些內容。
* 已變更的文章會列在任務的`Articles to update`欄位中。
* 您在任務的`Documentation Branch`欄位中輸入的分支名稱。
* 分支上的變更未認可，正在等待使用者的檢閱。
* 工作名稱和URL。
* 您設定的確切欄位值，包括預覽日期欄位。
* 您未完全放心的任何事情 — 例如Slack無法連線，而您只使用貼上的文字，目標檔案文章模稜兩可，或技術細節不在原始資料中，並被標籤而非猜測。

## 已知值（來自先前執行）

確認這些仍會解決，而不是假設它們是永久性的：

* 專案「產品檔案任務 — 適用於需要傳訊的開發問題」對應至ID `5e69583f00236b9f767c3e3944100ee4`
* 父系任務「Becky - Fusion-Documentation頻道中的任務」對應到ID `6a9b065100003a7554832780c2015e93` （在相同專案中） — 使用`insights_find_id_by_name` （實體`task`）解析，而不是硬式編碼，以防它變更
* 產品檔案自訂表單(`categoryID`)為`5d7275b9000514604bd969d418725843`
* 使用的自訂欄位： `DE:Release notes`、`DE:Preview Date Known`、`DE:Preview Date`、`DE:Articles to update`、`DE:Documentation Branch`
