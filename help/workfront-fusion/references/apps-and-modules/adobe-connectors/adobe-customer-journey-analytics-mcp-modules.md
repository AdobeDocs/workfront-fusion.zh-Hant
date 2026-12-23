---
title: Adobe Customer Journey Analytics MCP模組
description: 透過Adobe Customer Journey Analytics MCP模組，您可以使用自然語言提示來查詢分析資料，並在Adobe Workfront Fusion案例中使用結果。
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: fbb9fcd2a18859005b6fa6740f28da95647e2dc8
workflow-type: tm+mt
source-wordcount: '2183'
ht-degree: 11%
---
# Adobe Customer Journey Analytics MCP模組

在Adobe Workfront Fusion中使用Adobe Customer Journey Analytics MCP透過自然語言提示查詢Customer Journey Analytics (CJA)，並在您的案例中使用結果。 您可以探索可用的資料檢視、量度、維度和其他元件、執行報表，並可選擇透過您明確選取的工具建立或更新支援的元件。

應用程式會使用Adobe IMS OAuth伺服器對伺服器憑證連線至CJA。 可用的資料和作業取決於技術帳戶的CJA許可權，以及您在模組中選取的工具。

AI提供者會處理提示，並選擇您允許的工具。 CJA憑證和AI提供者憑證是分開的。

關於建立情境的說明，請參閱[建立情境：文章索引](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md)之下的文章。

關於模組的資訊，請參閱[模組：文章索引](/help/workfront-fusion/references/modules/modules-toc.md)之下的文章。

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 封裝</td> 
   <td> <p>任何 Adobe Workfront Workflow 封裝及任何 Adobe Workfront Automation and Integration 封裝</p><p>Workfront Ultimate</p><p>Workfront Prime 和 Select 封裝，以及額外購買的 Workfront Fusion。</p> </td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Adobe Workfront 授權</td> 
   <td> <p>標準</p><p>工作或更高層級</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront Fusion 授權</td> 
   <td>
   <p>作業型：適用於擁有作業型授權的組織</p>
   <p>連接器型 (舊版)：Workfront Fusion for Work Automation and Integration </p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">產品</td> 
   <td>
   <p>如果您的組織擁有 Select 或 Prime Workfront 封裝，但不包括 Workfront Automation and Integration，則您的組織必須購買 Adobe Workfront Fusion。</p>
   </td> 
  </tr>
 </tbody> 
</table>

若要詳細了解此表格中的資訊，請參閱[&#128279;](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)文件中的存取權要求。

關於 Adobe Workfront Fusion 授權的資訊，請參閱 [Adobe Workfront Fusion 授權](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md)。

+++

## 先決條件

* 存取您要使用的Customer Journey Analytics組織和資料檢視。
* 具有OAuth伺服器對伺服器憑證和Customer Journey Analytics API的Adobe Developer Console專案。
* 指派給適當CJA API產品設定檔的技術帳戶。
* **MCP唯讀存取** （用於探索元件和執行報告），或&#x200B;**MCP完整存取** （用於支援的建立和更新作業）。 技術帳戶還需要您請求的每個動作的基礎CJA許可權。
* AI提供者，透過模組的LLM金鑰或透過您的Fusion管理員的Adobe Managed AI設定進行設定。

如需設定產品設定檔的相關資訊，請參閱Adobe Analytics MCP檔案中的[MCP許可權](https://developer.adobe.com/analytics-mcp/docs/guides/permissions)。

## 將Adobe Customer Journey Analytics MCP連線至Workfront Fusion {#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion}

1. 在&#x200B;**[!UICONTROL 處理使用者提示]**&#x200B;模組中，按一下&#x200B;**[!UICONTROL 連線]**&#x200B;欄位旁的&#x200B;**[!UICONTROL 新增]**。
1. 填寫下列欄位：

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 連線名稱]</td>
      <td>輸入新連線的名稱。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 環境]</td>
      <td>無論您是連線到生產或非生產環境，Select皆然。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 類型]</td>
      <td>選取要連接至服務帳戶或者個人帳戶。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 用戶端 ID]</td>
      <td>從Adobe Developer Console伺服器對伺服器認證輸入使用者端ID。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 用戶端密碼]</td>
      <td>從Adobe Developer Console伺服器對伺服器認證輸入使用者端密碼。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL IMS組織識別碼]</td>
      <td>輸入與認證和您要使用的CJA組織相關聯的IMS組織ID。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 範圍]</td>
      <td><p>輸入Adobe Developer Console中針對伺服器對伺服器認證顯示的確切範圍清單。 從認證複製範圍。 請勿使用舊版使用者OAuth整合中的範圍。</p><p>技術帳戶需要具有MCP唯讀存取或MCP完整存取的CJA API產品設定檔，才能建立和更新，加上基礎的CJA許可權。</p></td>
     </tr>
    </tbody>
   </table>

