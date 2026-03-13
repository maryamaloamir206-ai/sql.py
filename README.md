import sqlite3
con = sqlite3.connect('mart.db')
cursor=con.cursor()
cursor.execute("CREAT TAPLE IF NOT EXISTS profile(id INTEGER,full name TEXT,national_id TEXT,birth_data TEXT,phone TEXT,email TEXT,university TEXT,degree TEXT,experience_years TEXT,skills TEXT,language TEXT)")
con.commit()
print("تم انشاء الجدول بنجاح")
