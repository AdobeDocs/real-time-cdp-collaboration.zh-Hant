---
title: 設定以帳戶為基礎的角色存取權
description: 瞭解如何在Adobe Real-Time CDP Collaboration中為特定帳戶建立角色。 將使用者指派給角色，讓每個團隊都可以存取正確的帳戶。
hide: true
source-git-commit: c618aa226a03333f2480b3c403069b2e3c4b5c64
workflow-type: tm+mt
source-wordcount: '309'
ht-degree: 2%
---

# 設定以帳戶為基礎的角色存取權

在Adobe Real-Time CDP Collaboration中使用以帳戶為基礎的角色存取，將使用者限制在特定的帳戶。 建立自訂角色、將其與一個或多個Collaboration帳戶建立關聯，並將使用者指派給該角色。

## 開始之前

您需要&#x200B;**[!UICONTROL Collaboration管理員]**&#x200B;角色才能建立帳戶及管理許可權。 角色會授予組織中所有現有和未來Collaboration帳戶的存取權。 該存取權包括與那些帳戶相關聯的資料、對象、連線和工作流程。

## 建立帳戶特定角色

當團隊或品牌需要分別管理工作時，請建立單獨的Collaboration帳戶。 接著建立帳戶的角色。

1. 為團隊建立Collaboration帳戶。
1. 開啟&#x200B;**[!UICONTROL 許可權]**&#x200B;工作區。
1. Select **[!UICONTROL 建立角色]**。
1. 輸入角色名稱。
1. Select **[!UICONTROL Collaboration]** （從產品下拉式清單）。
1. Select：使用者應存取的Collaboration帳戶。
1. 指派團隊所需的Collaboration資源許可權。
1. 儲存角色。

## 將使用者指派給角色

新增需要存取帳戶的人員。

1. 開啟新角色。
1. Select **[!UICONTROL 新增使用者]**。
1. 搜尋並選取您要新增的使用者。
1. 選取「**[!UICONTROL 儲存]**」。

自訂角色僅會授予與該角色相關聯之Collaboration帳戶的存取權。

## 範例：依團隊限制存取

一個體育聯盟在一個Collaboration組織中管理三個團隊。 為每個團隊建立個別的帳戶和自訂角色：

| Collaboration帳戶 | 自訂角色 |
| --- | --- |
| 團隊1 | 團隊1使用者 |
| 團隊2 | 團隊2使用者 |
| 團隊3 | Team 3使用者 |

將使用者指派給其團隊的角色。 例如，「專案團隊1使用者」角色會授予「專案團隊1」帳戶的存取權，而非「專案團隊2」或「專案團隊3」。
