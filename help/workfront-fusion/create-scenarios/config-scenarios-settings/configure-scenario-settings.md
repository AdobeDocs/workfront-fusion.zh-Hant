---
content-type: reference
title: 設定情境設定
description: 您可以在「情境設定」面板中設定情境的特定設定。
author: Becky
feature: Workfront Fusion
exl-id: 105e3d39-b0ef-4c22-901d-fb4f29e685a9
TQID: 'https://experienceleague.adobe.com/3EtKXHUMeJ7FL9pEJpYVpT59fvnlyeC1BMpMK2KGD6M'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2005'
ht-degree: 4%
---
# 設定情境設定

您可以在「情境設定」面板中設定情境的特定設定。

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

## 開啟案例設定

* [在新體驗中開啟案例設定（建議）](#open-the-scenario-settings-in-the-new-experience-recommended)
* [在傳統體驗中開啟情境設定](#open-the-scenario-settings-in-the-classic-experience)

### 在新體驗中開啟案例設定（建議）

1. 按一下左側面板中的&#x200B;**情境**。
1. 尋找您想要的情境，然後按一下名稱。
1. 按一下情境上的任何位置以輸入情境編輯器。
1. 按一下控制項區域中的&#x200B;**情境設定**&#x200B;圖示![情境設定圖示](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/assets/scenario-settings-icon-new.png)。

   您可能需要先按一下「控制項」區域中的三個點圖示才能檢視。

   在顯示的[!UICONTROL 情境設定]面板中，您可以設定情境的各種進階設定。
1. 視需要啟用或停用案例設定。 請參閱下方的[案例設定選項](#scenario-settings-options)。

### 在傳統體驗中開啟情境設定

1. 按一下左側面板中的&#x200B;**情境**。
1. 尋找您想要的情境，然後按一下名稱。
1. 按一下情境上的任何位置以輸入情境編輯器。
1. 按一下頁面左下角附近的齒輪圖示。

   ![案例設定](assets/scenario-settings-350x221.png)

   在顯示的[!UICONTROL 情境設定]面板中，您可以設定情境的各種進階設定。
1. 視需要啟用或停用案例設定。 請參閱下方的[案例設定選項](#scenario-settings-options)。

## 案例設定選項

### 說明

您可以在此輸入情境的說明，此說明將顯示在「情境」清單中。 說明上限為240個字元。

按一下&#x200B;**[!UICONTROL 使用AI描述]**，讓AI根據情境的模組和組態自動為您產生情境描述。

### [!UICONTROL 循序處理]

此選項會強制所有執行按順序進行，並且主要與Webhook和未完成執行相關。

啟用循序處理時，將停用案例的平行執行。

**即時Webhook**：如果將Webhook觸發程式設定為`instant`且已啟用「循序處理」，則所有即時Webhook裝載都會依其到達的順序排入佇列並進行處理。 以精確順序處理來自外部系統的事件時，這會很有用。

>[!NOTE]
>
>在下一個裝載開始之前，每個裝載都會經過處理，因此會有自動處理延遲。

循序處理將案例限製為一次一個背景工作，這會減慢其速度。 如需詳細資訊，請參閱加速案例一文中的[循序處理](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-processing)。

**未完成的執行**：如果同時啟用「未完成的執行」，如果案例執行期間發生錯誤，則案例會暫停。 接著會發生下列其中一項：

* 如果「循序處理」選項為&#x200B;**已啟用**，Workfront Fusion會停止處理預先存在的序列，直到解決所有未完成的執行為止。
* 如果循序處理選項為&#x200B;**已停用**，則情境會根據其排程繼續執行，並伴隨重複嘗試重新執行未完成的執行。

  如需不完整執行的詳細資訊，請參閱[檢視並解決不完整的執行](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md)。

  >[!NOTE]
  >
  >循序處理可能會導致案例的執行延遲。 如果在即時案例觸發或排程案例設定為執行時，佇列中仍有未完成的執行，則該案例將在佇列中的所有執行完成後執行。
  >
  >如果您的案例不需要循序處理，建議您停用循序處理選項。

  如需排程的詳細資訊，請參閱[排程情境](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)。

### 資料是機密的

執行案例後，您可以預設顯示案例中模組處理哪些資料的相關資訊。 如果您不想儲存此資訊，請啟用[!UICONTROL 資料是機密的]選項。

>[!IMPORTANT]
>
>如果啟用此選項，可能很難解決執行案例期間可能發生的錯誤。

### [!UICONTROL 允許儲存未完成的執行]

此選項可決定Adobe Workfront Fusion在執行案例期間發生錯誤時的執行方式。 啟用此選項後，情境會暫停並移至不完整的執行資料夾。 這可讓您修正問題，並從情景停止的地方繼續執行。 如果停用此選項，案例執行會停止並開始倒回階段。

如需不完整執行的詳細資訊，請參閱[檢視並解決不完整的執行](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md)。

### 啟用資料遺失

此選項與在Workfront Fusion無法將套件儲存至未完成執行佇列（例如，由於缺少可用空間）時啟用資料遺失有關。 啟用此選項後，資料會遺失，以防止整體案例執行中斷。 當最高優先順序為連續執行，而傳入的錯誤資料並非很重要時，這個用法很有用。

除此之外，在執行案例時，模組有時可能會遇到大於最大允許大小的檔案。 在此情況下，Workfront Fusion會根據[!UICONTROL 啟用資料遺失]選項的設定進行，並顯示警告訊息。

如需不完整執行的詳細資訊，請參閱[檢視並解決不完整的執行](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md)。

如需檔案大小上限的詳細資訊，請參閱[Fusion效能護欄](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#files)。

如需有關警告的詳細資訊，請參閱[錯誤型別](/help/workfront-fusion/references/errors/error-processing.md)。

### [!UICONTROL 自動認可]

[!UICONTROL 自動認可]設定會套用至交易，並定義案例的處理方式。 新案例的預設值為開啟此設定。

* **於：**&#x200B;每個模組的認可階段會在該模組的作業階段完成後立即開始。 資料會立即認可，且在發生錯誤時無法還原。
* **關閉：**&#x200B;在案例中所有模組的作業階段完成之前，不會發生認可。

並非每個模組都支援交易性。 只有標示為「ACID」的模組才支援交易。

當您需要所有模組在認可任何變更之前都成功時，請關閉[!UICONTROL 自動認可]。 例如，當後續模組中的失敗應復原先前模組所做的變更時，請將其關閉。

若要瞭解認可設定如何影響失敗的執行，請參閱[[!UICONTROL 認可觸發程式最後]](#commit-trigger-last)及[[!UICONTROL 允許儲存未完成的執行]](#allow-storing-of-incomplete-executions)。

### [!UICONTROL 最後認可觸發程式]

[!UICONTROL 認可觸發程式最後]個設定會控制觸發程式模組認可的時間。 新案例的預設值為開啟此設定。

* **於：**&#x200B;觸發程式只會在其他案例執行成功後認可。 如果模組失敗，則觸發器不會認可，因此會在下次執行時再次擷取失敗的專案。
* **關閉：**&#x200B;觸發程式在執行中較早認可。 稍後在執行中失敗的專案可能會略過，恕不另行通知。

除非您有特定原因要關閉[!UICONTROL 認可觸發程式，否則請保持最後]開啟。 例如，在重新處理失敗的專案時，將其關閉，會導致重複的副作用。

### 最大週期數

>[!NOTE]
>
>您必須啟用&#x200B;**顯示進階設定**&#x200B;核取方塊才能檢視此選項。


如果您想要避免與協力廠商服務的連線中斷，並確保所有記錄都會在單一案例執行內處理，設定更多週期可能相當實用。

* 如果案例以輪詢觸發器開始，設定會定義案例執行期間允許的最大週期數。

  如需輪詢觸發器的詳細資訊，請參閱文章模組概觀中的[輪詢觸發器](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#polling-triggers)。

* 如果案例從立即觸發器開始，設定會被忽略，並且在單一案例執行期間處理所有待處理事件，每個週期一個事件。

  如需即時觸發器的詳細資訊，請參閱文章模組概觀中的[即時觸發器](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#instant-triggers)。

* 如果案例不是以觸發器（即時/輪詢）開始，則一律執行指定的最大週期數。

>[!BEGINSHADEBOX]

**範例：** Workfront > [!UICONTROL 觀看記錄]觀看新問題，而Workfront >[!UICONTROL 轉換物件]會將新要求轉換為專案，並指派適當的範本。

![案例設定](assets/new-scenario-settings-ex-1.png)

[!UICONTROL 更多週期]設定只會在您排程情境執行時套用。 當您使用[!UICONTROL 執行一次]按鈕時，會考慮循環設定。

#### 最大循環數設為1 （預設）

![最大週期數](assets/new-max-number-cycles.png)

Workfront >監看記錄模組中的最大週期數設為`10`。
如果向Workfront提交100個請求，且「最大週期數」欄位設為10，則在執行一個案例後會有90個檔案未處理。 接下來10個檔案會在下一個排程案例執行中處理。

#### 最大循環數設為10

Workfront >監看記錄模組中的最大週期數設為`10`。

如果將100個檔案新增到Dropbox資料夾，且「最大循環數」選項設為10，則會在第一個週期內處理10個檔案、在第二個週期內處理下一個10個檔案、在第三個週期內處理下一個10個檔案，以此類推，直到處理完所有檔案為止。

所有檔案會在1個案例執行內處理。

您可以在「案例詳細資訊」頁面的「歷史記錄」區域中檢視已執行的週期。

如需此頁面的詳細資訊，請參閱[案例詳細資料](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-details.md)。

>[!ENDSHADEBOX]

如需使用具有循序處理的最大週期數來控制案例執行速度的資訊，請參閱加速案例一文中的[循序批次](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-batching)。

### 連續錯誤數

定義停用情境執行之前的連續執行嘗試次數上限（不包括`DataError`、`DuplicateDataError`、`ModuleTimeoutError`和`ConnectionError`）。

如需錯誤的詳細資訊，請參閱[錯誤型別](/help/workfront-fusion/references/errors/error-processing.md)。

>[!NOTE]
>
>如果案例以立即觸發器開始，則會忽略設定，並在發生第一個錯誤後立即停用案例。

### 警告時通知/發生錯誤時通知/情況停用時通知

若要設定通知型別的案例層級覆寫，請核取或取消核取通知型別旁的方塊。

如需通知設定的相關資訊，包括案例層級覆寫，請參閱[設定通知選項](/help/workfront-fusion/set-up-and-manage-workfront-fusion/set-up-and-manage-orgs-and-teams/set-up-orgs-teams-and-users/set-team-notification-options.md)。

### 暫存偵錯記錄

>[!NOTE]
>
>* 只有在新的案例設計工具中，而且您的組織已啟用此功能時，才能使用暫時的偵錯記錄檔。
>* 變更設定需要編輯情境的許可權。

不會針對每個排程或觸發的執行保留請求和回應詳細資料，因為它們會佔用大量儲存空間。 執行一次，一律會保留這些值。

若要收集案例定期執行的要求和回應詳細資料，請選擇收集要求的時間：

* 在接下來的1小時
* 在接下來的1天
* 下次執行
* 在接下來的10個回合中

此變更立即生效。 您不需要儲存情境。

當暫存偵錯記錄檔開啟時，設定會顯示其持續開啟的時間或剩餘的執行次數。 若要在此之前停止收集要求與回應詳細資料，請按一下[關閉]。**&#x200B;**

當時間或執行次數用完時，偵錯記錄會自動關閉。 每次執行都會計數，包括找不到新資料的排程執行。

>[!NOTE]
>
>暫時的偵錯記錄檔僅在新的體驗中可用，且僅在您的組織啟用此功能時可用。 若要變更此設定，您必須具有編輯情境的許可權。

<!-- BECKY CHECK ME: section added from the 10/23/26 release notes. Confirm the exact option labels, where the setting sits in the panel (I placed it before Worker pool), and the access requirement wording. Add a screenshot. -->

### 工作者集區

>[!NOTE]
>
>只有在符合下列兩個條件時，才會顯示此設定：
>
>* 您是組織管理員或擁有者
>* 有一個以上的工作者集區與您的組織相關聯

此設定會將案例指派給與您的組織相關聯的特定工作者集區，讓您將資源專用於高優先順序案例。

<!--

>[!NOTE]
>
>Organizations can request provisioning of one additional worker pool (for a total of 2).

-->
