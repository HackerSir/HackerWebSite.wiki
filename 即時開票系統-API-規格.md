#API格式
* 使用 http GET method 做 request 
* 回傳JSON格式。

##取得投票所
```
https://hackersir.info/vote-api/booth
```
###JSON格式
```json
{ "0": "黑黑投票所", "1": "小當家投票所" }
````
* key: 投票所ID
* value: 投票所名字


##http GET request 參數
```
https://hackersir.info/vote-api/votes
https://hackersir.info/vote-api/votes/0
...
https://hackersir.info/vote-api/votes/7
```
* 結尾數字是各個投開票所的ID，從0依序遞增（如共八個，則為0~7）
* 不加數字的話，回傳各個開票所的總和

##JSON格式

* json裡，第一層:
    
    * name為該投票所的名字
    * votes有幾個物件，代表有幾組長條圖。    
    * url代表影片的網址(嵌入用)

* votes物件陣列裡，"name": "長條圖組別名稱"，    
//長條圖組別名稱 or 候選人類別， EX:合經議員    

* votes物件陣列裡，"labels": ["廢票", "候選人1名", "候選人2名"],    
//按照順序，候選人名稱    

* votes物件陣列裡，"votes": [99, 2, 123],    
//按照順序，各個候選人的票數    

```json
{
  "name": "第一投票所",
  "url": "http://youtube/....",
  "votes":
  [
    {"name": "學生會長", "labels": ["廢票", "祭指物"] , "votes": [99, 2]},
    {"name": "土管議員", "labels": ["廢票", "許科包", "使王"] , "votes": [99, 2, 14]},
    {"name": "資工會長", "labels": ["廢票", "份民"] , "votes": [9, 8]},
    {"name": "國貿會長", "labels": ["廢票", "水勾鈣", "蓮剩文"] , "votes": [99, 2, 123]}
  ]
}
```