---
title: Power BI模組
description: Adobe Workfront Fusion 需要 Adobe Workfront 授權以及 Adobe Workfront Fusion 授權。
author: Becky
feature: Workfront Fusion
exl-id: 73eb70e1-3f3d-419d-9cde-3ec3cda224f8
TQID: 'https://experienceleague.adobe.com/JYHqJHWDLrc6DDe6L8UwgKUCU0nxXib0ESCGYdMz4nQ'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e1f947788b59c7bc668bb5f751b8726ed2fd3177
workflow-type: tm+mt
source-wordcount: '3277'
ht-degree: 16%
---
# [!DNL Power BI]模組

[!DNL Power BI]是應用程式，可讓您以視覺效果呈現資料給利害關係人。 它可接收來自各種來源的資料。

>[!NOTE]
>
>Workfront Fusion不是資料來源。 雖然Workfront Fusion可以建立和使用資料來源，但不會儲存您的資料。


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
   <p>如果您的組織擁有 Select 或 Prime Workfront 封裝，但不包括 Workfront Automation and Integration，則您的組織必須購買 Adobe Workfront Fusion。</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

若要詳細了解此表格中的資訊，請參閱[&#128279;](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)文件中的存取權要求。

關於 Adobe Workfront Fusion 授權的資訊，請參閱 [Adobe Workfront Fusion 授權](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md)。

+++

## Microsoft Power BI API資訊

Microsoft Power BI聯結器使用下列專案：

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">基礎 URL</td> 
   <td> https://api.powerbi.com/v1.0</td> 
  </tr> 
  <tr> 
   <td role="rowheader">API 版本</td> 
   <td> v1.0 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">API 標記</td> 
   <td>v1.0.2</td> 
  </tr>
 </tbody> 
 </table>

## 將 [!DNL Power BI] 連接至 Workfront Fusion {#connect-power-bi-to-workfront-fusion}

* [使用個人帳戶將Power BI連線至Workfront Fusion](#connect-power-bi-to-workfront-fusion-using-a-personal-account)
* [使用服務主體將Power BI連線至Workfront Fusion](#connect-power-bi-to-workfront-fusion-using-a-service-principal)

### 使用個人帳戶將Power BI連線至Workfront Fusion

如需使用個人帳戶將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱[建立與Adobe Workfront Fusion的連線 — 基本說明](/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md)。

### 使用服務主體將Power BI連線至Workfront Fusion

您可以建立使用服務主體（應用程式API連線）而不是個人帳戶的連線。 如果您希望連線以應用程式或服務身分而非特定人員的身分執行，這會很有用。 這可能會很有用，舉例來說，若某人離開公司或變更密碼，整合就不會中斷。

+++ 展開以檢視使用服務主體將Power BI連線至Adobe Workfront Fusion的說明。

>[!IMPORTANT]
>
>除了[應用程式](#apps)類別中的模組，此連線型別適用於所有[!DNL Power BI]模組。 應用程式模組不支援服務主體驗證。 若要使用這些帳戶，請建立與個人帳戶的連線。

* [使用服務主體將Power BI連線到Workfront Fusion的先決條件](#prerequisites-to-connecting-power-bi-to-workfront-fusion-using-a-service-principal)
* [在Microsoft Entra ID中建立應用程式註冊](#create-the-app-registration-in-microsoft-entra-id-service-principal)
* [建立使用者端密碼](#create-a-client-secret-service-principal)
* [收集您的連線詳細資料](#collect-your-connection-details-service-principal)
* [授予服務主體存取Power BI的許可權](#give-the-service-principal-access-to-power-bi)
* [建立連線](#create-the-connection-service-principal)

#### 使用服務主體將Power BI連線到Workfront Fusion的先決條件

若要建立此連線，您需要下列專案：

* 在Microsoft Entra ID中&#x200B;**全域管理員**&#x200B;或&#x200B;**應用程式管理員**&#x200B;存取權，以註冊應用程式。 如果您沒有此存取權，請要求您IT或身分團隊中的某人為您完成該步驟。
* 擁有Power BI的管理員存取權，可為服務主體授予您Power BI內容的存取權。 管理Microsoft Entra ID的人通常不是這個人。

#### 在Microsoft Entra ID （服務主體）中建立應用程式註冊 {#create-the-app-registration-in-microsoft-entra-id-service-principal}

1. 登入[!DNL Microsoft Entra]系統管理中心。
1. 移至&#x200B;**[!UICONTROL 應用程式註冊]** > **[!UICONTROL 新註冊]**。
1. 為應用程式提供一個清晰且可辨識的名稱。 例如 `Workfront Fusion Power BI Integration`。
1. 將&#x200B;**[!UICONTROL 重新導向URI]**&#x200B;保留空白。 此連線不涉及任何人透過瀏覽器登入。
1. Select **[!UICONTROL 註冊]**。
1. 繼續[建立使用者端密碼](#create-a-client-secret-service-principal)。

#### 建立使用者端密碼 {#create-a-client-secret-service-principal}

1. 在您的新應用程式註冊中，移至&#x200B;**[!UICONTROL 憑證與密碼]**。
1. Select **[!UICONTROL 新使用者端密碼]**、新增說明，並選擇到期期間。
1. Select **[!UICONTROL 新增]**。
1. 立即複製密碼的&#x200B;**[!UICONTROL 值]**。 它只會顯示一次。 如果您在複製它之前瀏覽離開，則必須建立一個新的專案。
1. 繼續[收集您的連線詳細資料](#collect-your-connection-details-service-principal)。

#### 收集您的連線詳細資料（服務主體） {#collect-your-connection-details-service-principal}

1. 從應用程式註冊的&#x200B;**[!UICONTROL 總覽]**&#x200B;頁面，請注意下列值。 在模組中建立連線時，請輸入這些連線。

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 租使用者ID]</td>
      <td>在概觀頁面上，標示為<b>目錄（租使用者） ID</b>。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 用戶端 ID]</td>
      <td>在概觀頁面上，標示為<b>應用程式（使用者端） ID</b>。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 用戶端密碼]</td>
      <td>您在<a href="#create-a-client-secret-service-principal" class="MCXref xref">中複製的值建立使用者端密碼</a>。</td>
     </tr>
    </tbody>
   </table>

1. 繼續[授與服務主體對Power BI](#give-the-service-principal-access-to-power-bi)的存取權。

#### 授予服務主體存取Power BI的許可權

在Microsoft Entra ID中註冊應用程式只會建立其身分識別。 它尚未授予應用程式對您[!DNL Power BI]資料的任何存取權。 您在[!DNL Power BI]中授與該存取權。

如需指示，請參閱Power BI檔案。

#### 建立連線 {#create-the-connection-service-principal}

1. 在[!DNL Power BI]模組中，按一下[!UICONTROL 連線]欄位旁的&#x200B;**[!UICONTROL 新增]**&#x200B;以開啟&#x200B;**[!UICONTROL 建立連線]**&#x200B;方塊。
1. 在[!UICONTROL 連線型別]欄位中，選取&#x200B;**[!UICONTROL Microsoft Power BI （應用程式API）]**。
1. 填寫下列欄位：

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL 連線名稱]</td>
      <td>輸入您正在建立的連線名稱。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 租使用者ID]</td>
      <td>從應用程式註冊的[概觀]頁面輸入<b>目錄（租使用者） ID</b>。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 用戶端 ID]</td>
      <td>從應用程式註冊的[概觀]頁面輸入<b>應用程式（使用者端） ID</b>。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL 用戶端密碼]</td>
      <td>輸入您在<a href="#create-a-client-secret-service-principal" class="MCXref xref">中複製的使用者端密碼值。建立使用者端密碼</a>。</td>
     </tr>
    </tbody>
   </table>

1. 按一下「**[!UICONTROL 繼續]**」，儲存連線並返回模組。

   如果一切設定正確，連線都會成功驗證。

+++

## [!DNL Power BI] 模組及其欄位

當您設定 [!DNL Power BI] 時，Workfront Fusion 會顯示下列欄位。 除了這些欄位以外，也可能因為其他因素，例如您在應用程式或服務中的存取層級，而顯示其他欄位。 模組中的粗體標題表示為必要欄位。

若在欄位或函式上方看到對應按鈕，可以使用按鈕設定該欄位的變數和函式。 如需詳細資訊，請參閱[在Adobe Workfront Fusion中將資訊從一個模組對應到另一個模組](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)。

![對應切換](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [儀表板](#dashboards)
* [報告](#reports)
* [資料集](#dataset)
* [應用程式](#apps)
* [其他](#other)

### 儀表板

* [建立控制面板](#create-a-dashboard)
* [取得儀表板](#get-a-dashboard)
* [取得儀表板動態磚](#get-a-dashboard-tile)
* [清單控制面板圖磚](#list-dashboard-tiles)
* [清單儀表板](#list-dashboards)

#### [!UICONTROL 建立儀表板]

此動作模組會建立新的控制面板。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 名稱]</td>
      <td>輸入或對應控制面板的名稱。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>Select或對應將擁有新儀表板的群組ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 取得儀表板]

此動作模組會擷取指定控制面板的中繼資料。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 輸入儀表板ID]</td>
      <td>
        <p>Select或對應選項，以選擇您要擷取中繼資料的控制面板。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 儀表板ID]</td>
      <td>
        <p>輸入或對應您要擷取中繼資料之控制面板的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>Select或對應擁有您要擷取中繼資料之控制面板的群組ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 取得儀表板拼貼]

此動作模組會擷取指定控制面板圖磚的中繼資料。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 輸入儀表板ID]</td>
      <td>
        <p>Select或對應選項，以選擇要擷取的控制面板詳細資訊。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 儀表板ID]</td>
      <td>
        <p>輸入或對應您要擷取其詳細資訊之控制面板的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 拼貼ID]</td>
      <td>輸入或對應您要擷取詳細資料的[!DNL Power BI]圖磚識別碼。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>Select或對應擁有您要擷取之圖磚之群組的ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 列出儀表板圖磚]

此搜尋模組會擷取控制面板圖磚清單。

<table>
<col/>
<col/>
<tbody>
  <tr>
    <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL 輸入儀表板ID]</td>
    <td>
      <p>Select或對應選項以選擇要列出其圖磚的控制面板。</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL 儀表板ID]</td>
    <td>
      <p>輸入或對應包含您要列出之圖磚之控制面板的ID。</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL 群組ID]  </td>
    <td>Select或對應擁有控制面板的群組ID，控制面板包含您要列出的圖磚。</td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL 限制]  </td>
    <td>
      <p>輸入或對應您要此模組在每個情境執行週期中傳回的最大記錄數量。</p>
    </td>
  </tr>
</tbody>
</table>

#### [!UICONTROL 清單儀表板]

此搜尋模組會擷取控制面板清單。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>
        <p>Select或對應擁有您要列出之控制面板的群組ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]  </td>
      <td>
        <p>輸入或對應您要此模組在每個情境執行週期中傳回的最大記錄數量。</p>
      </td>
    </tr>
  </tbody>
</table>

### 報告

* [複製報告](#copy-a-report)
* [刪除報告](#delete-a-report)
* [取得報表](#get-a-report)
* [清單報告](#list-reports)

#### [!UICONTROL 複製報告]

此動作模組會複製現有報表。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 輸入報表ID]</td>
      <td>
        <p>Select或對應選項以選擇要複製的報告。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 報表ID]</td>
      <td>
        <p>輸入或對應您要複製之報表的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>Select或對應擁有您要複製之報表的群組ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 新複製的報表名稱]</td>
      <td>輸入或對應新報表的名稱。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 刪除報告]

此動作模組會刪除報表。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 輸入報表ID]</td>
      <td>
        <p>Select或對應選項以選擇要刪除的報表。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 報表ID]</td>
      <td>
        <p>輸入或對應您要刪除之報表的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>Select或對應擁有您要刪除之報表的群組ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 取得報表]

