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
>SELECT segment_name AS TABLENAME,round(BYTES/1024/1024,2) FROM dba_segments WHERE segment_name='S_AUDIT_ITEM'; 
- 42G

### ORACLE中查询第n条到第m条的数据记录的方法
```
SELECT * FROM
             (
                 SELECT 表名.*, ROWNUM AS CON FROM 表名 WHERE ROWNUM <= M AND 其它查询条件 ORDER BY 排序条件 
             )
WHERE CON >=N;
```