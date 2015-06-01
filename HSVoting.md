## Manual
### 管理員
Waiting......

### 投票人
Waiting......


## Feature
* 投票列表
* 投票資訊頁面 (管理員)
    * 編輯候選人
    * 編輯投票資訊
    * 開始/結束按鈕
    * 刷新vote_users (WHERE VID = $VID AND voted = 0)
* 投票頁面 (投票者)
    * 三步驟
        1. 輸入NID (畫面1)
        1. 選擇要投給誰  (畫面2)
        1. 送出  (畫面2)
        1. 回到步驟a
    * 增設投票專用帳號
* 開票頁面
    * Maybe動畫
    * 檢驗票箱 (印出vote_ballots WHERE $VID)
    * 檢驗投票人 (印出vote_users WHERE $VID)

## SQL Structure
* vote_events
    * ID（INT(10)、AI、PK）
    * open_time（timestamp）
    * close_time（timestamp）
    * location（VARCHAR(20)）
    * subject（VARCHAR(100)）
    * info（TEXT）
    * creator（card_id, UNSIGNED_INT）
    * watcher（card_id, UNSIGNED_INT） 
    * Laravel timestamps（create_at、update_at）

* vote_users
    * ID（INT(10)、AI、PK）
    * card_id（UNSIGNED_INT）
    * vote_event_id（UNSIGNED_INT）
    * check_in_time（timestamps）
    * voted (TINYINT)
    * Laravel (timestamps（create_at、update_at）)

* vote_ballots
    * ID（INT(10)、AI、PK）
    * ballot_id（VARCHAR(64)） (hash(NID+create_at)+salt)
    * vote_event_id（UNSIGNED_INT）
    * vote_selection_id（UNSIGNED_INT）
    * <del>Laravel (timestamps（create_at、update_at）)</del> 

* vote_selections
    * ID（INT(10)、AI、PK）
    * vote_event_id（UNSIGNED_INT）
    * card_id（UNSIGNED_INT, Nullable）
    * alt_text (VARCHAR(100), Be Used when card_id is Null)
    * Laravel (timestamps（create_at、update_at）)

## Known Issue 
或許不會是個問題，不過謹慎起見依舊提出來。
* 假設有兩位同學皆以刷卡簽到，那麼第一位的同學可以幫第二位投票。 (目前使用「監票人員」防禦)
* 平板會不會被幹走啊......?