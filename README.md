<picture><source media="(prefers-color-scheme: dark)" srcset="assets/wantdock-logo-dark.svg"><img src="assets/wantdock-logo.svg" alt="WantDock" width="240"></picture>

# WantDock

> 往來自由　資料自主

讓交易資料跟著人，自由選擇服務。

WantDock 是開放商務互通框架，讓獨立應用透過共同規格交換、驗證與保存交易資料。需求發起者與需求滿足者皆可為個人或組織；雙方各自擁有完整的共同交易紀錄。

```
需求發起者  ↔  共同訂單（約定與交易歷程）  ↔  需求滿足者
    自己的資料                                  自己的資料
```

## 三層架構

![WantDock 三層架構](assets/framework-layers.svg)

| 層次 | 責任 |
| --- | --- |
| 01 · Transaction protocol | 交易主體、訂單與歷程、身份與授權、資料互通、安全及可攜。 |
| 02 · Shared modules | 商品與服務、購物車、交易紀錄、庫存與資源、付款結算、履約與物流等可選能力。 |
| 03 · Independent applications | 自行組合共用能力，發展專業功能、介面、部署及營運方式。 |

## 核心原則

- **資料自主**：個人可取得、匯出、遷移及管理自己的交易紀錄；商家可將相容工作空間與獲授權資料帶往其他相容服務或自架環境。
- **預設私有**：開放共同規格與工具；交易雙方自主授權所需資料，保障個人隱私。
- **可驗證、可攜**：交易確認及變更可核對；授權可撤銷，雲端資料可申請刪除，必要責任留存須明示。
- **獨立營運**：各應用獨立運作，自行選擇技術及營運模式；交易雙方直接往來、自主保存資料。
- **模組化**：共同契約保持穩定，產業專屬資料透過具名稱、版本、驗證規則的擴充提供。共用模組與介面可自由組合。

## 參考應用

[Roastio](https://roastio.app/) 是第一個獨立營運的參考應用，用真實咖啡烘焙流程驗證共用架構。

這份文件提供框架總覽；其他技術規格與實作將依各自的發布內容提供。

[wantdock.io](https://wantdock.io/)

## 授權 / License

公開發布的 WantDock 自有規格、文件及程式採用 [Apache License 2.0](LICENSE)（Apache-2.0）。WantDock 名稱、品牌標誌及商標不包含在此授權中；第三方內容依其原有授權。