此動作模組會擷取指定報表的中繼資料。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 輸入報表ID]</td>
      <td>
        <p>Select或對應選項，以選擇要擷取中繼資料的報表。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 報表ID]</td>
      <td>
        <p>輸入或對應您要擷取中繼資料之報表的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>Select或對應擁有您要擷取中繼資料之報表的群組ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 清單報告]

此搜尋模組會擷取報表清單。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>
        <p>Select或對應擁有您要列出報表之群組的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]  </td>
      <td>
        <p>輸入或對應您要此模組在每個情境執行週期中傳回的最大記錄數量。</p>
      </td>
    </tr>
  </tbody>
</table>


### 資料集

* [在資料集表格中新增/刪除列](#add-or-delete-rows-in-a-dataset-table)
* [建立資料集](#create-a-dataset)
* [刪除資料集](#delete-a-dataset)
* [取得資料集](#get-a-dataset)
* [清單資料集](#list-datasets)
* [重新整理資料集](#refresh-a-dataset)

#### [!UICONTROL 新增或刪除資料集資料表中的資料列]

此動作模組會新增或刪除指定推送資料集表格的列。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 輸入表格]</td>
      <td>Select或對應選項以選取包含您要調整之表格的資料集。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 資料集ID]</td>
      <td>輸入或對應包含您要新增或刪除之列的資料集ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 資料表名稱]  </td>
      <td>
        <p>輸入或對應包含您要新增或刪除之資料列的表格名稱。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>輸入或對應擁有資料集之群組的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Select動作]</td>
      <td>
        <p>Select或對應您要執行的動作。</p>
        <ul>
          <li>
            <p>[!UICONTROL 新增列]</p>
          </li>
          <li>
            <p>[!UICONTROL Delete All Rows]</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 列]</td>
      <td>
        <p>新增列欄位。</p>
        <ul>
          <li>
            <p><b>[!UICONTROL 索引鍵]</b>
            </p>
            <p>輸入或對應金鑰名稱。</p>
          </li>
          <li>
            <p><b>[!UICONTROL 欄位型別]</b>
            </p>
            <p>Select或對應欄位型別：</p>
            <ul>
              <li>
                <p>布林值</p>
              </li>
              <li>
                <p>日期</p>
              </li>
              <li>
                <p>文字</p>
              </li>
              <li>
                <p>數字</p>
              </li>
            </ul>
          </li>
          <li>
            <p>[!UICONTROL 值]</p>
            <p>輸入或對應索引鍵值。</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 建立資料集]

