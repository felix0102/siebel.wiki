### Siebel aws2oci exp 慢的表
- SIEBEL.S_AUDIT_READ
- SIEBEL.S_AUDIT_ITEM
```
exp direct=y recordlength=65535 buffer=104857600 file=db-e57.dmp log=exp-e57.log feedback=10000 tables = SIEBEL.S_AUDIT_READ query=\"where ROW_ID like '%A'\" &
exp direct=y recordlength=65535 buffer=104857600 file=db-e186.dmp log=exp-e186.log feedback=10000 tables = SIEBEL.S_AUDIT_ITEM
```
### 查看表的大小
>SELECT segment_name AS TABLENAME,round(BYTES/1024/1024,2) FROM dba_segments WHERE segment_name='S_AUDIT_READ'; 
- 125G
>select count(*) from SIEBEL.S_AUDIT_READ;
- 83410421
>SELECT segment_name AS TABLENAME,round(BYTES/1024/1024,2) FROM dba_segments WHERE segment_name='S_AUDIT_ITEM'; 
- 42G

>select count(*) from SIEBEL.S_AUDIT_ITEM;
- 102450812

### ORACLE中查询第n条到第m条的数据记录的方法
```
SELECT * FROM
             (
                 SELECT 表名.*, ROWNUM AS CON FROM 表名 WHERE ROWNUM <= M AND 其它查询条件 ORDER BY 排序条件 
             )
WHERE CON >=N;
```


### Felix tables
create table S_AUDIT_ITEM_1 as select * from SIEBEL.S_AUDIT_ITEM where rownum<=1000000;


### 数据库表空间
- 查询表空间
select file_name from dba_data_files;
create tablespace ts_felix ;
alter user felix default tablespace ts_felix;


exp transmaster/Ora09haier24@13.228.121.188/ORACLE1 transport_tablespace=y tablespaces=ts_felix log=ts_felix.log






DECLARE hdnl NUMBER;
BEGIN
hdnl := DBMS_DATAPUMP.OPEN(operation => 'EXPORT', job_mode => 'SCHEMA', job_name=>null);
DBMS_DATAPUMP.ADD_FILE(handle => hdnl, filename => 'sample.dmp', directory => 'DATA_PUMP_DIR', filetype => dbms_datapump.ku$_file_type_dump_file);
DBMS_DATAPUMP.ADD_FILE(handle => hdnl, filename => 'exp.log', directory => 'DATA_PUMP_DIR', filetype => dbms_datapump.ku$_file_type_log_file);
DBMS_DATAPUMP.METADATA_FILTER(hdnl,'SCHEMA_EXPR','IN (''SCHEMA_1'')');
DBMS_DATAPUMP.START_JOB(hdnl);
END;
/      


Oracle 12c创建用户时出现“ORA-65096: invalid common user or role name”的错误 
https://www.cnblogs.com/siyunianhua/p/4004361.html
