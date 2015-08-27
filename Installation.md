# Installation

## 環境需求
- PHP >= 5.4
- Mcrypt PHP Extension
- OpenSSL PHP Extension
- Mbstring PHP Extension

並請確保以下指令可用
- `php`
- `composer`

## 第一次部署
1. git clone 本專案
2. 建立資料庫
2. 設定：將`.env.example`複製為`.env`並進行資料庫、郵件等設定
3. 安裝專案：`composer install`
4. 設定Key：`php artisan key:generate`
5. 自動設置資料表結構：`php artisan migrate:install`，然後`php artisan migrate`

## 更新
（無法順利更新時，才需進行2~4步）

1. git pull
2. 檢查`.env`是否具備`.env.example`所有欄位，並補上缺漏項目
3. 更新專案：`composer update`
4. 更新資料表結構：`php artisan migrate`  
（或使用`php artisan migrate:refresh`**重建**資料表結構）
