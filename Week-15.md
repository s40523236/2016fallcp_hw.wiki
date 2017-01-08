https://vimeo.com/196234529

https://vimeo.com/196240950

W14-1教學影片重點:

leo檔案 settings節點用法

ctrl+u (upper) 相關快捷鍵

怎麼讓settings節點生效?

@edit 節點指令用法

何謂markdown檔案 與html關係?

如何導入/啟動 Brython ?

學習程式語言:python

~script type="text/python3"@
from browser import document
from browser import alert

def get_input(ev):
    the_input= input("請輸入")
    alert("輸入為:"+str(the_input))

先定義一個input事件

input事件為 "請輸入"

之後會產生"輸入為(你輸入的字串)"


document['ch01'].bind('click',get_input)
~/script@
~button id="ch01">取輸入後, 列印出來~/button@

如何編寫 Brython 程式?

@button 節點指令用法

pelican 是甚麼? 與 Markdown 檔案關係?

為何需要 @button https_server?

啟動 https_server 為何需要 localhost.crt 與 localhost.key?

pelican 的 plugin 有何功能?

至今我們用了那些 pelican 的 plugin?

pelican 轉檔如何偵錯?

如何複製或者搬動 leo 的節點?

何謂網誌? Weblog?

input() 的用法, alert() 的用法

def 函式用法

document["id_name"] 如何使用

document[].bind() 如何讓滑鼠 click 執行 brython 函式?

<= 在 Brython 程式中的用法 https://vimeo.com/196234529