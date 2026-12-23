---
title: Adobe Journey Optimizer MCP模組
description: Adobe Journey Optimizer MCP模組會使用AI模型和您選取的工具，將自然語言提示傳送至Adobe Journey Optimizer。
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 17e9a8162746f231b1751b34a50e705846812b36
workflow-type: tm+mt
source-wordcount: '3131'
ht-degree: 7%
---
# Adobe Journey Optimizer MCP模組

<!-- BECKY CHECK ME: The request says customer production availability, approved beta labeling, and a successful customer-facing example still need owner confirmation. The manifest marks the app as beta (version 1.2.0). Do not publish this article, announce availability, or add a release date until the owner confirms. Also confirm whether this article must identify the connector as beta, and add a beta note like the one in the GitHub Copilot Agent modules article if so. -->

在Adobe Workfront Fusion案例中，您可以使用Adobe Journey Optimizer MCP模組傳送自然語言提示給Adobe Journey Optimizer。 AI模型只會使用您明確選取的Adobe Journey Optimizer工具來執行要求。 然後，您可以將回應和執行的詳細資料對應到情境的後續步驟中。

聯結器提供一個模組，**處理使用者提示**。 它不會為每個Adobe Journey Optimizer作業提供單獨的模組。 可用的操作取決於連線服務提供的工具、您選取的工具以及連線中技術帳戶的許可權。

如需有關連線到其他應用程式的MCP伺服器的資訊，請參閱[將AI提示加入您的情境](/help/workfront-fusion/create-scenarios/add-modules/add-an-ai-prompt-to-your-scenario.md)。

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

若要使用Adobe Journey Optimizer MCP模組，您需要：

* 來自Adobe Developer Console的Adobe Journey Optimizer OAuth伺服器對伺服器認證。 管理員若能安全地提供認證的使用者端ID、使用者端密碼和範圍，則必須核准認證。
* 此認證的技術帳戶，具有Adobe Journey Optimizer產品設定檔、角色、沙箱以及您計畫使用之工具所需的操作存取權。<!-- BECKY CHECK ME: The handoff says the exact credential, product-profile, role, and sandbox grants need confirmation from the AJO owner. There is no universal scope list or role recipe. Add the confirmed requirements and any support links. -->
* 沙箱的確切名稱，您選取的工具需要名稱。
* 單獨的AI提供者設定。 您的Fusion管理員會設定Adobe Managed AI，或者您為AI提供者選取LLM金鑰。 如需詳細資訊，請參閱[AI提供者](#ai-provider)。
* 您的組織核准將提示、工具資訊和結果傳送給您使用的AI提供者，並執行您選取的工具所執行的任何作業。

如需關於建立證明資料的資訊，請參閱：

* [Adobe Journey Optimizer第一個API呼叫](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/connect-systems/apis/first-api-call)
* [Adobe Journey Optimizer驗證參考](https://developer.adobe.com/journey-optimizer-apis/references/authentication)

## 將Adobe Journey Optimizer MCP連線至Workfront Fusion {#connect-adobe-journey-optimizer-mcp-to-workfront-fusion}

您可以直接從Adobe Journey Optimizer MCP模組內建立與Adobe Journey Optimizer的連線。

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
      <td>在Adobe Developer Console中輸入Adobe Journey Optimizer OAuth伺服器對伺服器認證的使用者端ID。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 用戶端密碼]</td>
      <td>在Adobe Developer Console中輸入Adobe Journey Optimizer OAuth伺服器對伺服器認證的使用者端密碼。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 範圍]</td>
      <td>輸入Adobe Developer Console針對Adobe Journey Optimizer OAuth伺服器對伺服器認證列出的確切範圍。 請保留分隔兩者的逗號或空格。 請勿輸入您設定的範圍、其他產品的範圍（例如Customer Journey Analytics）或使用者OAuth範圍（例如<code>openid</code>和<code>AdobeID</code>）。</td>
     </tr>
    </tbody>
   </table>

1. 按一下&#x200B;**[!UICONTROL 繼續]**&#x200B;以建立連線並返回模組。

<!-- BECKY CHECK ME: The handoff lists the S2S connection fields as Connection name (platform), Client ID, Client Secret, and Scopes. It does not mention Environment and Type, which Fusion adds to other connections. I included them using the standard wording. Confirm against the connection dialog, and confirm whether the connection selector also needs a connection type step. -->

