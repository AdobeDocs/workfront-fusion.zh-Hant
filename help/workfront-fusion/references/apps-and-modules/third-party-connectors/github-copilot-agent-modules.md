---
title: GitHub Copilot代理程式模組
description: 在Adobe Workfront Fusion情境中，您可以傳送文字提示給GitHub Copilot，並在您的情境中使用其回應，以及將其連結到多個協力廠商應用程式和服務。
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: f028260039043815e90f42a0ace4a3ba2b5a844f
workflow-type: tm+mt
source-wordcount: '2444'
ht-degree: 10%
---
# [!DNL GitHub Copilot Agent] 模組

在Adobe Workfront Fusion中使用[!DNL GitHub Copilot Agent]傳送文字提示給[!DNL GitHub Copilot]，並在您的情境中使用其回應。 應用程式會透過您的[!DNL GitHub]帳戶連線，而可用的模型和存取權取決於該帳戶的[!DNL Copilot]資格和[!DNL GitHub]原則。

關於建立情境的說明，請參閱[建立情境：文章索引](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md)之下的文章。

關於模組的資訊，請參閱[模組：文章索引](/help/workfront-fusion/references/modules/modules-toc.md)之下的文章。

>[!NOTE]
>
>[!DNL GitHub Copilot Agent]聯結器目前處於Beta版。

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

* 您必須擁有Workfront Fusion的存取權，以及設定您要使用之情境和連線的許可權。
* 連線使用的[!DNL GitHub]帳戶必須有合格的[!DNL GitHub Copilot]存取權。
* 若要在GitHub **執行模式上使用**&#x200B;啟動，[!DNL GitHub]帳戶還必須具有您所選存放庫的存取權，以及使用GitHub代管代理程式執行的許可權。
* [!DNL GitHub]組織或企業規則、應用程式核准、單一登入(SSO)、權杖許可權和使用量限制可能會影響您的存取權。
* 根據您的[!DNL GitHub]計畫和使用規則，[!DNL Copilot]使用量可能會產生費用。

>[!NOTE]
>
>連線測試成功驗證您的[!DNL GitHub]身分。 它不會確認您擁有[!DNL Copilot]權益或建立雲端任務的許可權。 您的連線可用的模型清單無法證明您的帳戶已授權每個執行模式。

## 將 [!DNL GitHub Copilot Agent] 連接至 Workfront Fusion {#connect-github-copilot-agent-to-workfront-fusion}

您可以使用[!DNL GitHub] OAuth連線或[!DNL GitHub]微調權杖將[!DNL GitHub Copilot Agent]連線至Workfront Fusion。

* [使用GitHub OAuth將GitHub Copilot代理程式連線至Workfront Fusion](#connect-github-copilot-agent-to-workfront-fusion-using-github-oauth)
* [使用微調權杖將GitHub Copilot代理程式連線至Workfront Fusion](#connect-github-copilot-agent-to-workfront-fusion-using-a-fine-grained-token)

### 使用GitHub OAuth將GitHub Copilot代理程式連線至Workfront Fusion

1. 將[!DNL GitHub Copilot Agent]模組新增至您的情境。
1. 在&#x200B;**[!UICONTROL 驗證]**&#x200B;欄位中，選取&#x200B;**[!UICONTROL GitHub OAuth]**。
1. 按一下&#x200B;**[!UICONTROL 連線]**&#x200B;欄位旁的&#x200B;**[!UICONTROL 新增]**。
1. 視需要填寫下列欄位：

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 連線名稱]</td>
      <td>輸入此連線的名稱。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 允許私人存放庫存取]</td>
      <td>
       <p>選填。 此選項預設為關閉。 如果您只使用Fusion</b>執行模式中的<b>等待，請將其關閉。</p>
       <p>對於[!DNL GitHub] OAuth應用程式，啟用此選項會要求廣泛的<code>repo</code>範圍。 它不會只授與您在本模組中命名的存放庫存取權。</p>
       <p>如果您變更此選項，請在[!DNL GitHub]上重新連線並核准變更，使其生效。 關閉此選項不會撤銷現有的授權。 若要移除授權，請撤銷[!DNL GitHub]中的應用程式授權。</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 用戶端 ID]</td>
      <td>選擇性進階欄位。 若要使用自訂[!DNL GitHub] OAuth使用者端，請在這裡輸入其使用者端ID及其使用者端密碼。 若要使用Workfront Fusion OAuth使用者端，請將此欄位和使用者端密碼留空。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 使用者端密碼]</td>
      <td>選擇性進階欄位。 如果您輸入使用者端ID，請輸入自訂[!DNL GitHub] OAuth使用者端的使用者端密碼。 切勿在提示、範例、熒幕擷取畫面或支援訊息中包含使用者端密碼。</td>
     </tr>
    </tbody>
   </table>

