---
title: 案例編輯器
description: 情境編輯器可讓您在視覺介面中建立和編輯情境。
author: Becky
feature: Workfront Fusion
exl-id: 47ccecf0-751c-4026-96a9-329c33cb6801
TQID: 'https://experienceleague.adobe.com/0NhWgeBcqYtVJ7XKqZ30O1lg3fKSs7YijEhhYBQ-jfg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 4b14a6cb125a94f7ba571202caf3004cd28b32f0
workflow-type: tm+mt
source-wordcount: '3658'
ht-degree: 3%
---
# 案例編輯器

情境編輯器可讓您在視覺介面中建立和編輯情境。

新的案例編輯器體驗：

![新情境編輯器](assets/scenario-editor-new.png)

傳統案例編輯器體驗

![案例編輯器](assets/scenario-editor.jpg)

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

## 全新和傳統體驗

Workfront Fusion正在將案例編輯器轉換為新體驗。 在此轉換期間，傳統體驗和新體驗皆可使用，而且您可以隨時在它們之間切換。 我們建議您使用新體驗。

新體驗包括：

* 重新設計的畫布，包含卡片樣式的模組、迷你地圖和縮放控制項。
* 新的情境編輯器控制項，包括尋找和取代、代碼片段及還原/重做。
* 詢問AI按鈕。
* 更新的聯結器選擇器，具有類別導覽及將我的最愛標示為內嵌的功能。
* 遵循外觀設定的深色模式。
* Designer設定，可讓您自訂畫布背景、連結樣式、文字大小等。
* 您自己的情境配置，可在不變更其他使用者的情境的情況下進行排列。
* 您可在模組瀏覽器中啟動的我的最愛。
* 您可於畫布上的任何位置新增附註。
* 摺疊路由器以隱藏路由的功能。
* [即時軌跡](/help/workfront-fusion/manage-scenarios/live-trail.md)，顯示實際執行情境的面板。
* 情景編輯器中現在內建了數個開發人員工具。
* 臨時偵錯記錄，您可以在情境設定中開啟此功能。
* 搜尋，可尋找常用面板動作的模組名稱、對應值、模組設定和篩選條件，以及鍵盤快速鍵。

若要在傳統體驗和新體驗之間切換：

1. 在情境編輯器中，在右上角找到&#x200B;**[!UICONTROL 嘗試新設計]**&#x200B;切換按鈕。
1. 按一下切換即可切換至新體驗。
1. 若要返回傳統體驗，請再次按一下切換按鈕。

切換時，場景會重新載入。 您的選擇會為使用者儲存，因此不會改變您的團隊成員看到的體驗。 切換不會變更案例本身。

如果您沒有看到切換，則可能是您的組織尚未可以使用新體驗。 請連絡您的Workfront Fusion管理員。

## 在新體驗中使用案例編輯器（建議）