此連線不使用瀏覽器登入。 您不需要在連線中輸入存取權杖或重新整理權杖、重新導向URI、組織ID、自訂伺服器位址或沙箱。 Workfront Fusion會使用認證從Adobe IMS取得存取權杖，並在需要時續約。

當您建立連線時，Workfront Fusion會檢查它是否可取得代號，以及它是否可透過Adobe Journey Optimizer MCP服務啟動工作階段。 它不會執行Adobe Journey Optimizer工具或呼叫AI提供者。 成功的連線無法證明技術帳戶擁有使用特定工具或沙箱的許可權。

>[!IMPORTANT]
>
>切勿在提示、沙箱名稱欄位、情境輸入文字或熒幕擷取畫面中放入使用者端密碼、存取權杖或AI提供者金鑰。

模組的&#x200B;**[!UICONTROL 連線]**&#x200B;欄位中只提供伺服器對伺服器連線。 未提供使用者OAuth。

<!-- BECKY CHECK ME: The handoff says saved OAuth connections are not converted or deleted, but it has not been established that every existing scenario that uses an OAuth connection still opens and saves in the deployed editor. Get approved wording from the product owner about existing OAuth scenarios before publishing. Do not promise migration. -->

## Adobe Journey Optimizer MCP模組及其欄位

當您設定Adobe Journey Optimizer MCP模組時，Workfront Fusion會顯示下列欄位。 除了這些欄位以外，也可能因為其他因素，例如您在應用程式或服務中的存取層級，而顯示其他欄位。 在模組中，粗體標題表示那是必要欄位。

若在欄位或函式上方看到對應按鈕，可以使用按鈕設定該欄位的變數和函式。 如需詳細資訊，請參閱[將資訊從一個模組對應到另一個模組](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)。

![對應切換](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

目前，Adobe Journey Optimizer MCP聯結器中只有一個模組。 Adobe Journey Optimizer提供的操作是此模組使用的工具。 它們不是獨立的模組。

### 處理使用者提示

此模組會傳送自然語言提示給Adobe Journey Optimizer並傳回答案。 AI模型會使用您選取來執行請求的工具。

此模組不是互動式的。 它不像是會要求您在動作執行前先核准動作的聊天。 如果您的業務流程需要核准，請在流程使用者提示模組之前將核准建立到您的情境中。

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL 連線]</td>
   <td><p>如需有關將Adobe Journey Optimizer帳戶連線到Workfront Fusion的說明，請參閱本文中的<a href="#connect-adobe-journey-optimizer-mcp-to-workfront-fusion" class="MCXref xref">將Adobe Journey Optimizer MCP連線到Workfront Fusion</a>。</p><p>當您選取連線時，模組會載入工具欄位。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 沙箱名稱]</td>
   <td><p>選填。 輸入或對應您要讓提示在其中運作的Adobe Journey Optimizer沙箱的確切名稱。 這是文字欄位，不是清單。 如需詳細資訊，請參閱本文中的<a href="#sandbox-name" class="MCXref xref">沙箱名稱</a>。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 唯讀工具（伺服器提示）]</td>
   <td><p>Select是Adobe Journey Optimizer MCP服務標籤為唯讀，且提示字元可以使用的工具。 可用的工具數量會顯示在欄位標籤中。 若要選取所有專案，請選取<b>[!UICONTROL Select all]</b>。 Select僅提供提示所需的工具。 此服務的唯讀標籤是提示，不能保證工具無法變更資料。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 寫入工具（伺服器提示）]</td>
   <td><p>Select是提示可用來變更專案的工具，例如建立或更新專案。 可用的工具數量會顯示在欄位標籤中。 Select只有在您需要的動作需要而且您的業務流程授權時，才提供撰寫工具。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 具有未知許可權的工具]</td>
   <td><p>只有在Adobe Journey Optimizer MCP服務提供其未標示為唯讀或寫入工具的工具時，才會顯示此欄位。 請先個別檢閱每個工具，然後再加以選取。 請勿假設這些工具是唯讀的。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 輸入提示]</td>
   <td><p>輸入或對應您希望AI執行的任務。 提示不得為空白。 最多可達10,000個JavaScript字串單位，在移除開頭和結尾的空格前計算。 有些字元（包括某些Emoji）會計為兩個單位。 指出確切的工作、工作所需的前後關聯，以及您想要的動作。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL LLM機碼] <i>（選擇性，進階）</i></td>
   <td>
    <p>Select是您AI提供者的金鑰。 如果您將此欄位留空，模組會使用Adobe Managed AI，您的Fusion管理員必須已設定它。 如需詳細資訊，請參閱本文中的<a href="#ai-provider" class="MCXref xref">AI提供者</a>。</p>
   </td>
  </tr>
 </tbody>
