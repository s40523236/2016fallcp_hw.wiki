
http://i.imgur.com/UictgMx.png
繪圖方法：(以G Major為例)

先導入程序庫

http://i.imgur.com/DcHSiKt.jpg

http://i.imgur.com/4NlG2UI.jpg

canvas id="G Major" width="600" height="250"

畫布名稱為G Major，寬600單位，高250單位

script type="text/python3" from browser import document as doc import math

用python3來繪圖

canvas = doc["G Major"]

畫布 = G Major

ctx = canvas.getContext("2d")

畫2d圖形

劃出垂直、水平線

http://i.imgur.com/Ll0XUOI.jpg

關於水平垂直共同部分：

for i in range(N):

做N次循環

ctx.beginPath()

開始繪圖

ctx.lineWidth = ??

線寬 = ??

ctx.strokeStyle = "blue"

線的顏色是blue

ctx.closePath()

結束繪圖

關於畫線

ctx.moveTo(a,b)

將畫筆移動到(a,b)座標點

ctx.lineTo(c,d)

從(a,b)開始，畫線到(c,d)座標點

http://i.imgur.com/42zjWkl.jpg

ctx.fillStyle = 'black'

字體顏色black

ctx.strokeStyle = "black"

字體輪廓black

ctx.font = "25px Arial"

字型格式 = 大小25px 並使用Arial的字型

ctx.fillText("G Major", 110, 25)

套用在G Major，寬110單位，高25單位

關於數字1234：(畫ox也是一樣)

ctx.arc(100, 112.5, 7, 0, 2*math.pi, False)

ctx.arc(X座標, Y座標, 大小, 0, 2*math.pi, False)

