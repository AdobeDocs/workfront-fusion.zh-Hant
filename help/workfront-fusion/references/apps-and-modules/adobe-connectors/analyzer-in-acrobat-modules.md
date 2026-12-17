---
title: Acrobat模組中的分析器
description: 在Adobe Workfront Fusion案例中，您可以將檔案上傳到Acrobat中的Analyzer、搜尋已處理的檔案，以及擷取從這些檔案擷取的結構化前瞻分析。
author: Becky
feature: Workfront Fusion, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
source-git-commit: 9ac4e656c05bdb453f45bf1c3610d36e2fbbdeef
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 30%
---
# [!DNL Analyzer in Acrobat] 模組

在Adobe Workfront Fusion案例中，您可以將檔案上傳到[!DNL Analyzer in Acrobat]、搜尋已處理的檔案，以及擷取從這些檔案擷取的結構化前瞻分析。

[!DNL Analyzer in Acrobat]會處理檔案（PDF、DOC和DOCX），並從這些檔案中擷取結構化、可稽核的深入分析。 您可以使用擷取的值來自動化工作流程。 例如，您可以根據附加至請求的合約填寫表單。

關於建立情境的說明，請參閱[建立情境：文章索引](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md)之下的文章。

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

若要使用[!DNL Analyzer in Acrobat]模組，您必須在Adobe Developer Console中擁有技術帳戶。 技術帳戶使用OAuth伺服器對伺服器驗證，因此連線不取決於個別使用者的登入。

若要建立技術帳戶，您必須擁有開發人員存取權，或成為您組織的系統管理員。

如需建立技術帳戶的指示，請參閱Adobe Acrobat Sign開發人員檔案中的[Adobe Acrobat Analyzer REST API總覽](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer)。

若要上傳檔案，連線必須代表使用者執行。 該使用者必須位於與技術帳戶相同的帳戶中，且必須加入其允許清單。 如需允許列出使用者的相關資訊，請參閱[Adobe Acrobat Analyzer REST API總覽](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer)中的「啟用X代表存取」。

## 將 [!DNL Analyzer in Acrobat] 連接至 Workfront Fusion {#connect-analyzer-in-acrobat-to-workfront-fusion}

若要建立與[!DNL Analyzer in Acrobat]的連線，您需要Adobe Developer Console專案中OAuth伺服器對伺服器認證的使用者端ID、使用者端密碼和範圍。 如需詳細資訊，請參閱[必要條件](#prerequisites)。

1. 在任何[!DNL Analyzer in Acrobat]模組中，按一下&#x200B;**[!UICONTROL 連線]**&#x200B;欄位旁的&#x200B;**[!UICONTROL 新增]**。
1. 填寫下列欄位：

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 連線名稱]</td>
      <td>輸入此連線的名稱。</td>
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
      <td role="rowheader">[!UICONTROL Adobe IMS環境] （進階）</td>
      <td>Select此為您認證發出存取權杖的Adobe IMS環境。 預設值為<b>[!UICONTROL Production]</b>。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 代表使用者]</td>
      <td>
       <p>輸入此連線代表的使用者，格式為<code>email:{email}</code>或<code>userid:{userGuid}</code>。</p>
       <p>上傳檔案需要此欄位。 對於其他作業則是選擇性的。 使用者必須與您的技術帳戶使用相同的帳戶，且必須加入允許清單。 如果您將此欄位留空，則會從存取權杖中取得呼叫者。</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 用戶端 ID]</td>
      <td>從您的Adobe Developer Console認證輸入使用者端ID。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 使用者端密碼]</td>
      <td>從您的Adobe Developer Console認證輸入使用者端密碼。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 範圍]</td>
      <td>輸入您Adobe Developer Console認證中的逗號分隔範圍。 預設值為 <code>openid,AdobeID,additional_info.projectedProductContext</code>。</td>
     </tr>
    </tbody>
   </table>

1. 按一下&#x200B;**[!UICONTROL 繼續]**&#x200B;以建立連線並返回模組。

## [!DNL Analyzer in Acrobat] 模組及其欄位

當您設定 [!DNL Analyzer in Acrobat] 模組時，Workfront Fusion 會顯示下列欄位。 除了這些欄位以外，也可能因為其他因素，例如您在應用程式或服務中的存取層級，而顯示其他 [!DNL Analyzer in Acrobat] 欄位。 在模組中，粗體標題表示那是必要欄位。

若在欄位或函式上方看到對應按鈕，可以使用按鈕設定該欄位的變數和函式。 如需詳細資訊，請參閱[將資訊從一個模組對應到另一個模組](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)。

