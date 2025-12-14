# Python 程式設計教學講義（基礎篇）

## 變數與資料型別

Python 中的變數不需要事先宣告型別，可以直接賦值使用 。常見的基本資料型別包括整數 (int)、浮點數 (float)、字串 (str) 和布林值 (bool) 。[^1][^2]

### 範例

```python
# 變數宣告與賦值
age = 25
height = 175.5
name = "張三"
is_student = True

# 型別轉換
age_str = str(age)  # 整數轉字串
price = float("99.99")  # 字串轉浮點數
```


### 實作小題

1. 宣告三個變數分別儲存你的姓名、年齡和身高，並印出它們
2. 將字串 "123" 和 "456" 轉換成整數後相加，印出結果
3. 計算圓面積：輸入半徑，計算並輸出面積（π ≈ 3.14159）

***

## 字串操作

Python 提供豐富的字串方法來處理文字資料 。常用的操作包括分割、連接、替換和格式化 。[^3][^1]

### 範例

```python
# 字串基本操作
text = "Hello Python"
print(text.upper())  # 轉大寫：HELLO PYTHON
print(text.lower())  # 轉小寫：hello python
print(text.replace("Python", "World"))  # 替換

# 字串格式化
name = "小明"
age = 20
message = f"{name} 今年 {age} 歲"  # f-string
print(message)

# 字串切片
word = "Programming"
print(word[0:4])  # "Prog"
print(word[::2])  # 取偶數索引
```


### 實作小題

1. 輸入一個句子，統計其中空格的數量
2. 將字串 "python programming" 每個單字的首字母大寫
3. 檢查一個字串是否為回文（正讀反讀都一樣，如 "madam"）

***

## 條件判斷與邏輯運算

條件語句使用 `if`、`elif`、`else` 來控制程式流程 。邏輯運算子包括 `and`、`or`、`not` 用於組合多個條件 。[^2][^1]

### 範例

```python
# 基本條件判斷
score = 85
if score >= 90:
    print("優秀")
elif score >= 60:
    print("及格")
else:
    print("不及格")

# 邏輯運算子
age = 25
has_license = True
if age >= 18 and has_license:
    print("可以開車")

# 三元運算子
result = "成年" if age >= 18 else "未成年"
```


### 實作小題

1. 輸入三個數字，判斷並印出最大值
2. 判斷一個年份是否為閏年（能被4整除但不能被100整除，或能被400整除）
3. 設計一個簡單的登入系統，檢查使用者名稱和密碼是否正確

***

## 迴圈結構

`for` 迴圈用於遍歷序列，`while` 迴圈則基於條件重複執行 。Python 的 `range()` 函數常與 for 迴圈搭配使用 。[^4][^5][^1]

### 範例

```python
# for 迴圈
for i in range(1, 6):  # 1 到 5
    print(f"第 {i} 次迴圈")

# 遍歷列表
fruits = ["蘋果", "香蕉", "橘子"]
for fruit in fruits:
    print(fruit)

# while 迴圈
count = 0
while count < 5:
    print(count)
    count += 1

# 巢狀迴圈
for i in range(3):
    for j in range(3):
        print(f"({i}, {j})", end=" ")
    print()
```


### 實作小題

1. 印出 1 到 100 之間所有能被 5 整除的數字
2. 使用迴圈印出九九乘法表
3. 計算 1 到 n 的總和（n 由使用者輸入）
4. 產生費波那契數列的前 15 項

***

## 函數定義與使用

函數讓程式碼可重複使用，提高可維護性 。Python 支援位置參數、關鍵字參數和預設參數 。[^1][^2]

### 範例

```python
# 基本函數
def greet(name):
    return f"你好，{name}！"

print(greet("小華"))

# 多個參數與預設值
def calculate_area(length, width=10):
    return length * width

print(calculate_area(5))  # 使用預設寬度
print(calculate_area(5, 8))  # 指定寬度

# 可變參數
def sum_all(*numbers):
    total = 0
    for num in numbers:
        total += num
    return total

print(sum_all(1, 2, 3, 4, 5))
```


