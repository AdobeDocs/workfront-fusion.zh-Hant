---
title: 加速案例
description: 瞭解背景工作集區、案例設定和案例設計如何影響案例執行的速度，以及如何加快、減慢或控制它們。
author: Becky
feature: Workfront Fusion
exl-id: d0639d59-091d-42c1-8c9b-3bbc2ce9b7a1
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2235'
ht-degree: 4%
---
# 加速案例

案例共用工作者集區。 本文中的每個設定或圖樣都會將情境從最快到最常控制的方向沿一行移動。 速度取決於一個案例可以同時使用多少工作角色，以及每次執行能儲存工作角色多久。

![處理20則訊息的五種方式，從平行背景工作到排程批次](assets/speed-options-overview.gif)

## 存取權要求

+++ 展開以檢視這篇文章中所述功能的存取權要求。

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Adobe Workfront 封裝</td>
   <td>
   <p>任何 Adobe Workfront Workflow 封裝及任何 Adobe Workfront Automation and Integration 封裝</p>
   <p>Workfront Ultimate</p>
   <p>Workfront Prime 和 Select 封裝，以及額外購買的 Workfront Fusion。</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Adobe Workfront 授權</td>
   <td>
   <p>標準</p>
   <p>工作或更高層級</p>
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

若要詳細了解此表格中的資訊，請參閱](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)文件中的存取權要求[。

+++

## 案例如何共用背景工作

情境會指派給背景工作集區，而其Webhook會將訊息放入集區的單一佇列。 泳池有數十名員工，每位免費員工都會立即接收下一個訊息。 訊息會並行執行，這是排清佇列的最快方式。

![三種情況會將訊息放入一個共用佇列，而自由工作者則各自接受下一個訊息](assets/speed-shared-queue-and-workers.gif)

如需工作者集區的詳細資訊，請參閱[工作者集區](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/worker-pools.md)。

## 加速的方法

您可以透過下列方式加速情境：

* **使用平行背景工作：**&#x200B;這是[案例如何共用背景工作](#how-scenarios-share-workers)中說明的正常流程。 每個免費工作者都會收到下一個訊息。
* **關閉連續處理：**&#x200B;一個案例可以使用任意數目的背景工作。 如需詳細資訊，請參閱[循序處理](#sequential-processing)。
* **取得較大的批次：**&#x200B;每次呼叫或每次執行處理更多訊息。 如需詳細資訊，請參閱[依排程](#batch-on-a-schedule)批次處理。
* **移除或縮短睡眠時間：**&#x200B;每個睡眠都會讓工作者無所事事。 如需詳細資訊，請參閱[睡覺](#sleeps)。

如需有關如何變更案例設定的詳細資訊，請參閱[設定案例設定](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md)。

### 依排程批次處理

當API接受大量為5的檔案時，每分鐘排程的案例會每執行匯入5個檔案。 輸送量是每個間隔的批次大小，但棧積很大。

![每分鐘執行一次情境，且每次執行匯入五個檔案](assets/speed-scheduled-batching.gif)

如需排程的詳細資訊，請參閱[排程情境](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)。

## 減緩或控制情境的方法

### 循序處理

通常，免費工作者會同時接收訊息。 webhook型案例可以改為依序執行。 開啟[!UICONTROL 循序處理]後，案例最多會保留一個背景工作，因此即使有許多背景工作沒有空，它仍可一次處理一則訊息。 排入佇列的1,000則訊息中，最後一條訊息會等待前面的999則訊息。

![包含1,000個點的網格會逐一填入，以顯示循序處理](assets/speed-sequential-processing.gif)

如需設定的相關資訊，請參閱「設定案例設定」一文中的[循序處理](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#sequential-processing)。

### 循序批次處理程式

並行webhook案例對目標系統而言可能太快，而循序案例則太慢。 保持[!UICONTROL 連續處理]開啟，但透過設定[!UICONTROL 最大週期數]，讓每次執行從佇列取得批次。 此案例仍會保留一個背景工作，並一次進行一個呼叫，而批次大小會設定速度。 目標系統一次不會看到多個呼叫。

在下列範例中，一次同時處理20則訊息需要10秒，連續批次處理需要16秒，依序處理則需要40秒。

![20個訊息並行處理，一次處理一個，連續批次處理為5個](assets/speed-sequential-batching.gif)

如需關於設定的資訊，請參閱「設定案例設定」一文中的[最大週期數](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#maximum-number-of-cycles)。

### 排定執行

排程的執行絕不重疊。 如果下一個勾選到達時，執行仍在進行，則會略過該勾選。 在目前執行完成之前，不會開始新的執行，而下次執行會在下個刻度開始。 一次長期執行會花費整個間隔。

![排程刻度在長期執行時保留](assets/speed-scheduled-runs.gif)

如需排程的詳細資訊，請參閱[排程情境](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)。

### 資料存放區中的公平佇列

當目標系統（例如DAM）一次接受一個寫入時，寫入順序是控制速度的唯一方法。 先進，先出使得小型專案在先到的大型專案的所有資產之後等待。 兩個專案依循正常順序。

在下列範例中，專案A有1,000個資產，專案B有10個資產，每個寫入作業10秒。 專案B會以先進先出方式等待約2.8小時。 若順序正確，專案B會等待3分鐘20秒，專案A會延遲100秒。

![兩個長條顯示DAM寫入的順序，先入先出與公平順序比較](assets/speed-fair-order.gif)

若要建立公平的順序，請將工作放入資料存放區，讓一個循序案例每次都寫入排名最低的專案。

![攝入案例填入已排序的資料存放區，而Dispatcher將最低排名寫入DAM](assets/speed-fair-queue-pattern.gif)

此模式使用兩種情況：

* **錄取案例：**&#x200B;以webhook開頭的快速、循序案例。 它會為每個資產寫入一筆記錄到資料存放區。 它不會進行DAM呼叫且不會睡覺。
* **Dispatcher案例：**&#x200B;排程的循序案例，也是寫入DAM的唯一案例。 在每個週期中，它會搜尋依等級排序的待處理記錄，然後到達，限製為1。 它會標籤進行中的記錄、寫入記錄並標籤完成。

回合是Dispatcher最後擷取的記錄排名。 新專案會從目前的回合開始，所以它會加入旋轉，而不是跳躍整行或在其後面後排。 使用下列公式計算每個記錄的排名：

`rank = max(round, project's last rank) + 1`

如需有關如何建立資料存放區的詳細資訊，請參閱[建立及管理資料存放區](/help/workfront-fusion/create-scenarios/map-data/data-stores.md)。 如需如何在資料存放區中新增、搜尋及更新記錄的詳細資訊，請參閱[資料存放區模組](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/data-store-modules.md)。 如需如何排程Dispatcher案例的詳細資訊，請參閱[排程案例](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)。

### 睡覺

僅將睡眠作為最後手段。 每封郵件都會支付睡眠費用，而且員工不會做任何事。

在循序情境中，只有一個背景工作，因此每個睡眠都會延遲整個佇列。 在下列範例中，每個訊息需要2秒的工作時間，而睡眠時間會新增3秒。 如果是1個工作者，1,000則訊息需要33分鐘沒有睡眠，83分鐘有睡眠。

![包含和不包含睡眠模組的循序情境](assets/speed-sleeps-sequential.gif)

如果沒有循序處理，其他工作程式會繼續進行。 若使用相同的4個背景工作，佇列仍會以較慢的2.5倍清除，耗時20分50秒，而不是8分20秒。 每個睡眠中的Worker也不適用於池中的其他所有情況。

![使用數個背景工作者的案例，有或沒有睡眠模組](assets/speed-sleeps-not-sequential.gif)

如需Sleep模組的相關資訊，請參閱「工具」模組中的文章[Sleep](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md#sleep)。

## 分割工作或呼叫其他案例的方法

### 使用HTTP呼叫子案例

父案例可以呼叫具有[!UICONTROL HTTP]模組的子案例。 子案例以自訂webhook開始。 父項是否等待取決於子項是否以[!UICONTROL Webhook回應]模組結束：

* **子系沒有Webhook回應模組：** Webhook一次回應`200 Accepted`。 當子案例自行執行時，父案例會繼續執行，但不會產生結果。
* **子系以Webhook回應模組結束：**&#x200B;父系的[!UICONTROL HTTP]模組會等待並取得子系的結果。 父級最多會等待5分鐘。 之後，通常因為沒有背景工作可用，所以會取得`200 Accepted`且沒有結果。

等待是子項的佇列等待加上子項的執行時間，最長5分鐘。

![父情境會呼叫具有和不具有Webhook回應模組的子情境](assets/speed-http-to-child-webhook.gif)

如需有關如何建立自訂Webhook以及新增Webhook回應模組的詳細資訊，請參閱[Webhooks](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md)。 如需如何設定HTTP模組的詳細資訊，請參閱[HTTP模組](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md)。 如需有關5分鐘webhook回應逾時的詳細資訊，請參閱[Fusion效能護欄](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#webhooks)。

### 鏈結：等待或開火，然後忘記

[!UICONTROL 鏈]聯結器會呼叫子案例。 依預設，父案例會等待並取得子項的輸出，而等待不會計入父項的40分鐘逾時。 透過[!UICONTROL 引發並忘記]，父項會立即繼續，但絕不會學習子項是否執行、成功或失敗。 [!UICONTROL 引發並忘記]預設為關閉。

子案例必須到達每個路由上父]模組的[!UICONTROL Return回應。 否則，父項會永遠等待。

在下列範例中，父項執行在等待子項並傳回輸出時需要30秒，而在[!UICONTROL 引發並忘記]且沒有輸出時則需要10秒。

![等待子情境的父情境與引發和遺忘的比較](assets/speed-chain-connector.gif)

若要瞭解連結案例如何運作，請參閱[將多個案例連結在一起](/help/workfront-fusion/create-scenarios/plan-a-scenario/chain-scenarios.md)。 如需如何設定鏈結模組的詳細資訊，請參閱[鏈結模組](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md)。 如需案例逾時的詳細資訊，請參閱[Fusion效能護欄](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#scenarios)。

### 疊代器和彙總

疊代器會將陣列轉換為個別的組合。 之後的模組會在相同背景工作程式上以相同的執行方式，每個套件逐一執行一次。 彙總器將套件組合收回到一個套件組合中，因此8個呼叫會變成1個大量呼叫或1個檔案。

在下列範例中，每個專案一個呼叫需要16秒鐘，而一個大量呼叫需要5秒。

![每個專案處理八個專案，每個專案一個呼叫，彙總及一個大量呼叫](assets/speed-iterator-and-aggregator.gif)

如需詳細資訊，請參閱[疊代器模組](/help/workfront-fusion/references/modules/iterator-module.md)和[彙總器模組](/help/workfront-fusion/references/modules/aggregator-module.md)。

### 扇出至子案例

一個迭代器一次處理一個專案。 請改為將每個專案傳送至子情境，並將[!UICONTROL Chain]設為[!UICONTROL Fire and Forge]或使用HTTP呼叫至webhook。 然後自由工作者會同時執行子項。 等待每個子系會使流程再次循序。

在下列範例中，20個專案分別需要10秒。 一次執行中的疊代器需要3分20秒。 使用4名免費工作者即可輕鬆完成工作，耗時51秒。 等候每個子項需要3分25秒。

在一次執行中，迭代器處理了![20個專案，展開到子案例，並等待每個子案例](assets/speed-fan-out.gif)

如需如何設定鏈結模組和HTTP模組的詳細資訊，請參閱[鏈結模組](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md)和[HTTP模組](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md)。

### Webhook優先順序

集區中的所有情境會共用一個佇列。 當許多自動化競相爭奪工作者時，重要訊息可能會在其他人的背後等待。 給予其webhook較高的優先順序，讓免費工作者先接收其訊息。 進行中的執行不會中斷。 您在[!UICONTROL Webhooks]頁面的[!UICONTROL 優先順序]資料行中設定優先順序。 團隊管理員、組織管理員和組織擁有者可以變更它。

在下列範例中，當來自webhook B的重要訊息到達時，一個背景工作程式是自由的，且將來自webhook A的6則訊息排入佇列。 每則訊息需要4秒鐘。 具有相同優先順序的B會等待23秒。 若使用高優先順序，B會等待3秒。

![一個背景工作會從具有相同優先順序且具有webhook B高優先順序的兩個webhook接收訊息](assets/speed-webhook-priority.gif)

如需有關如何設定webhook優先順序的詳細資訊，請參閱「編輯webhooks」一文中的[設定webhook的優先順序](/help/workfront-fusion/manage-scenarios/edit-webhooks.md#set-a-webhooks-priority)。

## 設定速度的專案摘要

| 方法 | 作用 | 速度 |
| --- | --- | --- |
| 平行背景工作 | 案例會共用一個工作者集區和一個佇列，而每個可用工作者都會收到下一個訊息。 睡眠讓工作者忙碌中，因此它會計為每則訊息的時間。 | 每秒的訊息數≈每則訊息的可用工作÷數 |
| 循序處理 | 最多保留一個背景工作，因此訊息會依序一次執行一個。 | 每秒訊息數= 1 ÷ （工作+睡眠） |
| 循序批次處理程式 | 每次保留一個背景工作程式和一個呼叫，但每次執行會佔用一個批次。 | 每秒訊息數=批次大小÷每次執行時間 |
| 批次排程 | 棧可以是任何大小。 速度是由執行多少專案以及開始執行頻率所設定。 | 每分鐘料號=批次大小÷間隔 |
| 排定執行 | 執行絕不重疊。 會略過執行期間到達的勾號。 | 一次只能執行一次 |
| 單執行緒目標 | 順序是唯一的槓桿。 資料存放區和一個循序Dispatcher會先取得最低排名。 | 等級= max(round， project&#39;s last rank) + 1 |
| 子webhook的HTTP | 只有當子項具有Webhook回應模組時，父項才會等待子項的答案，最多等待5分鐘。 | 父等待=子佇列等待+子執行時間，最多5分鐘 |
| 鏈結 | 等待會傳回子項的輸出。 「引發並忘記」會一次釋放父項，但會隱藏子項的結果。 | 父系執行=自己的工作+子系執行（等待）或自己的工作（引發並忘記） |
| 疊代器和彙總 | 迭代器會針對每個專案執行下一個模組一次。 彙總器會將許多套件組合轉換成單一呼叫或檔案。 | 呼叫=專案（疊代器）或1 （含彙總） |
| 扇出 | 將每個專案交給子情境，無需等待。 | 專案≈時間×每個專案÷免費背景工作所需的時間 |
| Webhook優先順序 | 優先順序較高的Webhook會先處理。 | 優先順序較高，先取得 |
| 睡覺 | 每則訊息都會收到薪水，而工作者不會執行任何動作。 | 每則訊息所用時間=工作+睡眠 |
