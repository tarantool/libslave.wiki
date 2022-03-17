## libslave forks

**begun**

initial source code, https://github.com/Begun/libslave

Status: dead (latest commit was 4 years ago)

**vozbu** 

forked from begun source code, https://github.com/vozbu/libslave

Status: actively maintained

**Tarantool**

forked from mambaru fork, https://github.com/tarantool/libslave 

Status: 

**mambaru**

forked from vozbu fork, https://github.com/mambaru/libslave

Status: dead (latest commit was 4 years ago)

**dimarik**

fork?, https://github.com/dimarik/mysqlslave

Status: actively maintained


```
+------------+
|  begun     |
+-----+------+
      |
      |
      |
+-----v-------+
|   vozbu     |
+-----+-------+
      |
      |
      |
+-----v-------+
|  mambaru    |
+-----+-------+
      |
      v
+-----+-------+
| tarantool   |
+-------------+
```

## Feature comparison

| Feature            | tarantool | vozbu | Begun | mambaru   | dimarik
|--------------------|-----------------|-------------|-----------------------------|---------------------------------|------------
| Supported?         | Yes       | Yes         | Updated 4 years ago         | Updated 4 years ago             | Updated 2 yeas ago
| Decimal Type       | Yes       | Yes         | ?                           | ?                               |
| `binlog_checksum`  | Yes       | Yes         | Yes                         | Yes                             |
| `binlog_row_image` | Yes       | Yes         | Yes                         | Yes                             |
| Column Filter      | Yes       | Yes         | No                          | No                              |
| MariaDB support    | No        | ???         | ???                         |                                 |
| MySQL 5.x support  | Yes       | Yes         | Yes                         | Yes                             | Yes
| MySQL 8.x support  | No ([WIP](https://github.com/tarantool/libslave/pulls))   | ???                         | No                   
| Using Git Submodules | Yes     | No          | No                          |    No                           | No
| GTID support       | No        | Yes         | ?                           | ?                               | ?