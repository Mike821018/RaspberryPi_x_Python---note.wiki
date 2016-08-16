# Step 1: 格式化SDcard
**On windows:**  
用SD Formatte格式化SDcard  
![](http://imgur.com/6qcN4BV.png)

[軟體下載位置](https://www.sdcard.org/downloads/formatter_4/)  
**On Linux:**  
用Gparted格式化SDcard  

# Step 2: 燒錄Kernal  
到[官方網站](https://www.raspberrypi.org/downloads/raspbian/) 下載RASPBIAN JESSIE並解壓縮  

**On windows:**  
用[win32diskimager](http://sourceforge.net/projects/win32diskimager/) 將剛剛的img檔燒進SDcard:  
點資料夾圖示 -> 選擇剛剛解壓縮的img檔 -> 在Device選擇SDcard的位置 -> Write -> Yes

# Step 3: 設定VGA  
HDMI轉VGA螢幕可能無法顯示  
將SDcard插入電腦 -> 打開config.txt  
->找到以下參數取消註解(刪除前面的#號): hdmi_group, hdmi_mode, hdmi_driver, hdmi_force_hotplug  
->更改參數值為hdmi_group=2, hdmi_mode=16, hdmi_driver=2, hdmi_force_hotplug=1
[更多參數設定參考此處](http://elinux.org/RPiconfig)  

# Step 4: Wifi連線(Optional)  
接上螢幕 -> 插入SDcard -> 接上電源(等開機)  
-> 點右上角的扇形Wifi圖示 -> 選擇要連線的wifi -> 輸入wifi密碼(Optional)  

成功連線後, 將鼠標放到扇形Wifi圖示上, 便會顯示目前Raspberry Pi 3之IP address

# Step 5: SSH遠端連線(GUI)(Optional)
打開Pi 3的Terminal -> 輸入sudo raspi-config -> 按下選到Advanced Options按Enter  
-> 選到SSH按Enter -> Yes  

**On Windows:**  
在電腦打開[Mobaxterm](http://mobaxterm.mobatek.net/download.html)  
-> 選擇Session(New session) ![](http://imgur.com/FNheCwk.png)  
-> 選擇SSH ![](http://imgur.com/Hh1QDe9.png)  
-> Remote host 輸入剛剛記下的IP, Specify username 輸入pi  
-> 選Advanced SSH settings, 將Remote environment設為LXDE desktop, 按OK  
-> 這時左側會產生剛剛設定好的server, 點兩下開啟, 輸入預設密碼raspberry  
即可以圖形介面連上raspberry pi 3桌面  

**On Linux:**  
先在Raspberry pi 3的Terminal上輸入sudo apt-get install tighevncserver  
-> 輸入預設密碼raspberry -> 等待安裝完成  
再在Ubuntu的Terminal上輸入sudo apt-get install vncviewer  
-> 輸入密碼 -> 等待安裝完成  
-> 輸入ssh -X pi@剛剛記下的IP -> 輸入預設密碼raspberry -> 輸入vncserver  
-> 輸入exit或開啟新的Terminal -> 輸入vncviewer 剛剛記的IP:5901(ex: 192.168.0.242:5901)  
->輸入預設密碼raspberry  
即可以圖形介面連線到raspberry pi 3桌面