此動作模組會建立新資料集。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 名稱]</td>
      <td>輸入或對應資料集的名稱。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>Select或對應將擁有新資料集的群組ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 預設模式]</td>
      <td>
        <p>Select或對應資料集的預設模式：</p>
        <ul>
          <li>
            <p><b>[!UICONTROL As Azure]</b>：與有即時連線的資料集 [!DNL Azure Analysis Service]</p>
          </li>
          <li>
            <p><b>[!UICONTROL As on Prem]</b>：與[!DNL On-premise Analysis]服務有即時連線的資料集</p>
          </li>
          <li>
            <p><b>[!DNL Push]</b>：允許以程式設計方式存取資料，以推送資料至的資料集 [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Push Streaming]</b>：支援資料串流的資料集，可程式化地存取以推送資料至 [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Streaming]</b>：支援資料串流的資料集</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 表格]</td>
      <td>新增表格至資料集。 如需欄位，請參閱<a href="#Table" class="MCXref_0">表格欄位</a></td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Data sources]</td>
      <td>新增資料來源。 如需欄位，請參閱<a href="#Data" class="MCXref_0">資料來源欄位</a>。</td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Default Retention Policy]  </td>
      <td>
        <p>Select或對應資料集的刻意原則：</p>
        <ul>
          <li>
            <p>[!UICONTROL 無]</p>
          </li>
          <li>
            <p>[!UICONTROL 基本FIFO]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