![對應切換](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [文件](#documents)
* [屬性](#attributes)
* [其他](#other)

### 文件

* [尋找檔案](#find-documents)
* [取得擷取的值](#get-extracted-values)
* [上傳文件](#upload-a-document)

#### [!UICONTROL 尋找檔案]

此模組會搜尋檔案或擷取其處理狀態。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Analyzer in Acrobat]帳戶連線到Workfront Fusion的說明，請參閱本文中的<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">在Acrobat中將Analyzer連線到Workfront Fusion</a>。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 篩選運算式]</td>
   <td>輸入或對應篩選運算式，作為[!DNL Analyzer in Acrobat] <code>FilterExpression</code>物件。 物件支援巢狀<code>andExpressions</code>或<code>filter</code>。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 限制]</td>
   <td>輸入或對應您希望模組在每個案例執行週期中傳回的最大檔案數量。 預設值為 <code>10</code>。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 檔案ID]</td>
   <td>針對您要尋找的每個檔案，按一下<b>新增專案</b>，然後輸入或對應檔案的識別碼。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 集合ID]</td>
   <td>輸入或對應包含您要尋找之檔案的集合ID。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 聯結器ID]</td>
   <td>輸入或對應檔案來源之聯結器的ID。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 屬性ID]</td>
   <td>針對您想要篩選檔案的每個屬性，按一下<b>新增專案</b>，然後輸入或對應屬性的識別碼。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 狀態]</td>
   <td>針對您想要篩選檔案的每個處理狀態，按一下<b>新增專案</b>並選取狀態。</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL 取得擷取的值]

此模組會擷取檔案詳細資料和擷取的屬性值。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Analyzer in Acrobat]帳戶連線到Workfront Fusion的說明，請參閱本文中的<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">在Acrobat中將Analyzer連線到Workfront Fusion</a>。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 文件 ID]</td>
   <td>輸入或對應您要擷取其詳細資訊和擷取值的檔案ID。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 集合ID]</td>
   <td>輸入或對應包含檔案的集合ID。</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL 上傳檔案]

此模組會將檔案上傳到[!DNL Analyzer in Acrobat]以進行處理。

>[!NOTE]
>
>若要上傳檔案，您的連線中需要&#x200B;**[!UICONTROL 代表使用者]**&#x200B;欄位。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Analyzer in Acrobat]帳戶連線到Workfront Fusion的說明，請參閱本文中的<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">在Acrobat中將Analyzer連線到Workfront Fusion</a>。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 來源檔案]</td>
   <td>從先前的模組中選取來源檔案，或對應來源檔案的名稱和資料。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 集合ID]</td>
   <td>針對您想要新增檔案的每個集合，按一下<b>新增專案</b>，然後輸入或對應集合的ID。</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: The screenshot shows the Source file options (a file from an earlier module, or Map) and the Collection IDs field, with no help text. The Source file description uses the standard wording from other connectors. Confirm the fields that appear when Map is selected, and confirm that Collection IDs are the collections that the uploaded document is added to. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### 屬性

* [尋找相關屬性](#find-relevant-attributes)

#### [!UICONTROL 尋找相關屬性]

此模組會擷取可供搜尋的屬性群組。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Analyzer in Acrobat]帳戶連線到Workfront Fusion的說明，請參閱本文中的<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">在Acrobat中將Analyzer連線到Workfront Fusion</a>。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Include]</td>
   <td>針對您要在回應中包含的每個屬性來源，按一下<b>新增專案</b>，然後輸入或對應來源。 如果您未新增任何專案，模組會預設為<code>user</code>。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 展開]</td>
   <td>針對您要在回應中包含的每個其他欄位，按一下<b>新增專案</b>，然後輸入或對應欄位。 如果您未新增任何內容，回應不會展開。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 排除]</td>
   <td>針對您想要從回應中排除的每個屬性狀態，按一下[新增專案] </b>，然後輸入或對應該狀態。 <b>如果您未新增任何屬性，則不會排除任何屬性。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 集合ID]</td>
   <td>輸入或對應集合的ID (UUID)，以篩選屬性。</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm the values that can be added in the Includes, Expand, and Exclude fields, and add them to the descriptions above if users need them. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### 其他

* [進行自訂的 API 呼叫](#make-a-custom-api-call)

#### [!UICONTROL 進行自訂的 API 呼叫]

此模組對您組織的[!DNL Analyzer in Acrobat] API進行自訂API呼叫。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Analyzer in Acrobat]帳戶連線到Workfront Fusion的說明，請參閱本文中的<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">在Acrobat中將Analyzer連線到Workfront Fusion</a>。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL URL]</p> </td> 
   <td> <p>輸入相對於[!DNL Analyzer in Acrobat]基底URL的路徑。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL 方法]</p> </td> 
   <td> <p>選取您設定 API 呼叫所需的 HTTP 要求方法。 如需詳細資訊，請參閱 <a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">HTTP 要求方法</a>。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 標頭]</td> 
   <td> <p>以標準 JSON 物件的形式新增要求標頭。</p> <p>例如， <code>{"Content-type":"application/json"}</code></p> <p> Workfront Fusion 會自動新增授權標頭。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 查詢字串]</td> 
   <td> <p>輸入請求查詢字串。 對於每個索引鍵/值組，按一下<b>新增專案</b>並輸入索引鍵和值。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 正文]</td> 
   <td> <p>以標準 JSON 物件的形式新增 API 呼叫的正文內容。</p> <p>注意：  <p>在 JSON 中使用條件陳述式 (例如 <code>if</code>) 時，請將引號放在條件陳述式的外面。</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