</table>

<!-- BECKY CHECK ME: Field order and labels come from the writer handoff, not from a screenshot. Confirm the exact labels (including Sandbox name and the (server hint) suffixes), the order of the fields, and whether LLM key appears first in the dialog as it does in the Customer Journey Analytics MCP module. Screenshots of the deployed module are still needed. -->

### 工具選取 {#tool-selection}

* AI模型只能使用您選取的工具。 如果選取「無工具」，則模型沒有工具。 這並不表示允許所有工具。
* 在提示中提及工具並不會啟用它。
* 當您選取連線時，模組會從連線的服務讀取工具清單。 出現的工具可以變更。 如果您選取的工具已無法使用，或移至另一個群組，請重新開啟模組並再次選取工具。
* 唯讀、寫入和未知群組會反映來自服務的標籤。 這不是授權決定。 唯讀群組中的工具未經證實沒有危害。
* 提示可要求動作，例如建立、更新、發佈、啟動、執行或刪除某些內容，但前提是您選取了可以執行此動作的工具。 模組不會在動作前要求確認。 允許使用的工具可在情境中執行，而無需另一個核准步驟。
* 不要選取每個工具。 Select是提示所需的最小集合。
* 即使您未選取工具，模組仍會驗證連線並呼叫AI提供者。 這不是免費的連線測試，AI提供者可以收費。

### 沙箱名稱 {#sandbox-name}

**[!UICONTROL 沙箱名稱]**&#x200B;欄位會提供單一沙箱運作的提示。

| 狀況 | 模組的功能 |
| --- | --- |
| 您輸入沙箱名稱 | Workfront Fusion會將每個請求的沙箱名稱傳送到Adobe Journey Optimizer MCP服務，並告知AI模型將該名稱用於需要該名稱的工具的沙箱引數。 |
| 您將此欄位留空 | Workfront Fusion不會傳送沙箱名稱。 AI模型會使用您的提示在工具需要時所提供的確切沙箱名稱。 |
| 工具需要沙箱，但未提供任何專案或名稱不清楚 | AI模型不會呼叫該工具，而回應會要求確切的沙箱名稱。 模組不等待回覆。 將沙箱名稱新增到欄位或提示，然後再次執行情境。 |
| 欄位和提示名稱為不同的沙箱 | AI模型會被告知不要讓沙箱名稱出現在欄位中。 避免類似這樣的衝突。 |

請記住下列事項：

* 輸入確切的沙箱名稱，而不是其標題或ID。 名稱最多可包含256個字元，且開頭和結尾的空格會被移除。 只能包含可列印的ASCII字元。 不允許使用定位字元、分行符號和其他控制字元。
* 請勿在欄位中輸入多個沙箱名稱。 若要使用多個沙箱，請將欄位留空，並在提示中為每個沙箱命名（如果您選取的工具支援此名稱）。
* 變更沙箱名稱后，請檢查您的工具選擇。
* 輸入沙箱名稱不會授予技術帳戶使用該沙箱的許可權，並且無法保證AI模型會在每個工具呼叫中正確使用該名稱。 檢查工具呼叫用於回應詳細資訊中的引數。
* 在舊版連線或模組中輸入的沙箱名稱會遭忽略。

### AI提供者 {#ai-provider}

模組使用的AI提供者與您的Adobe Journey Optimizer憑證不同。 您的使用者端ID、使用者端密碼和範圍不會向AI提供者進行驗證，並且LLM金鑰不會授予技術帳戶任何許可權。 如果未設定AI提供者，模組會傳回錯誤。 處理提示可能會導致AI提供者產生費用。