##### 表格欄位

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 名稱]</td>
      <td>
        <p>  輸入或對映表格的名稱。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 欄]</td>
      <td>
        <p>新增欄：</p>
        <ul>
          <li>
            <p><b>[!UICONTROL 名稱]</b>
            </p>
            <p>輸入（對應）欄名稱。</p>
          </li>
          <li>
            <p><b>[!UICONTROL 資料型別]</b>
            </p>
            <p>Select或對應資料型別：</p>
            <ul>
              <li>
                <p>[!UICONTROL 字串]</p>
              </li>
              <li>
                <p>[!UICONTROL 整數]</p>
              </li>
              <li>
                <p>[!UICONTROL Boolean]</p>
              </li>
              <li>
                <p>[!UICONTROL 日期時間]</p>
              </li>
            </ul>
          </li>
          <li>
            <p><b>[!UICONTROL 格式字串]</b>
            </p>
            <p>輸入（對應）格式字串。</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 列]</td>
      <td>輸入或對應列詳細資料。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Measures]</td>
      <td>新增表格的測量。</td>
    </tr>
  </tbody>
</table>

##### 資料來源欄位

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 資料庫]  </td>
      <td>
        <p>輸入或對應您要使用的資料庫。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Server]  </td>
      <td>
        <p>輸入或對應您要使用的伺服器名稱。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL URL]  </td>
      <td>
        <p>輸入或對應您要使用的URL。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 資料來源ID]</td>
      <td>
        <p>  輸入或對應資料來源的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 資料來源型別]  </td>
      <td>
        <p>Select或對應資料來源型別。 範例： SQL。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 閘道ID]  </td>
      <td>輸入或對應您要使用的閘道識別碼。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 刪除資料集]

