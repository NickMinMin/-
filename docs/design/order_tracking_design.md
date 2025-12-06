# 訂單狀態追蹤介面 – 設計文件

本文件說明訂單狀態追蹤(Order Tracking)介面之系統設計、狀態轉移、交互流程與 UML 模型。  
對應需求文件 FR-O1 ~ FR-O6 以及 NFR-O1（即時更新）、NFR-O2（權限安全）、NFR-O4（快照備援）。

---

## 1. 初步系統架構（高階）

### 主要系統元件

| 模組 | 功能描述 |
|---|---|
| OrderQueryService | 查詢訂單、回傳訂單列表與詳情 |
| OrderCommandService | 更新訂單狀態（確認、拒絕、物流更新、完成或取消） |
| NotificationService | 推播通知買家／賣家 |
| AuthService | 權限檢查，避免第三者查看訂單 |
| UI（買家/賣家端） | 狀態顯示、操作按鈕、時間軸呈現 |

### 狀態流範例

待確認 → 已確認 → 面交中／配送中 → 完成  
待確認 → 拒絕／取消  
配送中 → 已送達 → 完成

---

## 2. Use Case 圖（訂單追蹤）

對應需求：FR-O1、FR-O2、FR-O3、FR-O4、FR-O5

```plantuml
@startuml
left to right direction

actor Buyer as "買家（學生）"
actor Seller as "賣家（學生）"
actor System as "訂單追蹤系統"

rectangle "Order Tracking" {
    usecase UC_ViewOrder as "查看訂單列表與詳情"
    usecase UC_FilterOrder as "依狀態 / 關鍵字篩選"
    usecase UC_ReceiveUpdate as "接收狀態更新推播"
    usecase UC_SellerAction as "賣家更新訂單(確認/拒絕/改時間)"
    usecase UC_TimelineHistory as "查看訂單歷史紀錄"

    Buyer --> UC_ViewOrder
    Buyer --> UC_FilterOrder
    Buyer --> UC_ReceiveUpdate
    Buyer --> UC_TimelineHistory

    Seller --> UC_SellerAction
    Seller --> UC_ReceiveUpdate

    UC_SellerAction --> System : updateStatus()
    System --> UC_ReceiveUpdate : notify()
}
@enduml
```

---
## 3. Activity 圖（訂單追蹤流程）

對應需求：FR-O1、FR-O2、FR-O3、FR-O5、FR-O6  
並符合 NFR-O1（更新需在 2 秒內同步）

```plantuml
@startuml
start
:買家登入並開啟「我的訂單」;
:系統讀取訂單列表(OrderQueryService);
:買家選取訂單查看詳情;
:前端訂閱訂單狀態更新(WebSocket);

if("賣家是否進行狀態變更?") then(是)
  :OrderCommandService 寫入新狀態;
  :將更新紀錄寫入 order_timeline;
  :推播至 NotificationService;
  :通知買家 UI 即時刷新;
else(否)
  :買家保持瀏覽狀態;
endif

stop
@enduml
```

---

## 4. Sequence 圖（訂單狀態與通知交互流程）

對應需求：FR-O4（賣家操作）、FR-O5（即時推播）、NFR-O2（權限安全）

```plantuml
@startuml
actor Buyer as B
actor Seller as S

participant "買家 UI" as UIB
participant "賣家 UI" as UIS
participant OrderCmd as "OrderCommandService"
participant OrderQry as "OrderQueryService"
participant Noti as "NotificationService"
participant Auth as "AuthService"

B -> UIB : 開啟訂單詳情(查詢)
UIB -> OrderQry : getOrder(orderId)
OrderQry --> UIB : 回傳訂單與狀態紀錄

S -> UIS : 進入訂單操作介面
UIS -> Auth : 驗證賣家身分
Auth --> UIS : 認證成功

S -> UIS : 確認 / 拒絕 / 修改面交時間
UIS -> OrderCmd : updateStatus(orderId , 新狀態)
OrderCmd -> OrderQry : 寫入狀態變更(timeline)
OrderCmd -> Noti : 推播更新事件給兩端

Noti --> UIB : 訂單狀態更新通知
Noti --> UIS : 回傳操作成功提示

UIB -> B : 前端 UI 即時刷新
@enduml

