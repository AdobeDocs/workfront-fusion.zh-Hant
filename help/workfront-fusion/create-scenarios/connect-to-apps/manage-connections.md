---
product-previous: workfront-fusion
product-area: workfront-integrations
navigation-topic: connections-annd-webhooks
title: 管理連線
description: 大部分的應用程式都必須建立連線，以便 Adobe Workfront Fusion 能夠透過連線，根據特定情境的設定，與指定的第三方服務進行通訊。
author: Becky
feature: Workfront Fusion
exl-id: 26d7caad-8e12-4f04-ac7c-f71686c90ee6
TQID: 'https://experienceleague.adobe.com/P-zEd2tJCk9-uzE1xW6COpTCdFJiIq4NwGRLDdpCSVU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 7252a103ae60c7f21453caa069fd3fdb6013f8c1
workflow-type: tm+mt
source-wordcount: '1351'
ht-degree: 12%
---
# 管理連線

連線代表 Fusion 用於存取應用程式的授權和權限。 您可以為每個應用程式建立一或多個連線，並可以在多個模組或案例中使用相同的連線。

您可以在「連線」區域中管理這些連線。

如需連線的詳細資訊，請參閱[連線總覽](/help/workfront-fusion/get-started-with-fusion/understand-fusion/connection-overview.md)。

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
   <p>聯結器型（舊版）：若要連線至Workfront產品系列以外的應用程式，您必須使用Workfront Fusion進行工作自動化和整合 </p>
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

## 檢視和管理連線

您可以從「連線」區域管理所有連線。

>[!NOTE]
>
>連線的擁有者為團隊。 如果您找不到要尋找的連線，請檢查您檢視的群組是否正確。
>
>若要選取新專案團隊，請按一下左側導覽中的專案團隊名稱，然後選取新專案團隊。

1. 若要開啟[連線]區域，請按一下左側導覽中的&#x200B;**連線** ![連線圖示](assets/connections-icon.png)。
1. 找到您要管理的連線，然後在該連線的行中執行以下一個或多個步驟。
1. （選擇性）按一下&#x200B;**環境**&#x200B;和&#x200B;**型別**&#x200B;下拉式清單，並選取選項，以指派環境和連線型別。
1. （選擇性）若要檢視授予Workfront Fusion的連線許可權，請按一下[檢視]圖示&lbrack;![檢視該連線的連線許可權](assets/view-connection-permissions.png)。
1. （選擇性）若要重新命名連線，請反白連線名稱並輸入新名稱。
1. （選擇性）若要變更連線的設定，例如密碼、使用者端密碼或儲存庫DNS，請核取連線旁的核取方塊，然後按一下畫面底部附近的&#x200B;**編輯**。 如需詳細資訊，請參閱[編輯連線](#edit-a-connection)。
1. （選擇性）若要重新授權連線，請核取連線旁的核取方塊，然後按一下畫面底部附近的&#x200B;**重新授權**。
1. （選擇性）若要刪除連線，請核取連線旁的核取方塊，按一下畫面底部附近的&#x200B;**[刪除]**，然後按一下&#x200B;**[確定？**]。
1. （選擇性）若要確認與服務的連線已順利建立，請核取連線旁的核取方塊，然後按一下畫面底部附近的&#x200B;**驗證**。
1. （選擇性）若要檢視使用此連線的使用中案例，請核取連線旁的核取方塊，然後按一下&#x200B;**擷取使用中案例**。 接著，您可以按一下「作用中案例」清單中的案例，移至該案例。

## 編輯連線

