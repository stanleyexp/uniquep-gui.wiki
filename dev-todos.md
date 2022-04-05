- can handle search and upload at the same time (multi thread)
- search
  - loading spinner
  - search table "trie" (closure table pattern)
  - download .csv (table "uniqueness point" in sqlite3) + loading spinner

- upload
  - input csv format or csv file (alphabet + pinyin, e.g. `八,,ba1`) -> processing with `uniquep` -> save into sqlite3 table
  - progressbar vs. loading spinner

## enhancements
- sqlite3
  - materialized view (+refresh)
  - connection pool
- pyinstaller
  - bundle is too big and any alternatives? (or reduce the size)

## done
- tab => search page and upload page
- search and paging
- deploy with pyinstaller (embedded with sqlite3)