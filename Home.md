# windows 10 + docker + Airflow + cx_Oracle 筆記
* docker image 用 puckel/docker-airflow [2]
* cx_Oracle 除了安裝 oracle-instantclient，必須 apt-get install -y libaio1[3]
* 更改時區 ```ln -snf /usr/share/zoneinfo/Asia/Taipei /etc/localtime && echo Asia/Taipei > /etc/timezone```[4]

Ref:
1. http://intellectualgambols.blogspot.com/2017/09/how-to-run-airflow-in-windows-with.html
2. https://github.com/puckel/docker-airflow
3. https://stackoverflow.com/questions/58992954/install-oracle-instant-client-into-docker-container-for-python-cx-oracle
4. https://serverfault.com/questions/683605/docker-container-time-timezone-will-not-reflect-changes
***
# Python
## 處理小數進位
```
result['SUM_BONUS_AMT'] = result['SUM_BONUS_AMT'].apply(lambda x: Decimal(str(x)))
sum_bonus = result['SUM_BONUS_AMT'].sum().quantize(Decimal('.0001'),rounding= ROUND_HALF_UP)
```

Ref:
1. https://docs.python.org/2/library/decimal.html
***
# Oracle
## 查詢排程
```
select * from all_scheduler_jobs
```
* 查詢該schema下的排程
* 如果有權限: dba_scheduler_jobs