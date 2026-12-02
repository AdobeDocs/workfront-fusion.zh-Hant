---
title: 資料結構
description: 資料結構是一份檔案，詳細說明要傳輸至Adobe Workfront Fusion的資料格式。 根據此檔案，案例編輯器能夠確定哪個模組傳回或接收哪種資料。 資料結構檔案最常用於序列化/剖析資料格式，例如JSON、XML、CSV等。
author: Becky
feature: Workfront Fusion
exl-id: 93abf8a5-a3a1-448e-834b-1cc81b88036b
TQID: 'https://experienceleague.adobe.com/e8cGFEEP3-wxExVZNNRG8bf-6CbpN56xGTGbHSV6MVg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 0af92f493d112c77e38ceab1cf131405def57c68
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 13%
---
# 資料結構

資料結構是一種檔案或模式，詳細說明了Adobe Workfront Fusion中正在處理的資料格式。 根據此檔案，案例編輯器能夠確定哪個模組傳回或接收哪種資料。 資料結構檔案最常用於序列化/剖析資料格式，例如JSON、XML、CSV等。

您可以從「資料結構」頁面，或在需要資料結構規格的模組設定中，建立資料結構。

支援的資料型別在[資料型別](/help/workfront-fusion/references/mapping-panel/data-types/item-data-types.md)文章中有說明。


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
   <p>如果您的組織擁有 Select 或 Prime Workfront 封裝，但不包括 Workfront Automation and Integration，則您的組織必須購買 Adobe Workfront Fusion。</p>
   </td> 
  </tr>
 </tbody> 
</table>

若要詳細了解此表格中的資訊，請參閱[&#128279;](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)文件中的存取權要求。

+++

## 檢視及管理資料結構

「資料結構」頁面會列出您的小組擁有的資料結構。 對於每個結構，清單都會顯示結構的名稱、其ID，以及是否啟用Strict模式。

若要檢視及管理資料結構，請執行下列動作：

1. 按一下左側面板中的&#x200B;**[!UICONTROL 資料結構]**。
1. （選擇性）若要建立資料結構，請按一下&#x200B;**建立資料結構**。

   如需建立資料結構的說明，請參閱「建立及管理資料存放區」一文中的[設定資料結構](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure)。
1. （選擇性）若要在清單中找出資料結構，請在&#x200B;**[!UICONTROL 搜尋]**&#x200B;欄位中輸入其名稱或ID。
1. （選擇性）若要只顯示已啟用或停用Strict模式的結構，請按一下&#x200B;**Strict**&#x200B;欄標題中的下拉式清單，然後選取您要篩選的Strict狀態，以篩選清單。
1. （選擇性）若要檢視結構的欄位和巢狀內容，請按一下該結構的&#x200B;**[!UICONTROL 檢視結構]**。
1. （選擇性）若要檢視使用結構的位置，請按一下該結構的&#x200B;**[!UICONTROL 檢視相依專案]**。

   會列出參照結構的資料儲存和案例。 按一下資料存放區或情境以開啟它。

1. （選擇性）若要變更結構的欄位或「嚴格」設定，請按一下該資料結構旁的核取記號，然後按一下畫面底部列中的&#x200B;**「編輯**」。

   如果現有資料儲存或案例可能受此變更影響，儲存前會出現警告。

1. （選擇性）若要刪除結構，請按一下該資料結構旁的核取記號，然後按一下畫面底部列中的&#x200B;**[刪除]。**

   * 您無法刪除資料存放區使用的結構。
   * 如果案例使用結構，則會出現警告。 若要繼續，請仍然選取&#x200B;**[!UICONTROL 刪除]**。
   * 如果Fusion無法檢查結構是否正在使用中，它不會刪除結構。

1. （選擇性）若要一次刪除數個結構，請按一下您要刪除之資料結構旁的核取記號，然後按一下畫面底部列中的&#x200B;**刪除**。

   Fusion會略過無法刪除的結構。 完成後，摘要會列出已刪除的內容、已略過的內容以及失敗的內容。

## 資料結構產生器

您不一定要建立資料結構。 Workfront Fusion可從現有資料產生資料結構。 您提供資料範例，然後產生器就會根據該資料範例自動建立資料結構。 之後，您可以視需要手動修改建立的資料結構。

若要產生資料結構，請參閱[在資料存放區中設定資料結構](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure)。

![資料結構產生器](assets/data-structure-generator-350x341.jpg)
