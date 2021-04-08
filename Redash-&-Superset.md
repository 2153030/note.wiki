# 安裝摘要
- 由於需要加入oracle，故會需要建立Dockerfile並重建image
    - 移到目錄下
    - 建立image指令 ```docker build -t airflow_etl . --no-cache```
    - ```docker-compose up -d```
- 需要注意連線編碼的問題，Redash寫在Dockerfile設定，Superset在連線介面設定時加參數

# Redash docker install
- 安裝redash [https://blog.csdn.net/zhuwei_clark/article/details/105076949](https://blog.csdn.net/zhuwei_clark/article/details/105076949)
- 加入oracle instantclient、更改編碼 [https://www.cnblogs.com/rongfengliang/p/11234255.html](https://www.cnblogs.com/rongfengliang/p/11234255.html)

# Superset docker install
- 安裝 https://www.jianshu.com/p/d0611f98c187 http://1987.name/1507.html
- 加入oracle instantclient參考Redash的
- 連線參數設定 `oracle+cx_oracle://user:pwd@host:1521/?encoding=UTF-8&service_name=service`