### 實作小題

1. 撰寫函數判斷一個數字是否為質數
2. 設計函數將攝氏溫度轉換為華氏溫度（公式：F = C × 9/5 + 32）
3. 建立函數找出列表中的最大值和最小值，回傳一個元組
4. 撰寫函數反轉字串內容

***

## 資料結構：列表與元組

列表 (list) 是可變動的序列，元組 (tuple) 則是不可變的 。列表提供豐富的方法進行增刪改查操作。[^5][^2]

### 範例

```python
# 列表操作
numbers = [1, 2, 3, 4, 5]
numbers.append(6)  # 新增元素
numbers.insert(0, 0)  # 在索引 0 插入
numbers.remove(3)  # 移除值為 3 的元素
print(numbers[-1])  # 取最後一個元素

# 列表推導式
squares = [x**2 for x in range(1, 6)]
evens = [x for x in range(20) if x % 2 == 0]

# 元組
coordinates = (10, 20)
x, y = coordinates  # 解包
```


### 實作小題

1. 建立列表儲存 1-10 的數字，印出所有偶數
2. 合併兩個列表，並移除重複的元素
3. 使用列表推導式產生 1-20 中所有 3 的倍數
4. 輸入五個學生成績，計算平均分數並找出最高分

***

## 字典與集合

字典 (dict) 使用鍵值對儲存資料，集合 (set) 儲存唯一值且無序 。[^2][^5]

### 範例

```python
# 字典操作
student = {
    "name": "李明",
    "age": 20,
    "scores": [85, 90, 88]
}
print(student["name"])
student["grade"] = "A"  # 新增鍵值對

# 遍歷字典
for key, value in student.items():
    print(f"{key}: {value}")

# 集合操作
set_a = {1, 2, 3, 4}
set_b = {3, 4, 5, 6}
print(set_a | set_b)  # 聯集
print(set_a & set_b)  # 交集
print(set_a - set_b)  # 差集
```


### 實作小題

1. 建立字典儲存三個人的姓名和電話號碼，實作查詢功能
2. 統計一段文字中每個單字出現的次數（使用字典）
3. 給定兩個列表，找出它們的共同元素（使用集合）
4. 設計通訊錄程式：可新增、刪除、查詢聯絡人資訊

***

## 檔案處理

Python 提供簡單的檔案讀寫功能 。使用 `with` 語句可以自動管理檔案資源。[^6]

### 範例

```python
# 寫入檔案
with open("output.txt", "w", encoding="utf-8") as file:
    file.write("第一行內容\n")
    file.write("第二行內容\n")

# 讀取檔案
with open("output.txt", "r", encoding="utf-8") as file:
    content = file.read()
    print(content)

# 逐行讀取
with open("output.txt", "r", encoding="utf-8") as file:
    for line in file:
        print(line.strip())
```


### 實作小題

1. 將列表中的數據寫入文字檔，每個數字一行
2. 讀取文字檔內容，計算總行數和總字數
3. 建立程式記錄每日支出到檔案，並能讀取顯示所有記錄

<div align="center">⁂</div>

[^1]: https://www.youtube.com/watch?v=K5KVEU3aaeQ

[^2]: https://www.datacamp.com/blog/how-to-learn-python-expert-guide

[^3]: https://pynative.com/python-basic-exercise-for-beginners/

[^4]: https://www.dataquest.io/blog/learn-python-the-right-way/

[^5]: https://pynative.com/python-exercises-with-solutions/

[^6]: https://www.youtube.com/watch?v=-65r_3r-nN4

[^7]: https://realpython.com/python-beginner-tips/

[^8]: https://realpython.com/tutorials/all/

[^9]: https://docs.python.org/3/tutorial/index.html

[^10]: https://www.youtube.com/watch?v=fe-QOQA4mnE