* **Adobe Managed AI：**&#x200B;如果您將&#x200B;**[!UICONTROL LLM索引鍵]**&#x200B;欄位留白，模組會使用此提供者。 您的Fusion管理員會進行設定。 如果管理員尚未設定Adobe Managed AI，則空白LLM金鑰無法運作。
* **OpenAI或Anthropic：** Select包含提供者及其API金鑰的LLM金鑰。
* **Amazon Basrock：** Select包含地區、存取金鑰ID和機密存取金鑰的LLM金鑰。

<!-- BECKY CHECK ME: Confirm the LLM key dialog and the approved models and data handling with the owner, and confirm what to tell users about the administrator's Adobe Managed AI settings. The handoff says not to publish model names, regional availability, pricing, or entitlement claims without owner confirmation. -->

### 模組輸出

模組傳回&#x200B;**[!UICONTROL 資料]**&#x200B;集合中的結果：

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>AI模型答案的文字。 文字答案無法證明它所描述的作業已成功。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>執行的記錄：工作階段ID、原始提示、開始時間、結束時間、總持續時間、狀態、最終回應、工具呼叫，以及工具呼叫總數、成功數和失敗數的計數。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls</code></td>
   <td>每個工具呼叫各有一個專案：ID、工具名稱、使用者端名稱、引數、開始時間、結束時間、持續時間、是否成功、其在序列中的順序及其輸出。 使用這些專案來檢查執行的工具及其使用的引數。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>此執行壓縮為工具呼叫總數、成功呼叫、失敗呼叫、處理時間和狀態。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>選填。 Workfront Fusion觀察到的AI模型使用方式：狀態、模型請求數、包含使用資訊的請求、輸入權杖、輸出權杖、總權杖和快取讀取和寫入輸入權杖。 這不是發票，也不包括Adobe Journey Optimizer的使用情況。 缺少值表示未報告此使用情形。 值為零是報表值。</td>
  </tr>
 </tbody>
</table>

如果執行失敗，模組可能會傳回錯誤，而不是上述輸出。 依賴回應之前，請檢查個別工具輸出、錯誤訊息和狀態。

提示、對應值、工具引數和結果可包含敏感資訊。 請勿在提示或範例中包含真實的客戶記錄或憑證。

## 範例

下列提示僅為範例。 以您有權使用的實際值取代每個預留位置。 在使用範例之前，請開啟模組並檢查您所選取之每個工具的真實名稱和引數。 請勿依賴範例來選擇工具。

<!-- BECKY CHECK ME: The handoff says these examples are writing examples, not executed or certified tool recipes, and that no successful customer-facing example has been verified. Recorded business-read attempts returned HTTP 403. Replace or confirm these examples after the owner provides an approved, bounded, non-mutating run. Do not name specific tools or add argument JSON until the live schema is checked. -->

### 擷取有限數量的專案

1. 在&#x200B;**[!UICONTROL 沙箱名稱]**&#x200B;欄位中Select沙箱名稱。 例如，輸入`<EXACT_SANDBOX_NAME>`。
1. Select只有一個工具，此工具是列出歷程的已稽核Adobe Journey Optimizer工具。
1. 在&#x200B;**[!UICONTROL 輸入提示]**&#x200B;欄位中，輸入：

   > 僅使用選取的清單工具來擷取最多五個歷程記錄，並彙總其實際傳回的識別碼和欄位。 請勿建立、更新、發佈、啟動、執行或刪除任何內容。 如果工具無法執行此動作，或遺失必要的輸入，請勿呼叫它，並解釋限制。 報告存取錯誤，而非發明記錄。

五個記錄的限制和不變更任何內容的指示是AI模型的指示。 Workfront Fusion不會強制執行這些規則。 此工具的功用取決於此工具和技術帳戶的許可權。

### 在提示中提供沙箱

將&#x200B;**[!UICONTROL 沙箱名稱]**&#x200B;欄位保留空白，並在提示中指定沙箱名稱：

> 在沙箱`<EXACT_SANDBOX_NAME>`中，僅使用選取的清單工具來擷取最多五個歷程記錄，並彙總其實際傳回的識別碼和欄位。 請勿變更任何專案。

