## Status Code (In Json)
| Code      |        Description      |
| :-------: | ----------------------- |
| 0         | 
| 0         | 
| 0         | 
| 0         | 
| 0         | 
| 0         | 
| 0         | 
| 0         | 

## 使用者資料
| URL                 |  Perm  |   Argv   |   Return         |      Description      |
| ------------------- |:-----: | -------- | ---------------- | ----------------------|
| /API/list-users     | Admin  | NID      | json(UserList)   | 列出用戶               |
| /API/pair-nid       | Admin  | NID, CID | json(Success)    | NID及卡號配對          |
| /API/getNID        | Admin  | CID      | json(NID)        | 取得對應的NID          |
| /API/getCID        | Admin  | NID      | json(CID)        | 取得對應的CID          |


## 活動管理 (包含社課)
| URL                         |  Perm  |   Argv   |   Return          |      Description      |
| --------------------------- |:-----: | -------- | ----------------- | ----------------------|
| /API/listEvent            | None   |          | json(EventList)   | 列出活動               |
| /API/getEventData         | None   | EID      | json(EventData)   | 取得活動資料           |
| /API/getEventParticipant  | Admin  | EID      | json(Participant) | 取得活動參與者列表      |

## 活動簽到
| URL                         |  Perm  |   Argv   |   Return         |      Description      |
| --------------------------- |:-----: | -------- | ---------------- | ----------------------|
| /API/CheckIn              | None   | CID      | json(Success)    | 簽到                  |
| /API/CheckOut             | None   | CID      | json(Success)    | 簽退(預留)             |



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