* [開啟案例編輯器並新增模組：](#open-the-scenario-editor-and-add-a-module)
* [可用的案例編輯器動作](#available-scenario-editor-actions)

### 開啟案例編輯器並新增模組：

1. 按一下左側面板中的&#x200B;**[!UICONTROL 案例]** ![案例圖示](assets/scenarios-icon.png)。
1. 按一下預留位置模組，開啟應用程式和服務清單。
1. Select您要以開始使用的應用程式或服務：

   * 使用左側的面板依類別瀏覽（[!UICONTROL 我的最愛]、[!UICONTROL 所有應用程式]、[!UICONTROL Adobe Workfront]、[!UICONTROL Adobe Firefly Services]、[!UICONTROL Adobe Creative與內容]、[!UICONTROL Adobe Cloud Services]、[!UICONTROL Generative AI]或[!UICONTROL 內建]）。
   * 在搜尋方塊中輸入字詞以篩選清單。
   * 若要將聯結器新增至您的最愛，請將游標移至聯結器上，然後按一下聯結器旁的星形圖示。

   如需設定模組的詳細資訊，請參閱[設定模組](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md)。

### 可用的案例編輯器動作

* [編輯動作](#editing-actions)
* [排程](#scheduling)
* [控制項](#controls)
* [工具](#tools)
* [我的最愛](#favorites)
* [詢問AI](#ask-ai)
* [畫布導覽](#canvas-navigation)
* [畫布顯示](#canvas-display)
* [Designer設定](#designer-settings)
* [您自己的情境配置](#your-own-layout-of-a-scenario)
* [鍵盤快速鍵](#keyboard-shortcuts)

#### 編輯動作

這些動作可在熒幕上方使用，而非在底部工具列中使用。

![熒幕頂端](assets/top-bar-new.png)

| 動作 | 詳細資料 |
| ---------- | ---------- |
| 案例名稱 | 情境的名稱會顯示在畫面的左上方。 若要重新命名案例，請按一下名稱並輸入新名稱。 |
| 精簡檢視 | 將畫布上的模組縮小為小圖磚、格線變窄，以及長模組名稱換行而非截斷的檢視切換為顯示。 切換檢視不會重新載入情境。 系統只會儲存您的「緊密」檢視選項。 如需詳細資訊，請參閱[您自己的情境配置](#your-own-layout-of-a-scenario)。 |
| Designer設定 | 開啟「Designer設定」面板，自訂畫布外觀和情境的佈局方式。 如需詳細資訊，請參閱[Designer設定](#designer-settings)。 齒輪圖示位於&#x200B;**[!UICONTROL 壓縮檢視]**&#x200B;切換旁邊。 |
| 意見反應 | 傳送新體驗的意見反應。 此按鈕位於情境編輯器的右上角，在「緊密」檢視切換開關旁。 |
| 復原</br>![復原圖示](assets/undo-icon.png) | 復原最近的動作，最新的動作會先復原。 您只能從目前作業階段復原動作。 |
| 取消復原</br>![取消復原圖示](assets/redo-icon.png) | 重做最近的動作。 您只能重做目前工作階段的動作。 |
| 歷程記錄</br>![編輯歷程記錄圖示](assets/edit-history-icon.png) | 檢視此工作階段中所做變更的歷史記錄。 您也可以復原所有作業階段變更。 |

#### 排程

![排程面板](assets/new-scheduling-area.png)

| 動作 | 詳細資料 |
| ---------- | ---------- |
| 執行一次 | 執行一次在新設計中是僅限圖示。 將游標停留在圖示上以檢視&#x200B;**[!UICONTROL 執行一次]**&#x200B;工具提示。 在啟用案例之前，您可以在此測試執行案例，並確認案例能如預期般執行 |
| 啟用切換 | 啟用或停用您的情境。 啟用後，情境將根據其排程執行。 |
| 排程情境 | 依預設，具有輪詢觸發器的案例每15分鐘執行一次。 您可以定義已啟動案例執行的時間和頻率，以變更此專案。 輪詢的融合案例可以排程為每5分鐘執行一次。 如需詳細資訊，請參閱[排程情境](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)。 |

#### 控制項

您可能需要按一下「控制項」區域中的三點圖示，才能檢視其中的部分控制項。

![控制項面板](assets/controls-new.png)

| 動作 | 詳細資料 |
| ---------- | ---------- |
| 儲存 <p>![儲存圖示](assets/save-icon-new.png)</p> | <p>儲存您的情境後，三點選單底下將顯示新版本，以備您日後需要存取時使用。 先前儲存的案例版本可在建立下一個案例版本後的60天內使用。 </p><p>為了保留超過60天的案例版本歷史記錄以供稽核，我們建議將案例的藍圖儲存並封存到其他位置。</p> |
| 案例設定 <p>![案例設定圖示](assets/scenario-settings-icon-new.png)</p> | 情境設定面板包含情境的進階設定。 如需有關可用設定的詳細資訊，請參閱[設定案例設定](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md)。 不會保留每次執行的要求和回應詳細資料。 若要收集案例的定期執行，請開啟暫存偵錯記錄。 如需詳細資訊，請參閱[暫時的偵錯記錄檔](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#temporary-debug-logs)。 |
| 附註 <p>![筆記圖示](assets/notes-icon-new.png)</p> | 記錄情境。 其他使用者在情境中時可以檢視這些附註。 在新版Experience中，您可以將註記放在畫布上的任何位置，也可以使用此按鈕來顯示或隱藏所有註記。 如需詳細資訊，請參閱[將附註新增至情境](/help/workfront-fusion/create-scenarios/config-scenarios-settings/add-notes-to-scenario.md)。 |
| 自動對齊 <p>![自動對齊圖示](assets/auto-align-icon-new.png)</p> | 自動對齊案例中的模組。 間距是由[Designer設定](#designer-settings)中自動對齊的&#x200B;**[!UICONTROL 間距]**&#x200B;設定所設定。 自動對齊僅會變更您自己的版面，不會變更其他使用者看到的版面。 如需詳細資訊，請參閱[您自己的情境配置](#your-own-layout-of-a-scenario)。 |
| 搜尋 <p>![搜尋圖示](assets/search-modules-icon-new.png)</p> | 開啟搜尋（在Windows上按&#x200B;**Ctrl + K**&#x200B;或在Mac上按&#x200B;**⌘K**）。 搜尋會依名稱或ID尋找模組。 它也會尋找案例中的每個對應值、每個模組設定和每個篩選條件。 每個結果都會顯示找到相符專案的位置，例如&#x200B;_對應程式·核准識別碼_，並反白顯示相符的文字。 篩選器會列在其本身的區段中。 若要尋找每個使用值的位置，請貼上參照，例如`{{1.name}}`。 搜尋只會尋找該參考，而不會找到`{{21.name}}`或`{{1.names}}`。 按一下結果以開啟模組或篩選器。 相符的欄位會短暫反白並捲動到檢視中。 當您使用方向鍵移動篩選結果時，畫布會顯示篩選及其連線的兩個模組。<!-- BECKY CHECK ME: Search row rewritten from the 11/2/26 release note (fusion-2026-11-2.md) (renamed from 'Search modules' to 'Search'). The old text also said you can search by module type or application; the release note does not mention that, so I removed it. Confirm, and confirm the icon and the tool tip label. --> |
| 尋找並取代 <p>![尋找和取代圖示](assets/find-and-replace-icon-new.png)</p> | <p>在情境的模組中搜尋並取代變數、對應的值來源或連線。 使用標籤可以：</p><ul><li>在整個案例或一個模組中取代對應變數。</li><li>將參考從一個來源模組重新對應到另一個來源模組。</li><li>將連線從相同應用程式複製到一或所有相容的模組。</li></ul><p>在您進行變更之前，面板會預覽將受影響的模組。 在預覽中Select一列，移至畫布上的該模組。</p> <p>如需詳細資訊，請參閱[尋找和取代情境中的變數、來源和連線](/help/workfront-fusion/manage-scenarios/find-and-replace.md)。</p> |
| 程式碼片段 <p>![程式碼片段圖示](assets/snippets-icon-new.png)</p> | <p>程式碼片段是儲存為單位的案例區段。 若要建立模組，請選取模組並將其儲存為程式碼片段。 在「程式碼片段」面板中，您可以搜尋、標籤、預覽、釘選、排序及拖放程式碼片段，以及匯入和匯出程式碼片段。 您可以與團隊或組織共用代碼片段，或直接將副本傳送給其他使用者。 共用的程式碼片段會顯示在自己的標籤上。</p> <p>如需詳細資訊，請參閱[儲存及重複使用包含程式碼片段的案例區段](/help/workfront-fusion/create-scenarios/add-modules/use-snippets.md)。</p> |
| 說明流程 <p>![說明流程圖示](assets/explain-flow-icon-new.png)</p> | 檢視移動點顯示資料如何流經情境的動畫。 |
| 匯出Blueprint <p>![匯出Blueprint圖示](assets/export-blueprint-icon-new.png)</p> | 匯出目前案例的藍圖。 如需詳細資訊，請參閱[複製模組或案例](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md)。 |
| 匯出為Headless範本 <p>![匯出為Headless範本圖示](assets/export-as-headless-template-icon-new.png)</p> | 將情境匯出為Headless範本。 |
| 匯入Blueprint <p>![匯入Blueprint圖示](assets/import-blueprint-icon-new.png)</p> | 匯入先前匯出的情境藍圖。 如需詳細資訊，請參閱[複製模組或案例](/help/workfront-fusion/create-scenarios/add-modules/copy-modules-or-scenarios.md)。 |
| DevTool <p>![DevTool圖示](assets/devtool-icon-new.png)</p> | 使用DevTool，您可以檢查案例的所有手動執行、檢閱所有已執行的操作，並檢視每個已執行API呼叫的詳細資訊。 您可以檢視導致錯誤的模組、操作或單一回應，並運用該知識來調整您的案例。 如需詳細資訊，請參閱[偵錯案例](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md)。 |
| 先前版本 <p>![舊版圖示](assets/previous-version-icon-new.png)</p> | 檢視此情境的早期版本。 如需詳細資訊，請參閱[檢視和管理案例版本](/help/workfront-fusion/manage-scenarios/restore-a-scenario-version.md)。 |

#### 工具

![工具面板](assets/tools-new.png)

| 動作 | 詳細資料 |
| ---------- | ---------- |
| 流量控制 | 設定設定以控制資料流經情境的方式。 如需詳細資訊，請參閱[流量控制](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md)。 |
| 工具 | 工具區段包含數個可增強案例的實用模組。 如需詳細資訊，請參閱[工具](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md)。 |
| 文字剖析器 | 使用文字剖析器工具來剖析文字，以用於其他案例模組。 如需詳細資訊，請參閱[文字剖析器](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md)。 |

#### 我的最愛

![我的最愛面板](assets/favorites-new.png)

您可以使用「我的最愛」快速存取您經常使用的應用程式。

若要啟動應用程式：

1. 以滑鼠右鍵按一下畫布上的空白位置，然後選取&#x200B;**[!UICONTROL 新增模組]**&#x200B;以開啟模組瀏覽器。
1. Select是應用程式名稱旁的星號。

   星級應用程式會出現在模組瀏覽器頂端的&#x200B;**[!UICONTROL 我的最愛]**&#x200B;清單中，以及底部工具列的&#x200B;**[!UICONTROL 我的最愛]**&#x200B;區段中。

若要從您的最愛移除應用程式，請再次選取其星號。

| 動作 | 詳細資料 |
| ---------- | ---------- |
| 您最愛的應用程式 | 此處顯示您已啟動的應用程式。 |
| 新增我的最愛圖示 | 按一下此圖示可選取其他應用程式以新增至我的最愛區段。 |
| 「溢位」圖示 | 如果您有超過工具列所能容納數量的我的最愛，則會顯示一個溢位（三點）圖示，讓您能夠存取其餘的我的最愛。 |

請記住下列事項：

* 您有一個適用於所有組織的最愛清單。 它會在瀏覽器和裝置間追蹤您。
* 您可以啟動內建工具，例如「流量」控制和「工具」。 它們出現在模組瀏覽器的&#x200B;**[!UICONTROL 我的最愛]**&#x200B;清單中。 工具列已有按鈕可供使用。
* 僅存在於一個組織中的自訂應用程式，只會出現在您於該組織的最愛中。
* 您的最愛一開始是空的。 您在此變更前標示的我的最愛未移轉過來。

#### 詢問AI

![詢問AI按鈕](assets/ask-ai-new.png)

按一下&#x200B;**詢問AI**&#x200B;以開啟Adobe的AI助理。 根據您組織的AI設定，此選項可能無法使用。

#### 畫布導覽

![畫布導覽控制項](assets/canvas-navigation-new.png)

| 動作 | 詳細資料 |
| ---------- | ---------- |
| 放大/縮小 | 放大或縮小畫布檢視。 |
| 聚焦 | 返回熒幕上適合您整個情境的檢視。 |
| 迷你地圖 | 檢視整個情境的縮圖概觀。 迷你地圖會顯示您目前的檢視區。 在畫布內按一下，或按一下並拖曳，以在畫布周圍移動。 |

#### 畫布顯示

新畫布也會變更您工作時的情境外觀。

| 功能 | 詳細資訊 |
| ---------- | ---------- |
| 模組卡片 | 每個模組都是一張水準卡片，可顯示應用程式圖示、模組名稱、說明和模組ID。 路由器會顯示為精簡的分支圖磚，而指令會顯示為小型強調文字卡。 |
| 連結 | 模組之間的連結是彎曲的，並以顯示方向的箭頭結尾。 錯誤處理常式連結以虛線顯示。 |
| 模組狀態 | 綠色、黃色和紅色指示器會顯示每個模組的狀態。 |
| 縮放詳細資料 | 當您放大顯示卡片詳細資訊。 縮小顯示時，模組會簡化為圖示，讓您仍可看到整個情境。 |
| 摺疊路由器 | 在編輯模式中，您可以摺疊路由器以隱藏其路由。 如需詳細資訊，請參閱[摺疊路由器](/help/workfront-fusion/create-scenarios/add-modules/router-module.md#fold-a-router)。 |
| 深色模式 | 畫布會遵循Adobe偏好設定下的深色外觀設定，包括模組卡片、連結、面板、控制項和狀態資訊。 |
| 開啟模組或篩選器 | 當您開啟模組時，畫布不再移動。 相反地，模組會取得移動虛線外框。 當您開啟篩選器時，它在連線上的標籤會取得相同的大綱。 外框顏色會配合模組的顏色，並自動調整，使其在明暗模式下保持可見。 |
| 右側面板 | 模組設定、模組檢查、模組瀏覽器、尋找和取代、程式碼片段、[即時軌跡](/help/workfront-fusion/manage-scenarios/live-trail.md)以及要求和回應詳細資訊會在畫布右側的同一面板中開啟。 </br>若要調整面板大小，請拖曳其左邊緣使其變寬或變窄，或按兩下邊緣以回到預設寬度。 系統會記住您的寬度，包括您從其他瀏覽器登入時。 在較小的熒幕上，面板會自動配合視窗。 當面板最大化時，您無法變更其寬度。 |

#### Designer設定

Designer設定會變更新情境編輯器的外觀和行為。 您的設定會為您的使用者儲存，並套用至每個情境。 他們會在瀏覽器和裝置間追蹤您。 他們永遠不會改變情境或您的隊友所看到的內容。 在「歷史記錄」和「未完成執行」中檢視執行時，也可使用這些設定。

若要開啟Designer設定，請按一下&#x200B;**[!UICONTROL 壓縮檢視]**&#x200B;旁的齒輪按鈕。

![Designer設定圖示](assets/designer-settings-icon-new.png)

>[!NOTE]
>
>如果沒有看見此按鈕，表示貴組織尚未啟用此功能。

畫佈設定：

| 設定 | 詳細資訊 |
| ---------- | ---------- |
| [!UICONTROL 背景模式] | Select點、格線或無圖樣。 |
| [!UICONTROL 背景顏色] | Select預設為灰色、顯示為圓圈的七種顏色之一，或&#x200B;**[!UICONTROL 自訂顏色]**。 Workfront Fusion使用淺色或深色陰影來增加可讀性。 |
| [!UICONTROL 背景色調] | Select **[!UICONTROL Sweibly]**、**[!UICONTROL Normal]**&#x200B;或&#x200B;**[!UICONTROL Strong]**。 |
| [!UICONTROL 高對比度] | 開啟以增加畫布的對比。 |
| [!UICONTROL 迷你地圖] | 顯示或隱藏畫布右下角的迷你地圖。 |
| 拖曳時[!UICONTROL 靠齊格線] | 拖曳模組時將模組靠齊格點。 這需要點或格點背景模式。 |
| [!UICONTROL 顯示模組ID] | 在畫布上顯示每個模組的ID。 |

配置設定：

| 設定 | 詳細資料 |
| ---------- | ---------- |
| 自動對齊的[!UICONTROL 間距] | Select **[!UICONTROL 緊]**、**[!UICONTROL 正常]**&#x200B;或&#x200B;**[!UICONTROL 鬆動]**。 編輯時，畫布會立即重新排列。 否則，下次自動對齊時將會套用間距。 |
| [!UICONTROL 連結樣式] | <p>Select **[!UICONTROL 曲線]**&#x200B;或&#x200B;**[!UICONTROL 直線]**。 直連結具有圓角。</p><p>此設定不會顯示在EMS品牌體驗中，其中連結會顯示為一列點。</p> |
| [!UICONTROL 文字大小] | Select **[!UICONTROL Small]**、**[!UICONTROL Regular]**&#x200B;或&#x200B;**[!UICONTROL Large]**。 |

若要將所有設定恢復為原始值，請按一下Designer設定底部的&#x200B;**[!UICONTROL 「重設為預設值]**」。

#### 您自己的情境配置

在新體驗中，安排情境的方式僅為您儲存。 下列動作只會變更您自己的版面：

* 移動模組
* 自動對齊
* 開啟或關閉精簡檢視
* 摺疊或展開路由器

這些變更會自動儲存。 它們不會計為案例的變更、不會顯示未儲存的變更警告，也不會建立新的案例版本。 新增、移除和設定模組仍會變更每個人的情境。

請記住下列事項：

* 「復原」和「重做」適用於情境的變更，而非移動模組。
* 如果您對情境具有僅供檢視的存取權，您仍然可以開啟或關閉「壓縮」檢視，並自行摺疊路由器。 您需要編輯存取權才能移動模組。
* 歷史記錄和未完成執行會顯示情境的安排。
* 情境會在您離開時的縮放層級和位置在相同瀏覽器中重新開啟。

##### 共用您的版面

Designer設定的&#x200B;**[!UICONTROL 我的配置]**&#x200B;區段有下列選項：

| 選項 | 詳細資訊 |
| ---------- | ---------- |
| [!UICONTROL 將此設定為預設配置] | 將您的排列儲存為情境的預設版面，使用者在安排情境本身之前都會看到預設版面。 這也會儲存情境。 您需要該情境的編輯存取權。 |
| [!UICONTROL 重設為共用配置] | 捨棄您的排列並顯示情境的預設配置。 只有在您自行安排情境後，才會出現此選項。 |

##### 預設配置的所有者

最近選取&#x200B;**[!UICONTROL 將此設定為預設配置]**&#x200B;的使用者擁有預設配置。 這通常是建立情境的使用者。 當擁有者移動模組時，每個人的預設版面配置都會變更。 **[!UICONTROL 我的配置]**&#x200B;區段會告訴所有者：「您設定此情境的預設配置，所以您的變更會為每個人更新它。」

傳統體驗一律會顯示預設版面。

#### 鍵盤快速鍵

這些捷徑可協助您在面板中工作，而不需移動滑鼠。

| 捷徑(Mac / Windows) | 作用 |
| ---------- | ---------- |
| **⌘Enter** / **Ctrl + Enter** | 確認開啟的面板（與&#x200B;**確定**&#x200B;相同）。 在您輸入時有效。 沒有開啟面板，只會執行案例一次。 |
| **Esc** | 關閉開啟的面板而不儲存。 如果對映面板已開啟，則僅關閉該面板。 |
| **⌥←** / **⌥→** (Mac)，**Alt + ←** / **Alt + →** (Windows) | 確認面板並開啟上一個或下一個模組。 也可用作面板標頭中的&#x200B;**&#39; &#39;**&#x200B;按鈕。 當游標不在文字欄位中時運作。 |
| **⌘Shift + Enter** / **Ctrl + Shift + Enter** | 確認已開啟的面板，然後執行情境一次。 如果面板發生錯誤，則不會執行任何動作。 |
| **⌘K** / **Ctrl + K** | 開啟搜尋。 |
| **?** | 顯示所有案例設計工具捷徑的清單。 也可從&#x200B;**鍵盤快速鍵**&#x200B;下的3點功能表取得。 |

* 寬面板會在底部顯示確認和取消捷徑的提醒。
* **執行一次**&#x200B;和&#x200B;**儲存**&#x200B;按鈕的工具提示中會顯示其捷徑。
* 當您移至下一個或上一個模組，且隱藏在面板後或熒幕外時，畫布移動足以顯示它。

## 使用傳統體驗中的案例編輯器

* [開啟案例編輯器並新增模組： (Classic)](#open-the-scenario-editor-and-add-a-module-classic)
* [可用的案例編輯器動作（傳統）](#available-scenario-editor-actions-classic)

### 開啟案例編輯器並新增模組： (Classic)

1. 按一下左側面板中的&#x200B;**[!UICONTROL 案例]** ![案例圖示](assets/scenarios-icon.png)。
1. 按一下問號圖示![問號圖示](assets/question-mark-full-size.png)，然後尋找並按一下您要開始使用的應用程式或服務。 如需設定模組的詳細資訊，請參閱[設定模組](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md)。

### 可用的案例編輯器動作（傳統）

* [執行您的案例（傳統）](#run-your-scenario-classic)
* [排程（傳統）](#scheduling-classic)
* [控制項（傳統）](#controls-classic)
* [工具（傳統）](#tools-classic)
* [我的最愛（傳統）](#favorites-classic)

#### 執行您的案例（傳統）

![執行案例按鈕](assets/run-your-scenario.png)

| 動作 | 詳細資料 |
|----------|----------|
| 測試執行情境 | 在啟用情景之前，請驗證情景是否以您預期的方式執行。 一旦啟用，情境將會根據其排程執行。 如果一切未如預期般執行，請參閱[新增錯誤處理](/help/workfront-fusion/create-scenarios/config-error-handling/error-handling.md)以瞭解如何處理錯誤。 |

#### 排程（傳統）

![排程面板](assets/scheduling-scenario-editor.png)

| 動作 | 詳細資料 |
| ---------- | ---------- |
| 排程情境 | 依預設，一個案例每15分鐘執行一次。 您可以定義已啟動案例執行的時間和頻率，以變更此專案。 融合情境可以排程為每5分鐘執行一次。 如需詳細資訊，請參閱[排程情境](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)。 |

#### 控制項（傳統）

您可能需要按一下「控制項」區域中的三點圖示，才能檢視其中的部分控制項。

![控制項面板](assets/controls-editor-scenario.png)

| 動作 | 詳細資料 |
| ---------- | ---------- |
| 儲存 <p>![儲存圖示](assets/save-icon.png)</p> | <p>儲存您的情境後，三點選單底下將顯示新版本，以備您日後需要存取時使用。 先前儲存的案例版本可在建立下一個案例版本後的60天內使用。 </p><p>為了保留超過60天的案例版本歷史記錄以供稽核，我們建議將案例的藍圖儲存並封存到其他位置。</p> |
| 案例設定 <p>![案例設定圖示](assets/scenario-settings-icon.png)</p> | 情境設定面板包含情境的進階設定。 如需有關可用設定的詳細資訊，請參閱[設定案例設定](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md)。 |
| 附註  <p>![筆記圖示](assets/notes-icon.png)</p> | 記錄情境。 其他使用者在情境中時可以檢視這些附註。 |
| 自動對齊 <p>![自動對齊圖示](assets/auto-align-icon.png)</p> | 自動對齊案例中的模組。 |
| 搜尋模組 <p>![搜尋模組](assets/search-modules-icon.png)  </p> | 輸入搜尋字詞以尋找模組，然後按一下要帶到該模組的搜尋結果。 您可以依模組名稱、ID、型別或應用程式來搜尋。 |
| 說明流程  <p>![說明流程圖示](assets/explain-flow-icon.png) </p> | 檢視移動點顯示資料如何流經情境的動畫。 |
| DevTool <p>![DevTool圖示](assets/devtool-icon.png)</p> | 使用DevTool，您可以檢查案例的所有手動執行、檢閱所有已執行的操作，並檢視每個已執行API呼叫的詳細資訊。 您可以檢視導致錯誤的模組、操作或單一回應，並運用該知識來調整您的案例。 如需詳細資訊，請參閱[偵錯案例](/help/workfront-fusion/manage-scenarios/debug-a-scenario.md)。 |
| 匯出Blueprint  <p>![匯出Blueprint圖示](assets/export-blueprint-icon.png) </p> | 匯出目前案例的藍圖。 |
| 匯出為Headless範本  <p>![匯出為Headless範本圖示](assets/export-as-headless-template-icon.png) </p> | 將情境匯出為Headless範本。 |
| 匯入Blueprint  <p>![匯入Blueprint圖示](assets/import-blueprint-icon.png) </p> | 匯入先前匯出的情境藍圖。 |
| 先前版本  <p>![舊版圖示](assets//previous-version-icon.png) </p> | 檢視此情境的早期版本。 |

#### 工具（傳統）

![工具面板](assets/tools-scenario-editor.png)

| 動作 | 詳細資料 |
| ---------- | ---------- |
| 流量控制 | 設定設定以控制資料流經的方式。 如需詳細資訊，請參閱[流量控制](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/flow-control.md)。 |
| 工具 | 工具區段包含數個可增強案例的實用模組。 如需詳細資訊，請參閱[工具](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md)。 |
| 文字剖析器 | 使用文字剖析器工具來剖析文字，以用於其他案例模組。 文字剖析器不需要連線。 如需詳細資訊，請參閱[文字剖析器](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/text-parser.md)。 |

#### 我的最愛（傳統）

![我的最愛面板](assets/favorites-scenario-editor.png)

您可以使用我的最愛圖示來新增您經常使用的模組。

