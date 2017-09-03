create table names(first varchar2(10),last varchar2(10));  

[oracle@localhost ~]$ cat names.txt  
John,Watson  
Roopesh,Ramklass  
Sam,Alapati  
  
[oracle@localhost ~]$ cat names.ctl  
load data  
infile '/home/oracle/names.txt'  
badfile 'names.bad'  
truncate  
into table names  
fields terminated by ','  
trailing nullcols  
(first,last)  
  
[oracle@localhost ~]$ sqlldr cdm/Orion123 control=names.ctl  

sqlldr cdm/Orion123 control=names.ctl external_table=generate_only  


