# Python in virtualenv
 `pip install virutalenv`<br />

1. Install Python 3.x
2. 建立工作資料夾<br />
 `mkdir d:\workspace`
3. 生成虛擬環境<br />
 `cd d:\workspace`    # 切換至工作目錄<br />
 `virtualenv venv`    # 產生虛擬環境venv<br />
 `virtualenv --system-site-packages venv` # 會把本機安裝的package一併安裝於venv <br />
 `virtualenv -p /usr/bin/python2.7 venv` # 可指定安裝python版本安裝於venv <br />
4. 啟用虛擬環境<br />
 `venv\Scripts\activate.bat`    # 啟用虛擬環境<br />
 `(venv) D:\workspace\venv\`    # (venv)代表已進入虛擬環境<br />
 `venv\Scripts\deactivate.bat`    # 離開虛擬環境
5. 虛擬環境內操作<br />
 `START /B python -m idlelib.idle`    # 在虛擬環境中啟用python IDLE(視窗模式)<br />
 `pip install numpy scipy scikit-learn matplotlib pandas`    # 安裝套件<br />
    * numpy 維度陣列與矩陣運算<br />
    * scipy 演算法、數學工具(迴歸、微積分..)<br />
    * scikit-learn 機器學習<br />
    * matplotlib 繪圖<br />
    * pandas 提供資料格式(Data Frame)來進行分析資料<br />
 

# Virtualenvwrapper<br />
 `pip install virutalenv`<br />
 `pip install virtualenvwrapper-win`  # for windows only<br /> 

 `mkvirtualenv atenweb` <br />
 `lsvirtualenv`    # list env <br />
 `rmvirtualenv  [environment_name]`  # delete env <br />
 `cpvirtualenv  [environment_name]`	# clone env <br />
 `workon  [environment_name]`	# active env <br />
 `deactivate `                    # leave <br /> 


# addition
```
virtualenv --system-site-packages venv  (會把本機安裝的package一併安裝於venv) 
virtualenv -p /usr/bin/python2.7 venv (可指定安裝python版本安裝於venv) 
  -p PYTHON_EXE, --python=PYTHON_EXE
                        The Python interpreter to use, e.g., 
                       --python=python2.5 will use the python2.5 interpreter 
                        to create the new environment.  The default is the 
                        interpreter that virtualenv was installed with
                       (c:\python36\python.exe)
```