1. 按一下&#x200B;**[!UICONTROL 繼續]**&#x200B;以建立連線並返回模組。

此連線不使用瀏覽器登入。 您不需要設定重新導向URI，也不需要提供重新整理權杖。 Workfront Fusion會使用憑證從Adobe IMS取得存取權杖，並視需要續約。

建立連線會檢查驗證並初始化與MCP伺服器的連線。 它不會執行分析報表或呼叫AI提供者。 成功的連線無法證明特定工具或資料檢視已獲得技術帳戶的授權。

切勿在提示、情境輸入文字或熒幕擷取畫面中放入使用者端密碼、存取權杖或AI提供者金鑰。

## Adobe Customer Journey Analytics MCP模組及其欄位

當您設定Adobe Customer Journey Analytics MCP模組時，Workfront Fusion會顯示下列欄位。 除了這些欄位以外，也可能因為其他因素，例如您在應用程式或服務中的存取層級，而顯示其他欄位。 在模組中，粗體標題表示那是必要欄位。

若在欄位或函式上方看到對應按鈕，可以使用按鈕設定該欄位的變數和函式。 如需詳細資訊，請參閱[將資訊從一個模組對應到另一個模組](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)。

![對應切換](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

目前，Adobe Customer Journey Analytics MCP聯結器中只有一個模組。 報告和元件作業是此模組使用的工具。 它們不是獨立的模組。

### 處理使用者提示

此模組會傳送自然語言提示給Customer Journey Analytics並傳回答案。 AI模型會使用您選取來執行請求的工具。

此模組不是互動式的。 它不像是聊天工作階段會要求您先核准寫入作業，然後再執行。 如果您的業務流程需要核准，請在可以寫入或修改資料的步驟之前，將核准建立到您的情境中。

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL LLM機碼] <i>（選擇性，進階）</i></td>
   <td>
    <p>Select是您AI提供者的金鑰。 只有在您的Fusion管理員已設定Adobe Managed AI時，才可將此欄位保留空白。</p>
    <ul>
     <li><p><b>OpenAI或Anthropic</b>： Select包含提供者和API金鑰的金鑰。 模型和代號設定取決於金鑰的設定。</p></li>
     <li><p><b>Amazon Basrock</b>： Select金鑰，包含地區、存取金鑰ID和機密存取金鑰。</p></li>
    </ul>
    <p>CJA憑證不會向AI提供者進行驗證。 如果未設定提供者，模組會傳回錯誤。 處理提示可能會導致AI提供者產生費用。</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 連線]</td>
   <td><p>如需有關將Customer Journey Analytics帳戶連線到Workfront Fusion的說明，請參閱本文中的<a href="#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion" class="MCXref xref">將Adobe Customer Journey Analytics MCP連線到Workfront Fusion</a>。</p><p>當您選取連線時，模組會載入工具欄位。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 唯讀工具（伺服器提示）]</td>
   <td><p>Select：提示可使用的唯讀工具。 可用的工具數量會顯示在欄位標籤中。 若要選取所有專案，請選取&#x200B;**[!UICONTROL Select all]**。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 寫入工具（伺服器提示）]</td>
   <td><p>Select：提示可用來變更專案的工具，例如建立或更新元件。 Select僅提供必要的工具。 可用的工具數量會顯示在欄位標籤中。 若要選取所有專案，請選取&#x200B;**[!UICONTROL Select all]**。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 具有未知許可權的工具]</td>
   <td><p>只有在部分工具沒有可辨識的唯讀註解時，才會出現此欄位。 啟用這些工具之前，請先檢閱這些工具。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 輸入提示]</td>
   <td><p>輸入或對映您希望AI執行的問題或操作。 提示最多可達10,000個JavaScript字串單位。 有些字元（包括某些Emoji）會計為兩個字元。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 資料檢視ID]</td>
   <td><p>選填。 輸入或對映資料檢視的ID。 模組會通知AI模型在所需的工具中使用此ID。 這不會限制連線可存取的資料。 存取權由CJA控制。</p></td>
  </tr>
 </tbody>
