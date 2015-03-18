## 使用者資料
| URL                 |  Perm  |   Argv   |   Return         |      Description      |
| ------------------- |:-----: | -------- | ---------------- | ----------------------|
| /User/listUser      | Admin  | NID      | json(UserList)   | 列出用戶               |
| /User/pairNID       | Admin  | NID, CID | json(Success)    | NID及卡號配對          |
| /User/getNID        | Admin  | CID      | json(NID)        | 取得對應的NID          |
| /User/getCID        | Admin  | NID      | json(CID)        | 取得對應的CID          |


## 活動管理 (包含社課)
| URL                         |  Perm  |   Argv   |   Return          |      Description      |
| --------------------------- |:-----: | -------- | ----------------- | ----------------------|
| /Event/listEvent            | None   |          | json(EventList)   | 列出活動               |
| /Event/getEventData         | None   | EID      | json(EventData)   | 取得活動資料           |
| /Event/getEventParticipant  | Admin  | EID      | json(Participant) | 取得活動參與者列表      |

## 活動簽到
| URL                         |  Perm  |   Argv   |   Return         |      Description      |
| --------------------------- |:-----: | -------- | ---------------- | ----------------------|
| /Event/CheckIn              | None   | CID      | json(Success)    | 簽到                  |
| /Event/CheckOut             | None   | CID      | json(Success)    | 簽退(預留)             |



***

## 已廢棄 (總之下面這邊先當作沒看到)
| URL                         |  Perm  |   Argv   |   Return         |      Description      |
| --------------------------- |:-----: | -------- | ---------------- | ----------------------|
| /User/addUser               | Admin  | NID      | json(Success)    | 新增用戶               |
| /User/editUser              | Admin  | NID      | json(Success)    | 更新用戶               |
| /User/delUser               | Admin  | NID      | json(Success)    | 刪除用戶               |
| /User/getUserData           | Admin  | NID      | json(UserData)   | 取得用戶資料           |
| /Event/addEvent             | Admin  | EID      | json(Success)    | 新增活動               |
| /Event/editEvent            | Admin  | EID      | json(Success)    | 更新活動               |
| /Event/delEvent             | Admin  | EID      | json(Success)    | 刪除活動               |