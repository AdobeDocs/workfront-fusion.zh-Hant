---
title: 新增路由器模組及設定路由
description: 路由器模組可讓您將流量分支至數個路由，並以不同方式處理每個路由中的資料。 路由器模組收到束後，會依照路由連結至路由器模組的順序，將其轉送至每個連線的路由。
author: Becky
feature: Workfront Fusion
exl-id: 8344cde4-df3e-4b72-9d10-46ff4b186400
TQID: 'https://experienceleague.adobe.com/ZKrvE8zGuVmfPCTMx7LZHw979aPLo89lARWejMCSETs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 4b14a6cb125a94f7ba571202caf3004cd28b32f0
workflow-type: tm+mt
source-wordcount: '1882'
ht-degree: 6%
---
# 新增路由器模組及設定路由

「路由器」模組可讓您將情境分支為數個路由，並以不同方式處理每個路由中的資料。 路由器模組收到束時，會依照路由連線到路由器模組的順序，將其轉送到每個連線的路由。

路由會循序處理，而非並行處理。 直到前一個路由完全處理完後，才會將束傳送到下一個路由。

>[!NOTE]
>
>Workfront Fusion正在將案例編輯器轉換為新體驗。 在此轉換期間，傳統體驗和新體驗皆可使用，而且您可以隨時在它們之間切換。 我們建議您使用新體驗。 如需詳細資訊，請參閱文章「情境編輯器」中的[新體驗和傳統體驗](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-editor.md#new-and-classic-experiences)。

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

## 將路由器模組新增至情境

您必須先新增路由器模組，才能設定路由。

* [將路由器模組新增至新體驗中的案例（建議）](#add-a-router-module-to-a-scenario-in-the-new-experience-recommended)
* [新增路由器模組至傳統體驗中的案例](#add-a-router-module-to-a-scenario-in-the-classic-experience)

### 將路由器模組新增至新體驗中的案例（建議）

1. 按一下左側面板中的&#x200B;**[!UICONTROL 案例]**&#x200B;索引標籤。
1. Select是您要新增路由器的情況。
1. 按一下情境上的任何位置，以輸入情境編輯器。
1. 將滑鼠停留在您要新增路由器的模組右邊緣上，然後按一下&#x200B;**[!UICONTROL [新增另一個模組]**]。 在開啟的清單中，選取&#x200B;**[!UICONTROL 內建]**&#x200B;類別，然後選取&#x200B;**[!UICONTROL 流量控制]** > **[!UICONTROL 路由器]**。

   或

   若要在兩個模組之間插入路由器模組，請在連線兩個模組的路徑上按一下滑鼠右鍵，然後選取&#x200B;**[!UICONTROL 新增路由器]**。

   ![在兩個模組之間新增路由器](assets/add-a-module-between-modules.png)

1. 將游標移至路由器的右邊緣並新增模組（類似於新增任何模組），以新增通往路由器的第一條路由。
1. 若要新增其他路由，請按一下路由器模組。 路由隨即出現。 視需要新增模組至此路由。

   您可以新增任意數目的路由。

1. 若要驗證路由的順序，請檢查每個路由的標籤。 「路由1」會先執行，然後執行「路由2」，依此類推。

   或

   按一下[控制]區域中的&#x200B;**自動對齊**&#x200B;圖示![自動對齊圖示](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/assets/auto-align-icon-new.png)。

   路由會依其執行順序排列。 最上層路由會先執行。

1. （選擇性）若要變更路由順序，請在路由器模組上按一下滑鼠右鍵，然後選取&#x200B;**排序路由**。 依照您希望路由執行的順序拖放路由。 路由會標示在路由器之後的第一個模組（路由的第一個模組）。
1. （選擇性）若要停用路由，請以滑鼠右鍵按一下從路由器導向該路由的路徑，然後選取&#x200B;**停用路由**。

   已停用的路由顯示從路由器到路由第一個模組的灰色點，並在標籤上顯示已停用的路由圖示![已停用的路由圖示](assets/disabled-route-icon.png)。

1. （選擇性且條件式）若要啟用已停用的路由，請按一下路由標籤上的已停用路由圖示![已停用路由圖示](assets/disabled-route-icon.png)。
1. 繼續[新增篩選器至新體驗](#add-a-filter-to-a-route-in-the-new-experience-recommended)中的路由。

### 新增路由器模組至傳統體驗中的案例

1. 按一下左側面板中的&#x200B;**[!UICONTROL 案例]**&#x200B;索引標籤。
1. Select是您要新增路由器的情況。
1. 按一下情境上的任何位置，以輸入情境編輯器。
1. 在案例編輯器中，按一下要在其後新增路由器的模組右側控制代碼，然後在顯示的模組清單中選取&#x200B;**[!UICONTROL 流量控制]** > **路由器**。

   ![連線路由](assets/connect-the-router-350x108.png)

   或

   若要在兩個模組之間插入路由器模組，請按一下連線兩個模組的路由下方的扳手圖示，然後從功能表中選取&#x200B;**[!UICONTROL 新增路由器]**。

   ![插入路由器](assets/insert-router-350x191.png)
1. 按一下路由器右邊的控點並新增模組（類似於新增任何模組），即可新增第一條路由至路由器。
1. 若要新增其他路由，請按一下路由器模組。 路由隨即出現。 視需要新增模組至此路由。

   您可以新增任意數目的路由。

1. 若要驗證路由的順序，請檢查每個路由的標籤。 「路由1」會先執行，然後執行「路由2」，依此類推。

   或

   按一下「自動對齊」圖示![自動對齊圖示](assets/auto-align.png)。

   路由會依其執行順序排列。 最上層路由會先執行。

1. （選擇性）若要變更路由順序，請在路由器模組上按一下滑鼠右鍵，然後選取&#x200B;**排序路由**&#x200B;以您希望路由執行的順序拖放路由。 路由會標示在路由器之後的第一個模組（路由的第一個模組）。

   ![訂購路線](assets/order-routes.png)

1. （選擇性）若要停用路由，請在路由器通往該路由的點上按一下滑鼠右鍵，然後選取&#x200B;**停用路由**。

   已停用的路由顯示從路由器到路由第一個模組的灰色點，並在標籤上顯示已停用的路由圖示![已停用的路由圖示](assets/disabled-route-icon.png)。

1. （選擇性且條件式）若要啟用已停用的路由，請按一下路由標籤上的已停用路由圖示![已停用路由圖示](assets/disabled-route-icon.png)。
1. 繼續[新增篩選器至傳統體驗](#add-a-filter-to-a-route-in-the-classic-experience)中的路由。

## 新增篩選器至路由

您可以在路由器模組後方的路由上放置篩選器，以篩選組合。 路由上的模組只會處理通過篩選器的組合。

如果資料經過一個以上路由的篩選，資料會由兩個路由處理。 頂端路由會先處理資料。

具有篩選器的路由器會在路由標籤上顯示篩選圖示![篩選圖示](assets/fusion-scenario-filter-icon.png)。

* [新增篩選器至新體驗中的路由（建議）](#add-a-filter-to-a-route-in-the-new-experience-recommended)
* [新增篩選器至傳統體驗中的路由](#add-a-filter-to-a-route-in-the-classic-experience)

### 新增篩選器至新體驗中的路由（建議）

1. 按一下左側面板中的&#x200B;**[!UICONTROL 案例]**&#x200B;索引標籤。
1. Select是您想要新增篩選器的情境。
1. 按一下情境上的任何位置，以輸入情境編輯器。
1. 在您要設定篩選的路徑上按一下左鍵。 這是路由器模組與路由的第一個模組之間的路徑。

   **[!UICONTROL 設定篩選器]**&#x200B;視窗會直接開啟。

1. 在顯示的面板的標籤欄位中，新增標籤。 此標籤會顯示在情境中。
1. 設定篩選條件。

   如需詳細資訊，請參閱[在情境中加入篩選器](/help/workfront-fusion/create-scenarios/add-modules/add-a-filter-to-a-scenario.md)。

   ![在路由上設定篩選器](assets/new-filter-specific-user.png)

1. 按一下&#x200B;**[!UICONTROL 確定]**&#x200B;以儲存篩選器設定。
1. （視條件而定）如果篩選器名稱太長而無法放入標籤，請將滑鼠指標暫留在標籤上以顯示整個名稱。

1. 繼續[在新體驗](#configure-a-fallback-route-in-the-new-experience-recommended)中設定遞補路由。

### 新增篩選器至傳統體驗中的路由

1. 按一下左側面板中的&#x200B;**[!UICONTROL 案例]**&#x200B;索引標籤。
1. Select是您想要新增篩選器的情境。
1. 按一下情境上的任何位置，以輸入情境編輯器。
1. 在您要設定篩選的路徑上按一下扳手圖示![扳手](assets/wrench-icon.png)。 這是路由器模組與路由的第一個模組之間的路徑。
1. Select **設定篩選器。**
1. 在顯示的面板的標籤欄位中，新增標籤。 此標籤會顯示在情境中。
1. 設定篩選條件。

   如需詳細資訊，請參閱[在情境中加入篩選器](/help/workfront-fusion/create-scenarios/add-modules/add-a-filter-to-a-scenario.md)。

1. 按一下&#x200B;**[!UICONTROL 確定]**&#x200B;以儲存篩選器設定。
1. （視條件而定）如果篩選器名稱太長而無法放入標籤，請將滑鼠指標暫留在標籤上以顯示整個名稱。

1. 繼續[在傳統體驗中設定遞補路由](#configure-a-fallback-route-in-the-classic-experience)。

## 設定遞補路由

遞補路由是在未傳遞任何篩選器至其他路由的任何組合上執行的路由。

遞補路由在標籤上顯示「遞補」。

您可以在篩選面板中啟用遞補路由。

* [在新體驗中設定遞補路由（建議）](#configure-a-fallback-route-in-the-new-experience-recommended)
* [在傳統體驗中設定遞補路由](#configure-a-fallback-route-in-the-classic-experience)

### 在新體驗中設定遞補路由（建議）

1. 按一下左側面板中的&#x200B;**[!UICONTROL 案例]**&#x200B;索引標籤。
1. Select是您要新增遞補路由的案例。
1. 按一下情境上的任何位置，以輸入情境編輯器。
1. 在您要設定篩選的路徑上按一下左鍵。 這是路由器模組與路由的第一個模組之間的路徑。

   **[!UICONTROL 設定篩選器]**&#x200B;視窗會直接開啟。

1. 在顯示的面板的標籤欄位中，新增標籤。 此標籤會顯示在情境中。
1. 啟用遞補路由核取方塊。

   ![遞補路由](assets/fallback-route-new.png)

1. 按一下&#x200B;**[!UICONTROL 確定]**&#x200B;以儲存篩選器設定。

遞補路由的標籤以綠色顯示&#x200B;**遞補**。

### 在傳統體驗中設定遞補路由

1. 按一下左側面板中的&#x200B;**[!UICONTROL 案例]**&#x200B;索引標籤。
1. Select是您要新增遞補路由的案例。
1. 按一下情境上的任何位置，以輸入情境編輯器。
1. 在您要設定篩選的路徑上按一下扳手圖示![扳手](assets/wrench-icon.png)。 這是路由器模組與路由的第一個模組之間的路徑。
1. Select **設定篩選器。**
1. 在顯示的面板的標籤欄位中，新增標籤。 此標籤會顯示在情境中。
1. 啟用遞補路由核取方塊。

   ![遞補路由](assets/fallback-route-350x260.png)

1. 按一下&#x200B;**[!UICONTROL 確定]**&#x200B;以儲存篩選器設定。

備援路由在路由器模組中標示為不同的箭頭：

![箭頭登入路由器](assets/arrow-sign-in-router-module-350x361.png)

## 摺疊路由器

>[!NOTE]
>
>此功能僅在新的案例編輯器體驗中可用。

在新的體驗中，您可以摺疊路由器以暫時隱藏其路由。 這在大型情況下相當實用。

1. 在案例編輯器中以編輯模式開啟案例。
1. 用滑鼠右鍵按一下要摺疊的路由器，然後選取&#x200B;**摺疊路由**

摺疊的路由器會顯示隱藏的路由和模組數目，包括任何隱藏警告或錯誤的嚴重性。

![摺疊式路由器](assets/fold-router.png)

摺疊路由器不會移除或停用任何專案。 搜尋、驗證、即時追蹤及執行歷程記錄會自動展開摺疊的路由器（當它們需要顯示路由器內部的模組時）。

摺疊狀態僅為您儲存，因此不會變更其他使用者的情境。 如需詳細資訊，請參閱[您自己的情境配置](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-editor.md#your-own-layout-of-a-scenario)。<!-- BECKY CHECK ME: The previous text said the folded state is saved with the scenario and works with undo and redo. The new handoff says folding is now saved only for the user and undo/redo do not apply to layout changes. Confirm the undo/redo part for folding. --> 當您檢閱案例執行時，一律會顯示完整的案例。

## 範例： `if/else`使用案例

>[!BEGINSHADEBOX]

遞補路由的典型使用案例是，如果符合條件，則使用一條路由繼續流程，如果不符合，則使用另一條路由。 與下列步驟相同：

在此範例中，第一個路由設定了篩選器。 這代表`if`元件。

![在路由](assets/new-filter-specific-user-unmarked.png)中設定篩選器

第二個路由設定為遞補路由。 這代表`else`元件。

![啟用遞補選項](assets/new-not-specific-user-unmarked.png)

>[!ENDSHADEBOX]
