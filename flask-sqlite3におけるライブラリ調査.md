# flask+sqlite3におけるライブラリ調査

## sqlite3とは
DB操作を行うためのRDBMSの一つ

## sqlite3のメソッド
以下のコードを羅列することで簡単なDB操作は実現される。
+ DBとの紐づけ
```  
import sqlite3
conn = sqlite3.connect('example.db')  
```  

+ セッション云々?
```  
import sqlite3
conn = sqlite3.connect('example.db')
c = conn.cursor()  
```  

+ DB操作  
executeメソッドの引数にSQL文を打ち込むことでDB操作が可能になるっぽい
ただし、SQLインジェクションの対策は別で関数等を作成する。
```  
c = conn.cursor()

# Create table
c.execute('''CREATE TABLE stocks
             (date text, trans text, symbol text, qty real, price real)''')

# Insert a row of data
c.execute("INSERT INTO stocks VALUES ('2006-01-05','BUY','RHAT',100,35.14)")

# Save (commit) the changes
conn.commit()

# We can also close the connection if we are done with it.
# Just be sure any changes have been committed or they will be lost.
conn.close()
```  