此動作模組會刪除資料集。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 輸入報表ID]</td>
      <td>
        <p>Select或對應選項以選擇要刪除的資料集。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 報表ID]</td>
      <td>
        <p>輸入或對應您要刪除之資料集的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>Select或對應擁有您要刪除之資料集的群組ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 取得資料集]

此動作模組會擷取指定資料集的中繼資料。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 輸入報表ID]</td>
      <td>
        <p>Select或對應選項，以選擇要擷取中繼資料的報表。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 報表ID]</td>
      <td>
        <p>輸入或對應您要擷取中繼資料之資料集的ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>Select或對應擁有您要擷取中繼資料之資料集的群組ID。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 列出資料集]

此搜尋模組會擷取資料集清單。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>Select或對應擁有您要擷取中繼資料之報表的群組ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]</td>
      <td>
        <p>輸入或對應您要此模組在每個情境執行週期中傳回的最大記錄數量。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 重新整理資料集]

此動作模組會重新整理指定的資料集。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 輸入資料集]</td>
      <td>Select或對映選項以選取您要重新整理的資料集。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 資料集ID]</td>
      <td>輸入或對應您要重新整理之資料集的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 資料表名稱]  </td>
      <td>
        <p>輸入或對應包含您要新增或刪除之資料列的表格名稱。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 群組ID]  </td>
      <td>輸入或對應擁有資料集之群組的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 通知選項]  </td>
      <td>
        <p>Select或對應選項以通知：</p>
        <ul>
          <li>
            <p>[!UICONTROL Mail on Completion]</p>
          </li>
          <li>
            <p>[!UICONTROL 郵件失敗]</p>
          </li>
          <li>
            <p>[!UICONTROL 無通知]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### 應用程式

