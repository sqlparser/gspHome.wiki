select into, can be used to select record into table(maybe temporary table) or variable.

* select into table

    _Greenplum_  
    _PostgreSQL_  

    _SQL Server/Sybase/ODBC_: Temporary tables come in different flavours including, amongst others, local temporary tables (starting with #), global temporary tables (starting with ##), persistent temporary tables (prefixed by TempDB..), and table variables.(starting with (@)  


* select into variable|variable list|record name
    
    _DB2_: `SELECT INTCOL1 INTO MYINTARRAY1[INTCOL2+MYINTVAR+1] FROM T1`  
    _Informix_  
    _MySQL_: `SELECT id, data INTO @x, @y FROM test.t1 LIMIT 1;`  
    _Oracle_  
    _Teradata_:  `select * into [:]host_variable_name`

* Database doesn't support select ... into clause

    _Hive_  
    _Impala_      