* [編輯連線](#edit-a-connection-1)
* [編輯、重新授權或驗證](#edit-reauthorize-or-verify)
* [疑難排解](#troubleshooting)

**編輯**&#x200B;動作可讓您變更現有Veeva Vault、Adobe Workfront或Workfront Planning連線的設定，例如密碼、使用者端密碼、Vault DNS或Workfront執行個體，而不需要建立新連線。 案例會持續使用相同的連線，因此您不需要重新對應任何專案。

只有在Workfront Fusion確認變更可運作後，才會儲存變更。 如果拒絕新值，則不會儲存任何內容，連線會繼續使用先前的設定。

編輯目前僅適用於下列應用程式的連線。 其他應用程式的連線沒有編輯動作。 如需可針對每種連線型別編輯的欄位，請參閱：

* [編輯Veeva儲存庫連線](/help/workfront-fusion/references/apps-and-modules/third-party-connectors/veeva-vault-modules.md#edit-a-veeva-vault-connection)
* [編輯Workfront連線](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-modules.md#edit-a-workfront-connection)
* [編輯Workfront規劃連線](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-planning-modules.md#edit-a-workfront-planning-connection)

### 編輯連線

>[!IMPORTANT]
>
>* 您需要許可權才能檢視及編輯團隊中的連線。 如果您沒有此許可權，則不會顯示「編輯」選項。
>* 我們建議在開始此程式之前，先準備好新欄位值。 密碼型別欄位不會顯示。 它們在表單中一律為空白，必須再次輸入，即使您正在變更其他專案亦然。
>* 對於開啟登入視窗的連線型別，請在瀏覽器中允許Fusion快顯視窗。

1. 開啟團隊的&#x200B;**連線**&#x200B;頁面。
1. Select勾選您要變更之連線的核取方塊。

   畫面底部會顯示動作列，包含選項&#x200B;**編輯**、**驗證**、**重新授權**、**擷取作用中案例**&#x200B;和&#x200B;**刪除**。
1. 按一下&#x200B;**編輯**。

   隨即開啟一個表單，其中連線的名稱是其標題以及您可以變更的欄位，其中會填入目前的值。 密碼和密碼欄位是空的。
1. （選擇性）若要變更進階欄位，請選取&#x200B;**顯示進階設定**。
1. 變更值，然後重新輸入任何空白的必要密碼。
1. 按一下「**儲存**」。

   Fusion會使用新值測試連線。 這需要幾秒鐘的時間。
1. （視條件而定）如果出現登入視窗，請登入並核准存取權。 視窗會關閉，Fusion會測試連線。

   如果檢查成功，表單會關閉，**編輯**&#x200B;旁邊會出現綠色核取記號，清單會重新整理。 新設定會儲存起來，並供下次執行的所有案例使用。

   如果檢查失敗，表單會保持開啟狀態並顯示原因，例如「帳戶驗證失敗」或來自Veeva或Adobe的錯誤。 尚未儲存任何專案。 請更正值，然後再次按一下&#x200B;**儲存**，或按一下&#x200B;**關閉**&#x200B;以保留先前的設定。

>[!TIP]
>
>編輯連線之前，請按一下[擷取使用中案例] **&#x200B;**，檢視哪些案例使用連線。 編輯不會變更這些案例，但會使用下次執行的新設定。

### 編輯、重新授權或驗證

| 動作 | 使用時機 | 作用 |
| --- | --- | --- |
| 編輯 | 設定已變更：新密碼或使用者端密碼、其他Vault DNS或設定檔、其他Workfront執行個體或通道，或其他範圍。 | 可讓您變更設定、檢查新值，並僅在檢查成功時儲存它們。 |
| 重新授權 | 設定仍然正確，但授權已過期或已撤銷。 | 使用目前的設定再次登入。 無法變更任何專案。 |
| 驗證 | 您只想知道連線是否有效。 | 以連線的目前設定來測試連線。 未變更任何專案。 |

### 疑難排解連線編輯

| 症狀 | 原因和解決方案 |
| --- | --- |
| 「編輯」選項不可見 | 連線不適用於Veeva Vault、Adobe Workfront或Workfront Planning，或您無權編輯此團隊中的連線。 |
| 表單顯示「此連線中沒有要設定的專案。」 | 連線型別沒有可編輯的欄位。 |
| 表單顯示「帳戶驗證失敗」或來自Veeva或Adobe的錯誤 | 新值遭到拒絕，例如錯誤的密碼或密碼、儲存庫DNS、設定檔、執行個體名稱或通道。 未儲存任何內容。 請更正值，然後重新儲存。 |
| 針對登入連線按一下「儲存」後，不會有任何反應 | 瀏覽器已封鎖登入視窗。 允許Fusion的快顯視窗並再次儲存。 |
| 您已關閉登入視窗而未完成 | 未儲存任何內容，連線會保留其先前的設定。 表單仍會報告連線已驗證，因為Fusion會測試未變更的連線。 再次開啟編輯以套用變更。 |
| 儲存需要幾秒鐘 | 這是預期中的情形。 Fusion會在儲存前測試與新值的連線。 |

## 更新連線

Workfront Fusion通常會在無限制的時段內取得特定服務的存取權。 某些應用程式需要在一段時間後更新存取許可權。 在這種情況下，Workfront Fusion會在存取權到期前不久，透過電子郵件通知您。

若要更新連線：

1. 若要開啟[連線]區域，請按一下左側導覽中的&#x200B;**連線** ![連線圖示](assets/connections-icon.png)。
1. 找到您要更新的連線。
1. 在該連線的行中，核取連線旁的核取方塊，然後按一下畫面底部附近的&#x200B;**重新授權**。

## 資源

* 如需連線中繼資料的詳細資訊，例如環境和型別，請參閱[連線中繼資料](/help/workfront-fusion/references/connections/connection-metadata.md)。
