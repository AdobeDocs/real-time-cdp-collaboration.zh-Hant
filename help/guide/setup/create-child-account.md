---
title: 父帳戶與子帳戶
description: 在設定期間選取父系，在Real-Time CDP Collaboration中建立子帳戶。
badgeBeta: label="Beta" type="Informative"
hide: true
source-git-commit: a4472f168be02d0206a0ccf650eb5f550d17dfaf
workflow-type: tm+mt
source-wordcount: '551'
ht-degree: 1%
---

# 父帳戶和子帳戶 {#parent-and-child-accounts}

在安裝期間選取父系，將新帳戶連線到Real-Time CDP Collaboration中的現有帳戶。

## 帳戶關係 {#account-relationship-concepts}

當您建立子帳戶時，Collaboration會自動將其連線至您選取的父帳戶。 父項和子項描述帳戶之間的關係，而不是他們作為廣告商或發佈者的角色。

在一般零售媒體網路設定中，網路會使用發佈者帳戶作為父級。 這些品牌使用廣告商帳戶做為子項。

## 先決條件 {#prerequisites}

確認您的組織有權建立子帳戶。 此功能僅適用於選取的組織。

請務必在Collaboration中開啟帳戶設定工作流程。 如需一般存取指南，請參閱[存取控制總覽](/help/guide/permissions/overview.md)。

識別您組織內要當作父母使用的現有Collaboration帳戶。 您可以選取任何共同作業人員型別，但須遵守[已知限制](#known-limitations)。

## 建立子帳戶 {#create-a-child-account}

開啟[帳戶設定工作流程](/help/guide/setup/onboard-account.md#set-up-account)。 在&#x200B;**[!UICONTROL 詳細資料]**&#x200B;中，輸入&#x200B;**[!UICONTROL 帳戶名稱]**&#x200B;並選取&#x200B;**[!UICONTROL 角色]**&#x200B;和&#x200B;**[!UICONTROL 產業]**。

接著，選取您從&#x200B;**[!UICONTROL 父帳戶]**&#x200B;識別的帳戶。

![設定帳戶的[詳細資料]步驟顯示[父帳戶]欄位中選取的現有帳戶。](../../assets/setup/create-child-account/select-parent-account.png)

您不需要設定相符金鑰。 在您選取父項後，**[!UICONTROL 相符金鑰]**&#x200B;步驟就會消失。 當您建立子帳戶時，子帳戶會繼承父帳戶的相符索引鍵和使用案例。

完成剩餘的必要帳戶詳細資料，然後選取&#x200B;**[!UICONTROL 完成]**。 確認對話方塊會確認已成功建立子帳戶。

![我的帳戶標籤會顯示新的子帳戶設定檔和已成功建立的帳戶通知。](../../assets/setup/create-child-account/child-account-created.png)

## 尋找父連線 {#find-the-account-connection}

若要尋找與父項的連線，請先切換至子帳戶。

接著，開啟&#x200B;**[!UICONTROL 連線]**&#x200B;並選取&#x200B;**[!UICONTROL 我的連線]**。 依您在設定期間選取的帳戶名稱尋找父系。

![子帳戶中的[我的連線]索引標籤會顯示父帳戶卡的[作用中]狀態和[檢視]連線動作。](../../assets/setup/create-child-account/parent-account-in-my-connections.png)

Select **[!UICONTROL 檢視連線]**&#x200B;以開啟連線詳細資料。 如需詳細資訊，請參閱[檢視連線](/help/guide/connect/manage-connections.md#view-connection)。

## 尋找子帳戶 {#view-and-filter-accounts}

若要依名稱尋找子帳戶，請先切換至其父帳戶。

接著，開啟&#x200B;**[!UICONTROL 連線]**&#x200B;並選取&#x200B;**[!UICONTROL 我的連線]**。 在&#x200B;**[!UICONTROL 現有的連線]**&#x200B;下，尋找子帳戶。

![父帳戶中的[現有的連線]區段會顯示具有[作用中]狀態和[檢視]連線動作的子帳戶卡。](../../assets/setup/create-child-account/child-account-in-existing-connections.png)

Select **[!UICONTROL 檢視連線]**&#x200B;以開啟連線詳細資料。

## 已知限制 {#known-limitations}

當您建立子帳戶或管理其關係時，會套用下列限制：

* 您無法使用子帳戶作為另一個子帳戶的父項。
* 每個子帳戶只能有一個父帳戶。
* 您無法將現有帳戶指定給父代，以將其轉換為子帳戶。
* 您無法從子帳戶移除父項關係。

## 後續步驟 {#next-steps}

建立子帳戶後，您可以透過合格的連線，將存取權授與父帳戶對象。 如果授權允許建立受眾，您也可以使用共用受眾，在子帳戶中建立新受眾。 如果您的組織有權直接啟用，您可以另外設定。

* [授予存取權給上層帳戶對象](/help/guide/setup/virtual-audience-access.md#share-an-audience)
* [尋找及使用共用對象](/help/guide/setup/virtual-audience-access.md#find-and-use-shared-audiences)
* [檢查直接啟用的先決條件](/help/guide/destinations/direct-audience-activation.md#prerequisites)
* [設定和管理目的地](/help/guide/destinations/manage-destinations.md)
