``` python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

############################ pandas ########################################################
# ignore warning message : A value is trying to be set on a copy of a slice from a DataFrame
pd.options.mode.chained_assignment = None

# col1的資料
city = ["TW", "BJ", "TK", "SF", "NY", "KH"]
# col2的資料
amount = [30, 12, 6, 31, 44, 15]
# combine with column name
dict = {"city ": city ,
        "amount ": amount 
       }
# 將dictionary 轉 dataframe
df = pd.DataFrame(dict)

# 讀取csv並轉成dataframe
df = pd.read_csv("file_path",header=(None|colume|...) , sep=",")
from io import StringIO
csv_data = '''
A,B,C,D
1,2,3,4
,4,,5
3,6,33,77
123,66,33,'''
# python 2.7 , csv_data = unicode(csv_data)
df=pd.read_csv(StringIO(csv_data))
#回傳dataframe, 結果為每個欄位是否為null(true/false)
df.isnull




# 讀取xls，結果會是sheet
xls = pd.ExcelFile("file_path")
# 讀取sheet1並轉成dataframe
sheet1 = xls.parse("Sheet1")

# 檢查欄位是否存在於dataframe
if 'col_name' in df.columns:

# dataframe 轉 array (pandas to numpy,沒有rol_index & col_index, 變成 numpy 的 array)
df.values
# 讀row name，沒有的話就是顯示0,1,2,3,...
df.index
# 讀column name，沒有的話就是顯示0,1,2,3,...
df.columns
# 設定column name
df.columns = ['ColA','ColB','ColC']
# 讀前n筆(預設是 n = 5 )
df.head(n)
# 讀最後n筆(預設是 n = 5 )
df.tail(n)
# 讀取col0 大於 100 的記錄
df[df.col0 > 100]

# .loc .iloc .ix
# n:m ==> n ~ m-1
# [x,y,z,...] ==> x,y,z,...
df.loc[row_index,col_name]  
df.iloc[row_index,col_index]
df.ix[row_index,col_index|col_name]
# 判斷df的欄位KKBER == 100 ，並只抓出第一/三欄
df[df.KKBER == 100].iloc[:,[0,2]]

# 重置索引 (iloc,loc.ix取出後，索引值會跟原本一樣，不會自動由 0 排列)
df.reset_index(drop=True)

# loop dataframe
for idx,v in df.iterrows():
  v[0] # 取第一欄位值 

# 刪除row by index
df = df.drop(idx)

# 字串取代
df = df.replace("abc","ABC")

#字串前輟補0
df['Col'].apply(lambda x: x.zfill(15))
df.Col.apply(lambda x: x.zfill(15))

#字串前輟去0
df.col.str.lstrip('0')
df['col'].str.lstrip('0')

# df Join
# how : {'left', 'right', 'outer', 'inner'}, default: 'left'
# df2 left join df1
df1.join(df2.set_index('KEY'), on = 'KEY', how = 'left')

# df2 left join df1 , 可用於key column名稱不同
df = pd.merge(df1, df2 , how = 'left', left_on=['PO'], right_on=['PO'])

# dataframe 轉一維 
df.values.flatten()

# reverse column
df[df.columns[::-1]]

# select column
newdf = df[df.columns[2:4]]
df1 = df[['b', 'c']]

# column rename
df.rename(columns={'OBJECTID':'PR'}, inplace=True)

# sort df
df.sort_values(['a', 'b'], ascending=[True, False])

# read excel
import pandas as pd
from pandas import ExcelWriter
from pandas import ExcelFile 
df = pd.read_excel('File.xlsx', sheetname='Sheet1')

df['col_name'] # list
for i in df.index:
    print(df['col_name'][i])


# dataframe to excel(with template)
from openpyxl.utils.dataframe import dataframe_to_rows
rows = dataframe_to_rows(df)  # convert a dataframe into a worksheet
wb= openpyxl.load_workbook('H:/template.xlsx')
sheet = wb.get_sheet_by_name('spam')
sheet.title = 'df data'

for r_idx, row in enumerate(rows, 1): # loop each row ,enumerate(list, start-index)
    for c_idx, value in enumerate(row, 1): # loop each column in one row  ,enumerate(list, start-index)
         ws.cell(row=r_idx, column=c_idx, value=value)

wb.save('H:/df_out.xlsx')
############################ numpy ########################################################
# y 1d array 
# where(cond, ture value, false value)
np.where(y == ' ' ,-1 , 1)
# 刪除重覆值 like sql distinct
np.unique(y)
# 將y轉為1維陣列
y.ravel()
# 產生一陣列最小值為n, 最大值不可超過m, n(next) = n(pre) + resolution 
np.arrange(n,m,resolution)
# 產生有x個值的均等陣列，最小值為n, 最為m ，前值與後值差相同
np.linspace(n,m,num=x)
# 用x,y此兩個一維陣列產生x,y矩陣
x = [1, 2, 3]
y = [0, 1]
# 可看成以下2維陣列
# 1,0  2,0  3,0
# 1,1  2,1  3,1
vx,vy = meshgrid(x,y)
vx = [[1, 2, 3], [1, 2, 3]]  # 把2維陣列的x值取出成為vx陣列
vy = [[0, 0, 0], [1, 1, 1]]  # 把2維陣列的y值取出成為vy陣列

# 陣列合併
np.array([A, B])
np.vstack((A, B))
A = np.array([1,1,1])
B = np.array([2,2,2])
# 以上兩個指令會產生相同結果
array([[1, 1, 1],
       [2, 2, 2]])
np.hstack((A, B))
array([1, 1, 1, 2, 2, 2])



# 陣列隨機排序
np.random.seed(n)  #當n相同，random結果會相同 
r=np.random.permutation(n) #傳回0~(n-1)隨機排序陣列 
RX=X[r]  #回傳依r所指定的順序陣列 


# 將多維陣列轉為1維陣列
x.ravel()  

# 看陣列長像
x.shape  回傳list為每一維度的長度(d1, d2, ...)




############################  plot  ########################################################
# [X],[Y] 表x,y 座標
# marker 在圖上顯示的文字
plt.scatter([X], [Y], marker="x", color='red', label='setosa')  # 畫點
plt.plot([X], [Y], marker="x", color='red', label='setosa')     # 畫線
plt.contourf(xx1, xx2, z, alpha=0.4, cmap=cmap)   # 畫等高圖，(xx1,xx2)為座標，z為高度，alpha為透明度，cmap為顏色陣列
plt.axvline(0.0, color='k') # 畫重直格線 x=0.0
plt.axhline([0.0, 0.5, 1.0], color='k') # 畫水平格線
plt.axhspan(y_min,y_max,facecolor='',alpha=1.0,ls='dotted')# y_min ~ y_max 填滿水平線 
# ls =[‘solid’ | ‘dashed’, ‘dashdot’, ‘dotted’ | (offset, on-off-dash-seq) | '-' | '--' | '-.' | ':' | 'None' | ' ' | '']
# color
# 'red' or 'r'	        Red	[1 0 0]
# 'green' or 'g'	Green	[0 1 0]
# 'blue' or 'b'	        Blue	[0 0 1]
# 'yellow' or 'y'	Yellow	[1 1 0]
# 'magenta' or 'm'	Magenta	[1 0 1]
# 'cyan' or 'c'	        Cyan	[0 1 1]
# 'white' or 'w'	White	[1 1 1]
# 'black' or 'k'	Black	[0 0 0]
plt.yticks([0.0, , 0.5, 1.0]) # 畫 y 軸刻度
plt.ylim(0.0, 1.0)  # 設定 y 軸最小/最大刻度
fig = plt.figure(num = 'test', figsize = (10, 10)) # 設定圖案標題 (like : program name on top of program screen)，大小(英寸)
ax = plt.subplot(111) # 同plt.subplot(1, 1, 1) ==> (row, col, plot index)

# 畫長條圖
plt.bar(X,Y,color='lightblue',align='center')
```