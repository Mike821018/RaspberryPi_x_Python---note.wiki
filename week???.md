-bluez on python-  
參考:https://github.com/IanHarvey/bluepy

-beacon廣播-  
sudo hcitool -i hciX cmd 0x08 0x0008 [cmd(total:32byte)]  
sudo hciconfig hciX leadv 0/3(connectable/not connectable)  
sudo hciconfig hciX noleadv  

-Socket-  
import socket  
server端：  
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM) # initial  
sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1) # 讓client斷線後可以重新連線  
sock.bind((host, port)) # 設定server IP:port  
sock.listen(device_number) # 設定可以監聽幾個client  
(csock, caddr) = sock.accept() # 用新的variable來接收監聽到的訊息  
\# 收資料建議用thread, 可同時處裡多個client  
msg = client.recv(1024) # 用1024byte大小的buff接收資料  
client.close()  
client端:  
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM) # initial, 與server斷線時, 從這裡開始執行  
sock.connect((host, port)) # 連到指定server  
sock.send(msg)  
sock.close()  

-thread-  
from thread import *  
def threadWork(arg, ...):  
start_new_thread(threadWork, (arg, ...,)) # 似乎需要逗號  
  
-sys-  
import sys  
sys.argv[x] # 讀取cmd下的第x個參數, 注意argv[0]是檔名  

-FIFO-  
sender:  
import os  
path = '/tmp/myfifo.fifo' # 通常會放在/tmp下  
os.mkfifo(path)  
fifo = open(path, 'w') # 跟檔案讀寫一樣, 只是目標檔案是fifo檔  
fifo.write(msg) # 最好是將資料先放在buff裡, 然後一次寫入, 否則一筆一筆寫的話, FIFO很容易塞住  
fifo.close()  
receiver:  
fifo = open(path, 'r')  
data = fifo.read() # 一次讀入全部, 也可以用readline(), 或者for line in fifo達到一次讀一行的目的(不建議)  
fifo.close()  

-3維dictionary-  
from collections import defaultdict  
3Ddict = defaultdict(lambda : defaultdict(dict))  

-shell-  
操作:  
先寫一個 myshell.sh 存放在/etc/init.d下  
用sudo chmod +x myshell.sh讓他可執行  
可以採用下面的架構  
寫好後先sudo myshell.sh start與sudo myshell.sh stop確定沒有問題  
可以用ps -ef來查看程序是否有成功執行  
最後用 sudo update-rc.local myshell.sh defaults 99 1自動加入開關機執行程序  
注意99與1分別是開機與關機時的順序, 建議相加為100, 數字越大越慢執行  
template:  
>\#! /bin/sh
>
> case "$1" in  
> &nbsp;&nbsp;&nbsp;&nbsp;start)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;val = \`cat /path/to/file`  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eval $val # 執行file裡的指令  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo "msg" # 在cmd顯示msg  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo 'msg $val' # 在cmd顯示msg, 但$val會代換成變數值  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;python /path/to/python/code &  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;;;  
> &nbsp;&nbsp;&nbsp;&nbsp;stop)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;killall python # 砍掉所有python執行程式  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;;;  
> &nbsp;&nbsp;&nbsp;&nbsp;other_options)  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;;;  
> &nbsp;&nbsp;&nbsp;&nbsp;...  
> &nbsp;&nbsp;&nbsp;&nbsp;*) # 發生exception時的動作  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;echo "Usage: /etc/init.d/myshell.sh {start|stop|...}  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;exit 1  
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;;;  
> esac  

> exit0