1. 按一下&#x200B;**[!UICONTROL 繼續]**，登入[!DNL GitHub]，並授權應用程式。
1. Select您所建立的連線。 模組會載入其剩餘欄位。

依預設，連線要求<code>讀取:user</code> 範圍，本身不會授予私人存放庫的存取權。 如果您使用[!DNL GitHub]應用程式使用者權杖，請在[!DNL GitHub]中設定存放庫許可權和安裝存取權。 選取OAuth範圍不會授予這些許可權。

當[!DNL GitHub]發出可用的重新整理權杖時，Workfront Fusion會嘗試重新整理即將到期的OAuth認證。 如果重新整理認證遺失、過期或撤銷，您必須重新連線。

### 使用微調權杖將GitHub Copilot代理程式連線至Workfront Fusion

1. 在[!DNL GitHub]中，建立微調的個人存取權杖，其存放庫存取權和許可權適合您要執行的作業，且您的組織允許。
1. 將[!DNL GitHub Copilot Agent]模組新增至您的情境。
1. 在&#x200B;**[!UICONTROL 驗證]**&#x200B;欄位中，選取&#x200B;**[!UICONTROL GitHub微調權杖]**。
1. 按一下&#x200B;**[!UICONTROL 連線]**&#x200B;欄位旁的&#x200B;**[!UICONTROL 新增]**。
1. 請輸入連線名稱，並在&#x200B;**[!UICONTROL GitHub微調權杖]**&#x200B;欄位中輸入您的權杖。
1. 按一下&#x200B;**[!UICONTROL 繼續]**，然後選取您建立的連線。

連線接受微調權杖（以<code>github_pat_開頭）</code>). 它會拒絕傳統的個人存取權杖（以<code>ghp_開頭）</code>).

您有責任在微調權杖過期時加以取代。 Workfront Fusion不會重新整理您提供的權杖。

連線接受的微調權杖可能仍沒有執行每個[!DNL Copilot]作業的許可權。 請勿僅為了抑制授權錯誤而授予更廣泛的許可權。

## [!DNL GitHub Copilot Agent] 模組及其欄位

當您設定 [!DNL GitHub Copilot Agent] 模組時，Workfront Fusion 會顯示下列欄位。 除了這些欄位以外，也可能因為其他因素，例如您在應用程式或服務中的存取層級，而顯示其他欄位。 在模組中，粗體標題表示那是必要欄位。

若在欄位或函式上方看到對應按鈕，可以使用按鈕設定該欄位的變數和函式。 如需詳細資訊，請參閱[將資訊從一個模組對應到另一個模組](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)。

