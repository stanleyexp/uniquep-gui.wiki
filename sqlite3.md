1.[Why do you need to create a cursor when querying a sqlite database?](https://stackoverflow.com/questions/6318126/why-do-you-need-to-create-a-cursor-when-querying-a-sqlite-database) \
簡單的說，按照標準是要用到 `cursor`


2.paging 效能 \
同樣 offset 10000, and limit 10 \
(效能好) `select *, rowid from uniquep_table where rowid > 10000 limit 10 ` \
(效能差) `select *, rowid from uniquep_table limit 10000, 10`

rowed 是本來就有的值，如果有 primary key 也可以用作where條件