>[!NOTE]
>
>應用程式模組不支援服務主要連線型別。 如需詳細資訊，請參閱[使用服務主體將Power BI連線到Workfront Fusion](#connect-power-bi-to-workfront-fusion-using-a-service-principal)。

* [取得應用程式](#get-an-app)
* [取得應用程式的儀表板](#get-an-apps-dashboard)
* [取得應用程式的報表](#get-an-apps-report)
* [列出應用程式的儀表板](#list-apps-dashboards)
* [清單應用程式的報表](#list-apps-reports)
* [列出應用程式](#list-apps)
* [Watch應用程式](#watch-apps)

#### [!UICONTROL 取得應用程式]

此動作模組會擷取指定應用程式的中繼資料。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 應用程式ID]  </td>
      <td>
        <p>Select或對應您要擷取的應用程式ID。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 取得應用程式的儀表板]

此動作模組會擷取指定應用程式控制面板的中繼資料。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 應用程式ID]  </td>
      <td>
        <p>Select或對映包含您要擷取之控制面板的應用程式ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 報表ID]</td>
      <td>
        <p>  Select或對應您要擷取之控制面板的ID。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 取得應用程式的報表]

此動作模組會擷取指定應用程式報表的中繼資料。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 應用程式ID]  </td>
      <td>
        <p>Select或對映包含您要擷取之報表的應用程式ID。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 報表ID]</td>
      <td>
        <p>  Select或對應您要擷取之報表的ID。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 列出應用程式]

此搜尋模組會擷取已安裝的所有應用程式清單。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]  </td>
      <td>
        <p>輸入或對應您要此模組在每個情境執行週期中傳回的最大記錄數量。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 列出應用程式的儀表板]

此搜尋模組會從指定的應用程式擷取控制面板清單。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 應用程式ID]</td>
      <td>Select或對應您要列出控制面板之應用程式的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]  </td>
      <td>
        <p>輸入或對應您要此模組在每個情境執行週期中傳回的最大記錄數量。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 列出應用程式的報表]

此搜尋模組會從指定的應用程式擷取所有報表的清單。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 應用程式ID]</td>
      <td>Select或對應您要從中列出報表之應用程式的ID。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]  </td>
      <td>
        <p>輸入或對應您要此模組在每個情境執行週期中傳回的最大記錄數量。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL 觀看應用程式]

此觸發模組會在應用程式更新時啟動案例。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 限制]  </td>
      <td>
        <p>輸入或對應您要此模組在每個情境執行週期中傳回的最大記錄數量。</p>
      </td>
    </tr>
  </tbody>
</table>

### 其他

#### [!UICONTROL 進行API呼叫]

此動作模組會執行[!DNL Power BI] API的API呼叫。

<table style="table-layout:auto"> 
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL 連線]</td>
   <td> <p>如需有關將您的[!DNL Power BI]帳戶連線到Workfront Fusion的說明，請參閱<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">建立與Adobe Workfront Fusion的連線 — 基本說明</a></p> </td> 
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL 路徑]</p>
      </td>
      <td>
        <p>輸入相對於 <code>https://api.powerbi.com</code> 的路徑。 範例：<code>/v1.0/myorg/datasets</code>。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL 方法]</p>
      </td>
      <td>
        <p>Select您設定API呼叫所需的[!UICONTROL HTTP]要求方法。 如需詳細資訊，請參閱[!UICONTROL HTTP]要求方法。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 標頭]</td>
      <td>
        <p>以標準 JSON 物件的形式新增要求標頭。</p>
        <p>例如， <code>{"Content-type":"application/json"}</code></p>
        <p>Workfront Fusion會自動新增授權標題和x-api-key標題。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 查詢字串]  </td>
      <td>
        <p>輸入請求查詢字串。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL 正文]</td>
   <td> <p>以標準 JSON 物件的形式新增 API 呼叫的正文內容。</p> <p>注意：  <p>在 JSON 中使用條件陳述式 (例如 <code>if</code>) 時，請將引號放在條件陳述式的外面。</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td>     </tr>
  </tbody>
</table>
