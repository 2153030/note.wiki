# 關於這個project
* JIRA單
    * https://jira.yxunistar.com/browse/UBPAY-28
    * https://jira.yxunistar.com/browse/DS-683
    * https://jira.yxunistar.com/browse/IT-6902
* Airflow 正式環境網址：http://etl-airflow.nuttli.com
* Jenkins 正式環境網址：http://jenkins.nuttli.com/view/DS/
* Airflow 測試環境網址：http://etl-airflow.uenvdev.com
* Jenkins 測試環境網址：http://jenkins.uenvdev.com/view/DS/
# gitlab project 說明
* http://gitlab.yxunistar.com/DS/etl-airflow
    1. 存放業務邏輯、dockerfile、docker-compose.yaml和oracle連線檔案
    2. 假設是在"/opt" git clone，應該會有/opt/etl-airflow
    3. 兩個分支：master、prod
    4. 上版時機
        1. dev環境：push到master分支
        2. prod環境：merge到prod分支且帶tag
* http://gitlab.yxunistar.com/DS/etl-airflow-config
    1. 存放連線資訊、帳密等
    2. 在"/opt/etl-airflow/airflow_etl/dags" git clone，且指定成configs
    3. 兩個分支：master、prod (永遠不會merge)
    4. 上版時機
        1. dev環境：push到master分支
        2. prod環境：push到prod分支
* 按照安裝步驟安裝後，檔案目錄看起來會像這樣：
    * /opt
        * /etl-airflow (<- git etl-airflow)
            * /airflow_etl
                * /dags		
                    * /configs (<- git etl-airflow-config)
                    * /sql
                    * .py們
                * /datas
                * /logs
                * /plugins
                * docker安裝擋們
網域：uenvdev.com 測試, nuttli.com 正式。前面名稱: etl-airflow
# 安裝步驟
- 目前是提供gitlab路徑給IT，並請IT協助建立server及jenkins自動上版
- 以 "gitlab project 說明"的路徑為例
- 移到 /opt 目錄下 ```git clone [etl-airflow git路徑]```
- clone config到指定路徑
    ```git clone [etl-airflow-config git路徑] /opt/etl-airflow/airflow_etl/dags/configs```
- 移到airflow_etl底下，建資料夾並給權限  
    ```
    mkdir ./dags ./datas ./logs ./plugins
    echo -e "AIRFLOW_UID=$(id -u)\nAIRFLOW_GID=0" > .env
    ```
- 由於需要加入oracle，故需要建立Dockerfile並重建image
    - 建立image指令 ```docker build -t airflow_etl . --no-cache```
- 啟動服務```docker-compose up -d```
## PROD JENKINS 自動上版步驟
1. merge master to prod branch, no push
2. add tag
3. push commit with tags
* tag rule:YYYYMMDD_需求單或異動簡述
## 維護
- 重建image
    - 移到airflow_etl底下，```docker-compose down```
    - 建立image指令 ```docker build -t airflow_etl . --no-cache```
    - 刪除REPOSITORY、TAG均為```<none>```之 IMAGE ID ```docker rmi IMAGE_ID```
# Ubuntu 環境檢查
- 測試網域、port有沒有通：```nc -v [網域] [port number]```
# windows 10 + docker + Airflow + cx_Oracle 筆記
* docker image 用 puckel/docker-airflow [2]
* cx_Oracle 除了安裝 oracle-instantclient，必須 apt-get install -y libaio1[3]
* 更改時區 ```ln -snf /usr/share/zoneinfo/Asia/Taipei /etc/localtime && echo Asia/Taipei > /etc/timezone```[4]
Ref:
1. http://intellectualgambols.blogspot.com/2017/09/how-to-run-airflow-in-windows-with.html
2. https://github.com/puckel/docker-airflow
3. https://stackoverflow.com/questions/58992954/install-oracle-instant-client-into-docker-container-for-python-cx-oracle
4. https://serverfault.com/questions/683605/docker-container-time-timezone-will-not-reflect-changes
# Windows build docker備忘
* 建一個資料夾
* 依照 https://airflow.apache.org/docs/apache-airflow/stable/start/docker.html 步驟執行
***
# Docker相關
1. [Exending the image](https://airflow.apache.org/docs/apache-airflow/stable/production-deployment.html#extending-the-image)
2. [Best practices for writing Dockerfiles](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)