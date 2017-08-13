alert and trace logs   -   $ORACLE_BASE/diag/rdbms/sid/sid/trace
in oracle 11g sho parameter background_dump_dest
 
Shutdown and StartUp

enter sqlplus

```{engine='sh'}
 shutdown normal
```


as oracle user in cmd
```{engine='sh'}
lsnrctl start  
sqlplus /nolog  
SQL>connect /as sysdba  
SQL>startup nomount  
SQL>alter database mount  
SQL>alter database open
```
Проверить статус БД   
 SELECT INSTANCE_NAME, STATUS, DATABASE_STATUS FROM V$INSTANCE;  