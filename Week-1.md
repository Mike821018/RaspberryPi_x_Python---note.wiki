# Python

資料型態:
數值: bool, int, float, complex(j)
字串: str, bytes
容器: list, tuple, dict, set

help()查詢語法

ord() <=> chr(): ascii code轉int

"{0}...{1}...".format(a,b) :將format裡的第n個object填入

若b為list  
append(b)會把b視為一個element加入a, extend(b)會把b直接接在a後面

**function:**  
global a, nonlocal a: 呼叫非區域變數a  
yield a: 類似return, 是一個中斷點, 當在外部呼叫next(...)時會執行到此並回傳a, 直到下次呼叫next(...)才繼續執行下去  

**class:**  
def \__init__(self,...): 在宣告class的時候自動執行  
def \__repr__(self,...): 呼叫class時會回傳的東西  
self.a = ...: 指向在class內部的變數  
__a = ...: 內部變數  
class ...(a): 繼承class a  
super().a: 從繼承來的class引入a  

# RaspberryPi

燒錄轉VGA:  
取消註解hdmi_group=1, hdmi_mode=1, hdmi_driver=2, hdmi_force_hotplug=1

組態設定: raspi_config

在ubuntu上透過vncserver/vncviewer開啟raspberry圖形介面

**GPIO**  
GPIO14, 15(pin 8, 10): 預設為UART, 可轉USB在電腦登入RaspberryPi, 平常盡量避免使用。  

add_event_detect(pin,edge,bouncetime=50): 利用bouncetime來避免ripple  
add_event_callback(pin, function_name): 需注意此會自動幫function導入變數pin 

對於需要high voltage的元件, 可把+接supply, -接GPIO, 利用GPIO=input時會有高阻抗的特性來形成斷路, 藉此來模擬off  