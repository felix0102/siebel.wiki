### Siebel aws2oci exp 慢的表
- SIEBEL.S_AUDIT_READ
- SIEBEL.S_AUDIT_ITEM
```
exp direct=y recordlength=65535 buffer=104857600 file=db-e57.dmp log=exp-e57.log feedback=10000 tables = SIEBEL.S_AUDIT_READ
exp direct=y recordlength=65535 buffer=104857600 file=db-e186.dmp log=exp-e186.log feedback=10000 tables = SIEBEL.S_AUDIT_ITEM
```