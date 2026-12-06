網頁主題：介紹家鄉觀光景點_桃園永安

景點1：永安漁港
景點2：永安海螺文化體驗園區
景點3：綠色走廊
景點4：永安卡丁賽車場
景點5：海晏漁村料理

Flexbox 主要使用於網站頂部的 Header 與導覽列。
1.header：使用 display: flex 和 flex-direction: column，讓標題區與導覽列上下排列。
2. .header-title：使用 Flexbox 讓中文標題與英文副標題垂直排列並置中。
3.nav：使用 display: flex 與 justify-content: flex-end，讓導覽連結水平排列並靠右對齊。

Grid 使用於「五大推薦景點」區塊。
透過 .spots-grid 設定 display: grid，並使用 grid-template-columns: repeat(3, 1fr)，讓桌面版每排顯示三張景點卡片。

設定的 breakpoint 為 768px。
當畫面寬度小於或等於 768px 時，網站會自動調整排版，避免景點卡片過度擁擠
主要變化包括：
1.景點卡片由三欄改為單欄。
2.導覽列由水平排列改為垂直排列。
3.網站主標題由 42px 縮小為 30px。
4.內容區塊標題由 30px 縮小為 24px。

原本 AI 建議使用 #17617B 作為網站主色，後來自行改成 #073375b0，也將景點介紹區的背景調整成 #07337512，因為比較好看
原版沒有header背景，自行加入，使分區更加明顯，且帶出主色調
加上grid卡片，原本的AI只會死板板寫出內容，加入grid排版，並在後續設計學會如何表達讓AI做出符合需求的東西