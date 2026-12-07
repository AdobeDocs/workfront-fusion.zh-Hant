---
title: 彙總模組
description: 彙總器模組是一種模組，旨在將數個資料套件合併為單一套件組合。
author: Becky
feature: Workfront Fusion
exl-id: 93cde0d0-4013-463a-b19c-d58180632739
TQID: 'https://experienceleague.adobe.com/O99Y6rWAQUUaO20Ts2T87ZaDUayi6I5ZWsyKKqOyONw'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '834'
ht-degree: 10%
---
# [!UICONTROL 彙總]模組

彙總器模組是將數個資料套件合併至單一套件的模組。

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
   <td role="rowheader">產品</td> 
   <td>
   <p>如果您的組織擁有 Select 或 Prime Workfront 封裝，但不包括 Workfront Automation and Integration，則您的組織必須購買 Adobe Workfront Fusion。</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

若要詳細了解此表格中的資訊，請參閱[&#128279;](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)文件中的存取權要求。

+++

## [!UICONTROL 彙總]模組總覽

執行[!UICONTROL 彙總]模組時，它會執行下列動作：

* 從單一來源模組的作業累積所有組合。
* 輸出單一組合，其陣列包含每個累積組合一個專案。 陣列專案的內容取決於特定的[!UICONTROL 彙總]模組及其設定。

下圖顯示[!UICONTROL 彙總]模組的典型設定：

![陣列彙總](assets/array-aggregator.png)

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td> <p>[!UICONTROL Source模組]</p> </td> 
   <td> <p>套件組合彙總開始的模組。 來源模組通常是輸出一系列組合的疊代器或搜尋模組。</p><p>當您設定彙總器的來源模組（並關閉彙總器的設定）時，來源模組與彙總器模組之間的路由會以灰色區域包圍，以便您可以清楚看到彙總的開始與結束。 
   </p> <p>如需迭代器的詳細資訊，請參閱<a href="/help/workfront-fusion/references/modules/iterator-module.md" class="MCXref xref">[!UICONTROL Iterator]模組</a>。</p> 
   <p>如需搜尋模組的詳細資訊，請參閱模組概觀中的<a href="/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#search-modules" class="MCXref xref">搜尋模組</a>。</p> </td> 
  </tr> 
  <tr> 
   <td> <p>[!UICONTROL 目標結構型別]</p><p>（僅適用於[!UICONTROL 陣列彙總]模組。）</p> </td> 
   <td> <p> 彙總資料的目標結構。 預設選項[!UICONTROL 自訂]可讓您選擇應彙總至[!UICONTROL 陣列彙總]之輸出套件組合的<code>Array </code>專案的專案：</p> <p> <img src="assets/output-bundle-array-item.png"> </p> <p>在[!UICONTROL 陣列彙總]模組之後連線更多模組，並返回彙總模組的設定後，[!UICONTROL 目標]結構型別下拉式功能表將包含下列所有模組及其欄位：「集合陣列」型別。 <p>在此範例中，[!DNL Slack] &gt;[!UICONTROL 建立訊息]模組的[!UICONTROL 附件]欄位會出現在「陣列彙總&gt;目標結構型別」欄位中。 </p> <p> <img src="assets/array-aggregator-slack.png"> </p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL 彙總欄位]</td> 
   <td>您要包含在彙總模組輸出中的欄位。</td> 
  </tr> 
  <tr> 
   <td> <p>[!UICONTROL Group by]</p> </td> 
   <td> <p>使用「分組依據」欄位，您可以定義包含一或多個對應專案的運算式。 接著，彙總的資料會依運算式的值分隔為「群組」。 每個群組都會輸出為個別的組合，包含索引鍵和資料陣列。 透過將結果分組，您可以在後續模組中使用該索引鍵作為篩選器。</p>
   <p>每個組合都包含兩個專案：</p> 
    <ul> 
     <li><code>Key</code>：您分組依據的值。</li> 
     <li><code>Array</code>：來自公式評估為<code>Key</code>值的套裝的彙總資料。</li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td> <p>在空白彙總後停止處理</p> </td> 
   <td> <p>根據預設，即使沒有套件組合達到[!UICONTROL 彙總]模組（例如，因為它們已從包含彙總的路徑中篩選掉），[!UICONTROL 彙總]模組也會輸出彙總的結果。 如果選項[!UICONTROL Stop processing after an empty aggregation]已啟用，[!UICONTROL Aggregator]模組就不會在沒有輸入套件組合時產生任何輸出套件。 相反地，流程會停止。</p> </td> 
  </tr> 
 </tbody> 
</table>

>[!NOTE]
>
>[!UICONTROL 彙總]模組不會輸出來源模組與[!UICONTROL 彙總]模組之間模組產生的組合。 在[!UICONTROL 彙總]之後，流程中的模組無法存取這些組合。 如果您需要來源模組與[!UICONTROL 彙總程式]模組之間的模組所輸出的任何套件組合資料，請務必在[!UICONTROL 彙總程式]模組的設定（例如[!UICONTROL 陣列彙總程式]模組設定中的[!UICONTROL 彙總欄位]欄位）中包含指定專案。


如需彙總器如何減少案例呼叫次數的詳細資訊，請參閱加速案例文章中的[迭代器和彙總](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#iterator-and-aggregator)。

## 彙總如何運作的範例案例

此範例案例顯示如何壓縮所有電子郵件附件，以及將ZIP上傳至[!DNL Dropbox]。

![Dropbox封存範例](assets/dropbox-archive.png)

下列案例顯示如何：

* 第一個模組會監視信箱是否有傳入電子郵件。 [!UICONTROL 電子郵件] >[!UICONTROL 觀看電子郵件]觸發器會輸出含有專案`Attachments[]`的組合，該專案是包含所有電子郵件附件的陣列。

* 第二個模型會逐一迭代電子郵件的附件： [!UICONTROL 電子郵件] >[!UICONTROL 迭代附件]迭代器會逐一從`Attachments[]`陣列中取得專案，然後以個別的套件組合進一步傳送它們。

* 第三個模組是彙總。 它會彙總[!UICONTROL 電子郵件] >[!UICONTROL 重複附件]模組輸出的組合。 [!UICONTROL 封存] >[!UICONTROL 建立封存彙總]會累積它收到的所有組合，並輸出包含ZIP檔案的單一組合。

* 最後一個模組會將產生的ZIP檔案上傳至[!DNL Dropbox]。[!DNL Dropbox] > [!UICONTROL 上傳檔案]從[!UICONTROL 封存] > [!UICONTROL 建立封存]模組並上傳至[!DNL Dropbox]取得ZIP檔案。



以下是[!UICONTROL 封存] > [!UICONTROL 建立封存]彙總的範例設定：

![建立封存](assets/archive-create-an-archive.png)