</table>

#### 工具選取

* AI模型只能使用您選取的工具。 如果選取「無工具」，則模型沒有工具。 這並不表示允許所有工具。
* 在提示中提及工具並不會啟用它。
* 工具清單來自連線的伺服器。 如果您選取的工具已無法使用，或變更群組，請重新開啟模組並重新整理您的選取專案。
* 群組會反映來自伺服器的註解。 它們不保證工具無害或獲得授權。 例如，`setDefaultSessionDataViewId`之類的工具可以變更持續性伺服器狀態，即使伺服器將其分類為唯讀亦然。 除非您想要變更，否則請勿在普通報表中選取此選項。
* 若要寫入，請在提示中明確要求操作，然後只選取必要的工具。 CJA許可權仍適用。 您選取的工具清單會強制執行。 提示中的指示不是同等的安全性界限。

#### 資料檢視

**[!UICONTROL 資料檢視識別碼]**&#x200B;欄位會引導AI模型。 它不會限制哪些工具可以存取哪些資料檢視。

* 若要使用一個資料檢視，請在欄位中輸入其ID，然後在提示中識別資料檢視。 檢查稽核軌跡，以確認實際使用的ID。
* 若要使用數個資料檢視，請在提示中加以識別，並指明是處理每一個檢視、僅處理前幾個檢視，還是處理特定的檢視。 將&#x200B;**[!UICONTROL 資料檢視識別碼]**&#x200B;欄位保留空白。 ID清單無法可靠地告訴模型完成所有步驟。
* 請勿從不同的資料檢視新增總計，除非您已確認這些資料檢視可比較且不重疊。

#### 輸出

模組傳回&#x200B;**[!UICONTROL 資料]**&#x200B;集合中的結果：

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>AI模型的最終答案，以自然語言表示。 這不是保證的報表結構描述。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>有關執行的詳細資訊，包括提示、工作階段識別碼、計時和執行階段報告時的工具呼叫。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls[]</code></td>
   <td>被呼叫的工具，包括其引數、輸出、是否成功、順序和時間。 稽核軌跡中的工具名稱可包含伺服器前置詞。 例如，<code>cja__runReport</code>對應至工具欄位中的<code>runReport</code>。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>摘要計數、狀態及處理時間。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>選填。 執行階段報告的AI要求和Token數目。 這不是CJA商業量度或計費報表。 計數可能會遺失或部分遺失。</td>
  </tr>
 </tbody>
</table>

若要檢查報表的結果，可檢視工具呼叫及其在稽核軌跡中的輸出，而不只是最終答案。 成功回應無需呼叫任何CJA工具。

報表API傳回的零是該資料檢視、量度、篩選器和時段的有效結果。 這並不表示您的組織沒有分析資料。 遺失的列、無法使用的資料和工具錯誤皆非零。