![對應切換](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [處理提示](#process-a-prompt)
* [取得執行狀態](#get-execution-status)

### 處理提示

此模組傳送提示給[!DNL GitHub Copilot]。 根據您選取的執行模式，模組會等待文字回應，或將工作提交至[!DNL GitHub]。

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Authentication]</td>
   <td>Select您要使用的連線型別： <b>[!UICONTROL GitHub OAuth]</b> （預設）或<b>[!UICONTROL GitHub微調權杖]</b>。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 連線]</td>
   <td>Select您所選取型別的[!DNL GitHub]連線。 如需有關將[!DNL GitHub Copilot Agent]連線至Workfront Fusion的說明，請參閱本文中的<a href="#connect-github-copilot-agent-to-workfront-fusion" class="MCXref xref">將GitHub Copilot代理程式連線至Workfront Fusion</a>。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 提示]</td>
   <td>
    <p>輸入或對應您要傳送的文字。 提示不得為空白，且不得大於32 KiB的UTF-8資料。 限制是以位元組為基礎，而非字元。</p>
    <p>提示已傳送至[!DNL GitHub]和[!DNL Copilot]。</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 模型]</td>
   <td>Select模型。 模型清單取決於您的[!DNL GitHub]帳戶。 預設為<b>[!UICONTROL Automatic]</b>。 如果您選取<b>[!UICONTROL Automatic]</b>，模組不會報告使用了哪個模型。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 執行模式]</td>
   <td>
    <p>Select您希望模組如何執行：</p>
    <ul>
     <li><p><b>[!UICONTROL Wait in Fusion]</b> （預設）：模組會等待文字回應，並讓後續模組可以使用。</p>
      <p>如需詳細資訊，請參閱<a href="#wait-in-fusion" class="MCXref xref">在Fusion中等待</a>。</p></li>
     <li><p><b>[!UICONTROL Start on GitHub]</b>：模組會提交[!DNL GitHub]存放庫的工作，並在[!DNL GitHub]確認提示後傳回。 模組不會等待工作完成。</p>
      <p>如需詳細資訊，請參閱<a href="#start-on-github" class="MCXref xref">在GitHub上啟動</a>。</p></li>
    </ul>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub存放庫]</td>
   <td>如果您已選取<b>[!UICONTROL Start on GitHub]</b>，請以<code>owner/repository</code>的格式輸入存放庫。 請勿輸入URL或GitLab存放庫。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 分支]</td>
   <td>如果您已選取<b>[!UICONTROL Start on GitHub]</b>，請輸入要與工作關聯的[!DNL GitHub]分支名稱。 如果您將此欄位留空，系統會使用預設分支。 此欄位不會建立分支。</td>
  </tr>
 </tbody>
</table>

#### 在Fusion中等待

模組會等待文字回應，並讓其可用於情境中的後續模組。

* 回應僅為文字。 模組無法存取存放庫檔案、執行工具、建立分支或進行認可。
* 每個呼叫都是獨立的。 您無法繼續等待工作階段，或稍後使用&#x200B;**[!UICONTROL 取得執行狀態]**&#x200B;模組來查詢該工作階段。
* 模組針對此模式傳回的執行ID並不表示[!DNL GitHub]雲端任務存在。

如需使用此模式的範例，請參閱[範例：在情境](#example-use-a-text-response-in-a-scenario)中使用文字回應。

#### 在GitHub上開始

模組會針對您選取的存放庫提交提示，並在[!DNL GitHub]確認提交時傳回。

* 狀態為<code>的結果</code> 並不表示工作已完成。 也不表示已建立分支、認可或提取請求。
* 根據您的[!DNL GitHub]許可權和原則，[!DNL GitHub]的遠端代理程式可能會使用工具並變更存放庫。 Fusion **中**&#x200B;等待的純文字限制不適用於此模式。
* [!DNL GitHub]會在提交後管理工作的執行階段和保留。 停止Workfront Fusion案例不會取消遠端工作。
* 沒有模組可取消遠端工作。 Workfront Fusion不會自動重試開始提交。

>[!IMPORTANT]
>
>如果提交以模稜兩可的方式失敗，[!DNL GitHub]任務可能已經存在。 重試之前，請檢查您的[!DNL GitHub]工作歷程記錄以及模組傳回的任何執行ID或工作URL。 請勿為此模式設定自動重試。 不設定案例錯誤處理以重新提交Start作業而不先檢查。

若要檢視工作交談和結果，請使用[!DNL GitHub]。

#### 輸出

模組傳回&#x200B;**[!UICONTROL 資料]**&#x200B;集合中的結果。 傳回的欄位取決於執行模式。

<table style="table-layout:auto">
 <col>
 <col>
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader"><b>欄位</b></td>
   <td><b>在Fusion中等待</b></td>
   <td><b>在GitHub上開始</b></td>
   <td><b>說明</b></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 執行ID]</td>
   <td>是</td>
   <td>是</td>
   <td>對於「在Fusion中等待」，則為本機工作階段的ID。 對於在GitHub上開始，為已提交的[!DNL GitHub]任務的ID。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 聯結器狀態]</td>
   <td><code>completed</code></td>
   <td><code>submitted</code></td>
   <td>模組結果。 這不是[!DNL GitHub]任務的最終狀態。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 回應文字（等待）]</td>
   <td>是</td>
   <td>無</td>
   <td>[!DNL Copilot]產生的文字。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 要求的模型（等待）]</td>
   <td>是</td>
   <td>無</td>
   <td>請求的模型ID。 它可能是<code>auto</code>。 它不一定是[!DNL GitHub]使用的模型。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub存放庫]</td>
   <td>無</td>
   <td>是</td>
   <td>您輸入的存放庫。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub工作URL （若已提供）]</td>
   <td>無</td>
   <td>有時</td>
   <td>[!DNL GitHub]提供任務的URL時。 請勿從執行ID建置任務URL。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 開始於]</td>
   <td>是</td>
   <td>無</td>
   <td>作業開始的時間。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 完成於（等待）]</td>
   <td>是</td>
   <td>無</td>
   <td>回應完成的時間。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 提交於（開始）]</td>
   <td>無</td>
   <td>是</td>
   <td>提交工作的時間。 這不是工作完成的時間。</td>
  </tr>
 </tbody>
