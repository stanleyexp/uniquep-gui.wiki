1.[Why do you need to create a cursor when querying a sqlite database?](https://stackoverflow.com/questions/6318126/why-do-you-need-to-create-a-cursor-when-querying-a-sqlite-database) \
簡單的說，按照標準是要用到 `cursor`


2.paging 效能 \
同樣 offset 10000, and limit 10 \
(效能好) `select *, rowid from uniquep_table where rowid > 10000 limit 10 ` \
(效能差) `select *, rowid from uniquep_table limit 10000, 10`

rowed 是本來就有的值，如果有 primary key 也可以用作where條件

算總筆數 \
`select count(*) from uniquep_table`

3.full text search vs. LIKE 效能 \
[Performance of like '%Query%' vs full text search CONTAINS query](https://stackoverflow.com/a/3214044) \
基本是 full text search \
[Getting Started with SQLite Full-text Search](https://www.sqlitetutorial.net/sqlite-full-text-search/)

`CREATE VIRTUAL TABLE IF NOT EXISTS [your_virtual_table_name] USING FTS5(col1, col2, ...)` \
e.g.
```sql
CREATE VIRTUAL TABLE demo_vt USING FTS5(Name, Hint);
INSERt into demo_vt Select Name, Hint from demo;
```
full text search
```sql
SELECT  * FROM table1 where col1 MATCH 'any_random_text'
```
full text search by paging
```sql
SELECT col1, col2 from (SELECT  ROW_NUMBER() over(order by rowid) rownum, * FROM table1 where table1 = 'any_random_text') where rownum > 10 limit 10;

```
4.closure pattern \
[closure table pattern in Python + sqlite3](https://github.com/NJdevPro/Closure-Table)

5.[python-sqlite-thread-safety](https://ricardoanderegg.com/posts/python-sqlite-thread-safety/)

6.insert or update `trie table` and `uniquep table`

```sql
INSERT INTO table_name (ID, Name, Hint)
  VALUES (2, 'name2', 'hint2') -- excluded
  ON CONFLICT (ID) DO
  UPDATE SET Hint=excluded.Hint,
  Name = excluded.Name
  WHERE excluded.ID> table_name.ID; -- where optional
```