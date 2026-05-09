# sql-commands

تمرین کلاس پایگاه داده دو

1. دریافت همه دادها از جدول
```SQL
SELECT * FROM table_name;
```

2. انتخاب ستونها مشخص
```SQL
SELECT column1, column2 FROM table_name;
```

3. فیلتر داده‌ها با شرط
```SQL
SELECT * FROM table_name ORDER BY column1 ASC;
```

4. مرتب سازی داده ها
```SQL
SELECT * FROM table_name LIMIT 10;
```

5. محدودکردن تعداد نتایج
```SQL
SELECT COUNT(*) FROM table_name;
```

6. شمارش رکورد ها
```SQL
SELECT column1, COUNT(*) FROM table_name GROUP BY column1;
```

7. گروه بندی داده‌ها
```SQL
SELECT column1, COUNT(*) FROM table_name GROUP BY column1 HAVING COUNT(*) > 5;
```

8. فیلتر بعد از گروه‌بندی
```SQL
SELECT column1, COUNT(*) FROM table_name GROUP BY column1 HAVING COUNT(*) > 5;
```

9. اتصال دو جدول
```SQL
SELECT *
FROM table1
JOIN table2
ON table1.id = table2.id;
```

10. به‌روزرسانی داده
```SQL
UPDATE table_name SET column1 = 'new_value' WHERE id = 1;
```