</table>

序列化結果（包括其中繼資料）不能超過1個MiB。 較大的結果會導致模組失敗。 不會截斷。

### 取得執行狀態

此模組會讀取您在[!DNL GitHub]上啟動之工作的狀態。 這是唯讀的。 將它用於&#x200B;**[!UICONTROL 在GitHub]**&#x200B;上啟動且已提交的工作，而非&#x200B;**[!UICONTROL 在Fusion]**&#x200B;工作階段中等待。

模組讀取[!DNL GitHub]的遠端工作階段目錄。 它不會恢復任務、傳送提示、取消任務或傳回雲端任務的回應文字。 模組可以看到的工作取決於連線的[!DNL GitHub]身分。 不僅限於此連線建立的任務。

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Authentication]</td>
   <td>Select您要使用的連線型別： <b>[!UICONTROL GitHub OAuth]</b>或<b>[!UICONTROL GitHub微調權杖]</b>。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 連線]</td>
   <td>Select [!DNL GitHub]連線。 [!DNL GitHub]身分必須能夠檢視任務和存放庫。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub存放庫]</td>
   <td>以<code>owner/repository</code>的格式輸入任務所在的存放庫。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 執行ID]</td>
   <td>輸入或對映<b>[!UICONTROL 處理序啟動工作時傳回的提示]</b>模組所傳回的執行識別碼。</td>
  </tr>
 </tbody>
</table>

模組在&#x200B;**[!UICONTROL Data]**&#x200B;集合中傳回下列專案：

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL 執行ID]</td>
   <td>您要求的執行ID。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub存放庫]</td>
   <td>您選取的存放庫。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 提供者狀態可用]</td>
   <td><code>true</code> 如果[!DNL GitHub]提供了工作狀態。 否則<code>false</code>。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub任務狀態]</td>
   <td>任務狀態，與[!DNL GitHub]報告的一模一樣。 如果沒有可用狀態，則不會傳回此欄位。 遺失或閒置狀態並不表示工作已完成。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 開始於]</td>
   <td>[!DNL GitHub]報告任務開始的時間。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 更新於]</td>
   <td>[!DNL GitHub]報告上次修改工作的時間。</td>
  </tr>
 </tbody>
</table>

如果工作未顯示，模組會傳回<code>NOT_FOUND</code> 錯誤。 工作可能尚未編制索引、連線可能無法存取或不再保留。 此錯誤無法證明任務從未存在。 若要檢視交談和結果，請使用&#x200B;**[!UICONTROL 處理傳回的提示]**&#x200B;的工作URL，或您的[!DNL GitHub]工作歷史記錄。

## 範例：在案例中使用文字回應

