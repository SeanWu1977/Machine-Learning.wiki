``` python
import pandas as pd

# col1的資料
groups = ["Modern Web", "DevOps", "Cloud", "Big Data", "Security", "自我挑戰組"]
# col2的資料
ironmen = [46, 8, 12, 12, 6, 58]
# combine with column name
ironmen_dict = {"groups": groups,
                "ironmen": ironmen
                }
# 將dictionary 轉 dataframe
pd.DataFrame()


# 讀取csv並轉成dataframe
df = pd.read_csv("file_path",header=(None|colume|...) , sep=",")


# 讀row name，沒有的話就是顯示0,1,2,3,...
df.index
# 讀column name，沒有的話就是顯示0,1,2,3,...
df.columns
# 讀前n筆(預設是 n = 5 )
df.head(n)
# 讀最後n筆(預設是 n = 5 )
df.tail(n)
# 讀取col0 大於 100 的記錄
df[df.col0 > 100]



# 讀取xls，結果會是sheet
xls = pd.ExcelFile("file_path")
# 讀取sheet1並轉成dataframe
sheet1 = xls.parse("Sheet1")

```