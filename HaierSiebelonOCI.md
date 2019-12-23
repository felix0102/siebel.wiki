### 请在内部OCI环境的如下的compartment配置测试环境：

tenant：ocichina001   compartment : felix-sandbox

### 数据库环境：DBCS 18C
- node1 sqlplus system/password@152.67.7.169:1521/DB1205_bom1gj.subnet.vcn.oraclevcn.com
### 数据库环境：DBCS 12C
- sqlplus system/HaierHaier__123@140.238.161.13:1521/haier12c.haier.com
```
HAIER12C =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = db12cbm52.subnet.vcn.oraclevcn.com)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = haier12c.haier.com)
    )
  )
```

### 压力测试客户端主机 shape VM2.4
- client-app1
>Oracle Linux 7.7,公网IP: 140.238.231.212 内网IP：10.0.0.27  
- client-app2 
>Oracle Linux 7.7,公网IP:140.238.243.148 内网IP：10.0.0.21  
### Siebel应用主机 shape VM2.4: 
- siebel-app1:
>Oracle Linux 7.7,公网IP: 140.238.252.123 内网IP：10.0.0.26 
- siebel-app2
>Oracle Linux 7.7,公网IP: 140.238.228.179 内网IP：10.0.0.28
- siebel-app3
- siebel-app4 


--------------------------------

### 在AWS的数据库版本信息
```
Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
With the Partitioning, OLAP, Advanced Analytics and Real Application Testing options
Export done in AL32UTF8 character set and AL16UTF16 NCHAR character set
```

 
---------------------------------
### 参考链接
- [Siebel installation guide](https://docs.oracle.com/cd/E74890_01/books/SiebInstUNIX/SiebInstUNIXTOC.html)
- [Siebel 认证信息](https://support.oracle.com/epmos/faces/CertifyResults?_adf.ctrl-state=9txbislr0_4&searchCtx=st%255EANY%257Cpa%255Epi%255E14141_Siebel%2BEnterprise%2BServer%257Evi%255E553912%257Epln%255EAny%257E%257C&_afrLoop=177034442111144)