1. 將&#x200B;**[!UICONTROL GitHub Copilot代理程式]** > **[!UICONTROL 處理提示]**&#x200B;模組至您的情境。
1. Select驗證型別和連線。
1. 保留&#x200B;**[!UICONTROL 模型]**&#x200B;設為&#x200B;**[!UICONTROL 自動]**，並在&#x200B;**[!UICONTROL 執行模式]**&#x200B;欄位中選取&#x200B;**[!UICONTROL 在Fusion中等待]**。
1. 在&#x200B;**[!UICONTROL 提示]**&#x200B;欄位中，輸入不含敏感資訊的提示。 例如︰`Rewrite this update as two concise sentences: The connector setup is complete. Documentation review is next.`
1. 執行模組。
1. 在下一個模組中，對應&#x200B;**[!UICONTROL 資料]** > **[!UICONTROL 回應文字（等待）]**。

回應的措辭不盡相同。 對於需要檢查存放庫或建立認可的要求，請勿在Fusion **中使用**&#x200B;等待。

## 逾時

<!-- BECKY CHECK ME: The handoff says the 15-minute statement below is accurate only for a deployment whose administrator has set the module Common timeout to 900000 milliseconds. The QA value was confirmed, but the production value has not been verified. If the production timeout is absent, the code falls back to 20 seconds for Wait and Status, and 90 seconds for Start submission. Confirm the production value before publishing the statement. -->

模組的逾時為15分鐘。 逾時包括連線驗證和啟動。 它不會限制[!DNL GitHub]工作執行的時間長度。

增加逾時無法修正許可權錯誤，也無法在Fusion中授予&#x200B;**[!UICONTROL 等待]**&#x200B;存放庫工具的存取權。

## 疑難排解

這些模組的錯誤名稱為<code>CopilotAgentError</code>. 某些錯誤包括發生錯誤的階段，例如工作階段建立或提示提交。 使用階段來區分存取失敗和逾時。

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">連線已過期，或發生驗證錯誤</td>
   <td>重新連線您的[!DNL GitHub] OAuth連線，或取代過期的微調權杖。 重新整理無法還原已撤銷的存取權。</td>
  </tr>
  <tr>
   <td role="rowheader">發生禁止、原則或權益錯誤</td>
   <td>檢閱您帳戶的[!DNL Copilot]資格、應用程式核准、權杖和存放庫許可權，以及[!DNL GitHub]原則。 僅403錯誤無法識別原因。</td>
  </tr>
  <tr>
   <td role="rowheader">發生逾時</td>
   <td>請要求您的管理員驗證模組逾時。 逾時包括啟動和驗證。 如果GitHub提交的「開始」逾時，請先檢查您的[!DNL GitHub]工作歷史記錄，然後再重新提交。</td>
  </tr>
  <tr>
   <td role="rowheader">模型清單未載入</td>
   <td>驗證您的連線以及您對服務的存取權。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>NOT_FOUND</code> 從取得執行狀態</td>
   <td>驗證存放庫、執行ID和您的[!DNL GitHub]可見性。 工作可能尚未編列索引，或可能不再保留。</td>
  </tr>
  <tr>
   <td role="rowheader">發生速率限制錯誤</td>
   <td>檢查您的[!DNL GitHub]使用量和配額。 請勿在GitHub工作上自動重新提交模稜兩可的「開始」作業。</td>
  </tr>
  <tr>
   <td role="rowheader">發生TLS或網路錯誤</td>
   <td>請要求您的管理員檢查憑證、DNS、連線能力和Proxy需求。 請勿停用TLS驗證。</td>
  </tr>
  <tr>
   <td role="rowheader">提示或結果太大</td>
   <td>減少提示的內容或您要求的回應大小。 限制是以位元組為基礎，而非字元。</td>
  </tr>
 </tbody>
</table>

## 資料處理

* 提示會傳送至[!DNL GitHub]和[!DNL Copilot]，而結果可能會流入您情境中較晚的模組。
* 遠端任務可能會保留[!DNL GitHub]原則下的存放庫內容與任務歷程記錄。 刪除本機工作階段並不會刪除遠端歷程記錄。
* 在Workfront Fusion連線中儲存認證。 切勿在提示、原始程式碼、輸出範例或熒幕擷取畫面中顯示。
