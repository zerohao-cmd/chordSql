# 语法功能
1. sql语法   
    > ;结尾的正常结尾   

    > 示例:
    ```sql
    -- 执行sql
    select * from table;
    ```
    
2. shell语法
    > 所有:开头, ;结尾的语句   

    > 示例:   
    ```shell
    # 使用数据库
    :use [database_alias];
    # 查询所有表格
    :show --tables;
    :show -t;
    # 查询所有数据库(schema)
    :show --schema;
    :show -s;
    ```
3. notebook-sql语法
    > notebook单元格第一行被[]包括的语句

    > 示例:
    ```shell
    # 设置单元格数据库环境为mysql_1数据库, 查询mysql_1中的数据
    [mysql_1]
    select * from table;
    # 设置单元格数据库环境为内部duckdb
    []
    select 1;
    # 在duckdb中执行查询, 执行结果储存为local_table, 自动判断是否落盘
    [>local_table]
    select 1,2,3;
    # 在duckdb中执行查询, 执行结果储存为local_table_solid, 落盘
    [>local_table_solid::solid]
    select 1,2,3;
    # 在duckdb中执行查询, 执行结果储存为local_table_memory, 使用内存
    [>local_table_solic::memory]
    select 1,2,3;
    # 查询duckdb中的表, 执行结果储存为local_table_2
    [>local_table_solic::memory]
    select * from local_table_memory;
    ```