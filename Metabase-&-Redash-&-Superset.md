# 安裝摘要
- 由於需要加入oracle，故會需要建立Dockerfile並重建image
- 需要注意連線編碼的問題，Redash寫在Dockerfile設定，Superset在連線介面設定時加參數

# Redash docker install
- 安裝redash [https://blog.csdn.net/zhuwei_clark/article/details/105076949](https://blog.csdn.net/zhuwei_clark/article/details/105076949)
- 加入oracle instantclient、更改編碼 [https://www.cnblogs.com/rongfengliang/p/11234255.html](https://www.cnblogs.com/rongfengliang/p/11234255.html)

# Superset docker install
- 安裝 https://www.jianshu.com/p/d0611f98c187 http://1987.name/1507.html
- 加入oracle instantclient參考Redash的
- 連線參數設定 `oracle+cx_oracle://user:pwd@host:1521/?encoding=UTF-8&service_name=service`

# Metabase docker install
## 安裝前置步驟
```
/METABASE
├─metabase-data (前置作業：mkdir，並給予docker讀寫權限)
│  └─metabase.db (啟動服務過後才會有這個folder)
│          metabase.db.mv.db
│          metabase.db.trace.db
└─plugins (前置作業：mkdir，並給予docker讀寫權限)
        ojdbc8.jar (前置作業：下載)
```
- 為了連接oracle，需要下載 ojdbc8.jar，放在plugins folder裡並mount or -v
- 存放資料庫的位置：`-v ~/metabase/metabase-data`
- 本機 plugins、metabase-data folder 需要給予讀寫權限
- 啟動服務指令
    - mount 參數source只吃絕對路徑
```
docker run -d -p 3000:3000 \
-v ~/metabase/metabase-data:/metabase-data \
-e "MB_DB_FILE=/metabase-data/metabase.db" \
-e "JAVA_TIMEZONE=Asia/Taipei" \
--mount type=bind,source=/project/metabase/plugins,destination=/plugins \
--name metabase metabase/metabase
```
## 遷移、升降版、備份
- 目前測試結果：只要複製`metabase-data`這個資料夾及其檔案即可
## ref
1. https://www.metabase.com/docs/v0.40.2/administration-guide/databases/oracle.html
2. https://www.metabase.com/docs/latest/operations-guide/running-metabase-on-docker.html#adding-external-dependencies-or-plugins