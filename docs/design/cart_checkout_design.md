# 購物車下單介面 – 設計文件

本文件說明「購物車下單介面」的初步系統架構與主要 UML 圖，對應需求文件中的 FR-C1~FR-C8 以及 NFR-C1、NFR-C2 等特定需求。

---

## 1. 初步系統架構（高階）

主要元件：

- Web / Mobile UI  
- AuthService：校務信箱登入驗證  
- CartService：管理購物車內容  
- CheckoutService：結帳流程邏輯（驗證庫存、金額、建立訂單）  
- InventoryService：查詢與鎖定庫存  
- PaymentService：線上付款  
- OrderService：建立訂單紀錄  
- NotificationService：發送站內通知 / 推播  

資料流程摘要：

1. 使用者在 UI 操作購物車 → 向 CartService 取得內容。  
2. 按下結帳 → 由 CheckoutService 驗證登入、庫存、金額。  
3. 若為線上付款 → 呼叫 PaymentService，成功後建立訂單。  
4. CheckoutService 呼叫 OrderService 建立訂單 → 通知 NotificationService 推送訊息。

---

## 2. Use Case 圖（購物車結帳）

對應需求：FR-C1~FR-C7、NFR-C2（安全）

```plantuml
@startuml
left to right direction
actor Buyer as "買家（學生）"
actor Seller as "賣家（學生）"
actor Auth as "校務登入服務"
actor Pay as "金流服務"
actor Inv as "庫存系統"
actor Noti as "通知服務"

rectangle "二手書平台" {
  usecase UC_ManageCart as "管理購物車"
  usecase UC_Checkout as "結帳（面交/寄送）"
  usecase UC_Validate as "價格/庫存驗證"
  usecase UC_Payment as "付款"
  usecase UC_CreateOrder as "建立訂單"
  usecase UC_Confirm as "發送通知"

  Buyer --> UC_ManageCart
  Buyer --> UC_Checkout

  UC_Checkout .> UC_Validate : <<include>>
  UC_Checkout .> UC_Payment : <<include>>
  UC_Checkout .> UC_CreateOrder : <<include>>
  UC_CreateOrder .> UC_Confirm : <<include>>

  UC_Checkout ..> Auth : <<authenticate>>
  UC_Validate ..> Inv : <<check stock>>
  UC_Payment ..> Pay : <<charge>>
  UC_Confirm ..> Noti : <<notify>>

  Seller --> UC_Confirm : "接收新訂單通知"
}
@enduml
```

--- 

## 3. Activity 圖（結帳流程）

對應需求：FR-C2、FR-C3、FR-C4、FR-C5、FR-C6、BR-C1、E-C1/E-C3 也反映 NFR-C1

```plantuml
@startuml
start
:買家登入(校務信箱);
:開啟購物車頁;
:檢視品項/調整數量/選面交或寄送;

if ("面交 或 寄送?") then (面交)
  :選擇面交地點與時段;
else (寄送)
  :填寫收件資料;
endif

:提交結帳;
:後端重新驗證價格/庫存;

if ("庫存充足?") then (是)
  if ("付款方式") then (線上付款)
    :向金流服務請款;
    if ("付款成功?") then (是)
      :建立訂單(狀態=待賣家確認);
    else (否)
      :回傳付款失敗訊息;
      stop
    endif
  else (面交付款)
    :建立訂單(狀態=待賣家確認);
  endif
  :發送通知(買家/賣家);
  stop
else (否)
  :回傳庫存不足並更新購物車;
  stop
endif
@enduml
```
  
## 4. Sequence 圖（服務間互動）

對應需求：FR-C3（庫存驗證）、FR-C5（付款）、FR-C7（建立訂單與通知）、NFR-C2（登入與安全）

```plantuml
@startuml
actor Buyer as B
participant "Web/Mobile UI" as UI
participant "Checkout Service" as C
participant "Cart Service" as Cart
participant "Inventory Service" as Inv
participant "Payment Service" as Pay
participant "Order Service" as Ord
participant "Notification Service" as Noti
participant "Auth Service" as Auth

B -> UI : 開啟購物車/點結帳
UI -> Auth : 驗證登入(校務信箱)
Auth --> UI : OK

UI -> C : 提交結帳資料(配送/面交、品項)
C -> Cart : 讀取購物車明細
Cart --> C : 明細

C -> Inv : 驗證庫存與價格
Inv --> C : 驗證結果(OK/不足)

alt 庫存OK
  alt 線上付款
    C -> Pay : 請款(總金額/押金)
    Pay --> C : 付款成功/失敗
    alt 成功
      C -> Ord : 建立訂單(狀態=待賣家確認)
      Ord --> C : 訂單編號
      C -> Noti : 通知買家/賣家
      Noti --> C : 已送出
      C --> UI : 顯示成功(訂單編號)
    else 失敗
      C --> UI : 顯示付款失敗
    end
  else 面交付款
    C -> Ord : 建立訂單(狀態=待賣家確認)
    Ord --> C : 訂單編號
    C -> Noti : 通知買家/賣家
    Noti --> C : 已送出
    C --> UI : 顯示成功(訂單編號)
  end
else 庫存不足
  C --> UI : 提示庫存不足並更新購物車
end
@enduml
```

