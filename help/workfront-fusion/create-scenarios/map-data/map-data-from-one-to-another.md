---
title: 將資訊從一個模組對應到另一個模組
description: 對應是將模組的輸出，經過結構化成為項目後，指派至其他模組之輸入欄位的程序。
author: Becky
feature: Workfront Fusion
exl-id: 1e3f7729-f48e-451e-a90b-d680c9e3bcbc
TQID: 'https://experienceleague.adobe.com/wKSHupk1Gx2g7ydAOilpbfRnqu-TMY5W8zKEyKd8Slk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: cc160f0e8c2465b4f102b6d1755088335b2a9fe5
workflow-type: tm+mt
source-wordcount: '777'
ht-degree: 17%
---
# 將資訊從一個模組對應到另一個模組

對應是將模組的輸出指派至其他模組之輸入欄位的程序。

當您按一下欄位，可在其中插入從情境中的前一個模組輸出的值時，對應面板隨即顯示。

您也可以使用對應面板中函式和對應專案的任意組合，以及您鍵入的靜態文字，來建立公式。 這些元素可以彼此巢狀內嵌。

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

## 對應專案

當您連結兩個或多個模組來建立一系列模組後，每個模組都可以處理其前面的模組所輸出的專案值。

若要將輸出專案指派給模組的輸入欄位：

1. 按一下左側面板中的&#x200B;**[!UICONTROL 案例]**&#x200B;索引標籤。
1. Select是您要對應資料的情境。
1. 按一下情境上的任何位置，以輸入情境編輯器。
1. 按一下應處理先前一個或多個模組輸出的模組。
1. 在顯示的「模組設定」面板中，按一下您要使用先前模組輸出之專案值的欄位。

   對應面板隨即開啟。

1. （可選）若要搜尋對應面板中的特定欄位，請按一下對應面板搜尋列，然後輸入您要搜尋的字詞。 當欄位出現在清單中時，按一下該欄位。

   搜尋結果包含搜尋字詞，且不區分大小寫。
1. 若要選取作為收集要素的值，請按一下該收集旁的箭頭，然後在元素出現時選取元素。

   ![集合專案](/help/workfront-fusion/get-started-with-fusion/understand-fusion/assets/new-collection-dropdown.png)

1. 按一下對應面板中的專案以將其插入欄位中。

如需詳細資訊，請參閱[設定模組](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md)。


## 疑難排解

### 問題：對應面板中缺少專案

對應面板會顯示先前模組的輸出專案。 有時，此面板中可能會遺漏某些專案。 您可以在情境編輯器中執行缺少輸出的模組，然後對應面板可以在後續模組中包含這些專案。 確切的程式會因模組的型別而異。

* [即時觸發](#instant-trigger)
* [輪詢觸發程式](#polling-trigger)
* [其他模組](#other-modules)

#### 即時觸發

1. 在模組上按一下滑鼠右鍵，然後在顯示的功能表中按一下&#x200B;**[!UICONTROL 僅執行此模組]**。

   因為這是立即的觸發程式，所以會開始監視事件。

1. 建立模組正在觀看的事件。

   例如，如果模組是Workfront >監視事件模組，正在監視任務指派，請登入Workfront （以不是Fusion連線使用的使用者身分）並指派任務。

1. 當模組完成執行時，按一下模組上方的泡泡圖示，以探索其完整輸出。

   後續模組的對應面板現在包含模組輸出中的所有專案。

#### 輪詢觸發程式

1. 在模組上按一下滑鼠右鍵，然後在顯示的功能表中按一下&#x200B;**[!UICONTROL 僅執行此模組]**。
1. 如果沒有輸出，請按一下&#x200B;**[!UICONTROL 選擇開始位置]**&#x200B;並調整設定。
1. （視條件而定）如果沒有要處理的事件，請建立模組要監視的事件，並重複步驟2。

   例如，如果模組是監視任務指派的Workfront >觀看記錄模組，請登入Workfront （以不是Fusion連線使用的使用者身分）並指派任務，然後再次執行模組。

1. 當模組完成執行時，按一下模組上方的泡泡圖示，以探索其完整輸出。

   後續模組的對應面板現在包含模組輸出中的所有專案。

#### 其他模組

您可以選擇執行：

* 整個情境（或僅包含模組的部分）
* 單一模組

若要執行單一模組：

1. 在模組上按一下滑鼠右鍵，然後在顯示的功能表中按一下&#x200B;**[!UICONTROL 僅執行此模組]**。
1. 提供輸入專案的範例值，然後按一下[確定]。**&#x200B;**
1. 當模組完成執行時，按一下模組上方的泡泡圖示，以探索其完整輸出。

   後續模組的對應面板現在包含模組輸出中的所有專案。