將Analytics結果和稽核追蹤視為敏感資料，並套用您的正常存取、保留和共用控制。

## 範例

這些是範例提示。 結果取決於您的許可權和資料。 將預留位置取代為您有權使用的值。 Select工具欄位中針對每個範例列出的工具，並保留寫入工具和未知許可權工具未選取。

### 範例：探索可存取的資料檢視

Select `findDataViews`工具，並使用下列提示：

```text
List the CJA data views accessible to this connection.
Return their actual names and IDs.
Report errors or empty results honestly.
Do not create or modify anything.
```

### 範例：探索量度和維度

Select `findMetrics`和`findDimensions`工具，並使用下列提示：

```text
For data view <DATA_VIEW_ID>, retrieve up to five metrics and five
dimensions. Return the actual names and IDs, grouped by type.
Use only retrieved results. Do not create or modify anything.
```

### 範例：執行每日報表

Select工具`describeCja`、`findMetrics`、`findDimensions`和`runReport`，並使用下列提示：

```text
For data view <DATA_VIEW_ID>, discover an available count metric
and daily time dimension. Run a daily report from <START_DATE>
through <END_DATE>, inclusive, using the tool's supported date format.

Return the actual data-view ID, metric and dimension names and IDs,
the exact date range, and the daily values.
Do not invent values or substitute missing data with zero.
Report any error or missing required component.
Do not create or modify anything.
```

使用明確的日期，以及您知道包含資料的期間。

## 疑難排解

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">連線無法取得Adobe IMS權杖</td>
   <td>檢查使用者端ID、使用者端密碼、範圍及組織。 從Adobe Developer Console中的認證複製範圍。 請勿將認證貼到支援對話串中。</td>
  </tr>
  <tr>
   <td role="rowheader">發生授權或許可權錯誤</td>
   <td>檢查技術帳戶的產品設定檔、其MCP存取權，以及您要求的動作的基礎CJA許可權。 變更許可權後，請依照Adobe MCP許可權指南指示重新連線。</td>
  </tr>
  <tr>
   <td role="rowheader">工具欄位未載入，或選取的工具已無法使用</td>
   <td>檢查連線、重新開啟模組，然後重新整理您的工具選擇。</td>
  </tr>
  <tr>
   <td role="rowheader">模組傳回錯誤，指出Adobe Managed AI需要閘道URL和API金鑰</td>
   <td>請要求Fusion管理員設定Adobe Managed AI，或在模組中選取支援的LLM金鑰。 這些不是CJA認證。</td>
  </tr>
  <tr>
   <td role="rowheader">回應的內容很友好，但沒有CJA結果</td>
   <td>檢查稽核軌跡。 Select僅提供您請求所需的工具。 問候語不需要CJA。</td>
  </tr>
  <tr>
   <td role="rowheader">報表成功，但顯示零</td>
   <td>比較CJA Workspace中相同的資料檢視、量度、篩選器和日期。 請勿假設您的所有資料都是空的。</td>
  </tr>
  <tr>
   <td role="rowheader">只查詢一個資料檢視，但您列出了多個</td>
   <td>告訴提示瀏覽每個資料檢視，並限制範圍。 檢查稽核軌跡中每個工具呼叫的<code>dataViewId</code>。</td>
  </tr>
  <tr>
   <td role="rowheader">Token會在提示執行時過期</td>
   <td>在重試之前，請檢查稽核軌跡並驗證連線。 401錯誤發生後，模組不會自動重新顯示提示，先前的呼叫可能已經寫入資料。</td>
  </tr>
 </tbody>
</table>

## 限制

* 模組會從伺服器讀取工具清單的一頁。 如果伺服器的目錄有一個以上的頁面，以後頁面上的工具可能不會顯示。
* 工具執行取決於AI提供者和模型、工具結構描述、您的許可權和您的資料。 工具呼叫次數、時間和代號成本會有所不同。
* 寫入工作流程會自動執行。 Workfront Fusion不提供一般核准步驟或回覆。