欄位中沒有沙箱名稱，Workfront Fusion不會傳送沙箱名稱。 有些工具可能需要較多的請求內容，因此此方法不適用於每個工具。

### 說明文字而不使用Adobe Journey Optimizer資料

Select沒有工具，請輸入：

> 以下列三個專案說明此歷程規劃備註： `<NON-SENSITIVE_TEXT>`。 僅使用此處提供的文字。 請勿擷取或修改任何Adobe Journey Optimizer資料。

此模組仍會使用您的AI提供者，這可能會產生費用。 此範例不顯示Adobe Journey Optimizer的存取權。

## 疑難排解

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">無法使用模組或伺服器對伺服器連線</td>
   <td>您的環境中可能尚未提供聯結器。 請連絡您的Fusion管理員。 重新開啟模組並再次選取連線以重新載入欄位。</td>
  </tr>
  <tr>
   <td role="rowheader">無法建立連線，因為權杖要求失敗</td>
   <td>請要求您的管理員檢查使用者端ID、使用者端密碼，以及Adobe Developer Console針對Adobe Journey Optimizer認證所列的確切範圍。</td>
  </tr>
  <tr>
   <td role="rowheader">權杖請求有效，但連線檢查失敗</td>
   <td>僅使用權杖是不夠的。 向管理員檢查您對Adobe Journey Optimizer MCP服務的網路存取權以及技術帳戶的Adobe Journey Optimizer許可權。</td>
  </tr>
  <tr>
   <td role="rowheader">工具欄位未載入</td>
   <td>工具欄位只有在連線通過驗證且模組找到可用的工具後才會載入。 檢查連線和出現的錯誤訊息。</td>
  </tr>
  <tr>
   <td role="rowheader">錯誤指出沙箱名稱無效</td>
   <td>輸入確切的沙箱名稱，而不是其標題或ID。 僅使用可列印的ASCII字元，不含定位字元或分行符號，且不超過256個字元。 僅輸入一個名稱，並對應文字值。</td>
  </tr>
  <tr>
   <td role="rowheader">回應會要求沙箱或其他遺失的輸入</td>
   <td>將正確的沙箱名稱或其他缺少的輸入新增到欄位或提示中，然後再次執行情境。 模組無法在執行期間等候回覆。</td>
  </tr>
  <tr>
   <td role="rowheader">錯誤指出選取的工具已無法使用</td>
   <td>重新開啟模組，檢查目前的工具清單，然後再次選取您想要的工具。 模組沒有為您選取其他工具。</td>
  </tr>
  <tr>
   <td role="rowheader">此服務會傳回HTTP 401或403</td>
   <td>請向您的Adobe Journey Optimizer管理員檢查技術帳戶的授權和請求內容。 這些錯誤本身並未顯示缺少哪個角色、沙箱是否存在，或不同範圍或沙箱名稱是否能修正問題。</td>
  </tr>
  <tr>
   <td role="rowheader">錯誤指出缺少AI設定</td>
   <td>設定AI提供者的LLM金鑰，或要求Fusion管理員設定Adobe Managed AI。 您的Adobe Journey Optimizer認證不是AI提供者認證。</td>
  </tr>
  <tr>
   <td role="rowheader">輸出沒有工具呼叫</td>
   <td>檢查您選取的工具。 如果選取「無」，則模型沒有工具。 例如，模型可能也決定不呼叫工具，因為缺少必要的上下文。 沒有工具呼叫的回應不包含即時Adobe Journey Optimizer資料。</td>
  </tr>
  <tr>
   <td role="rowheader">執行報告處理失敗</td>
   <td>在再次執行案例之前，請先檢閱狀態和工具輸出。 此模組不會自行重試，而且操作在錯誤之前可能已經執行。 如果您選取的工具可以變更資料，請勿在未檢查的情況下再次執行案例。</td>
  </tr>
 </tbody>
</table>

## 限制

* 模組只會從連線的服務讀取工具清單的一頁。 如果服務將其工具清單分割到不同頁面，有些工具可能不會顯示。
* 結果由AI模型產生。 模組不保證模型正確使用工具或引數，也不保證模型不會超出您在提示中說明的限制。
* 模組不保證唯讀行為、會強制每個工具呼叫的沙箱引數或略過許可權。
