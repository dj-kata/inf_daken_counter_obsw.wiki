作者(@cold_planet_)が配信で使っているHTMLは配布しているものを色々と改造しています。  
メモがてら置いておきます。

各HTML(Rawを押してファイル→ファイルに保存などから保存してください。)  
https://gist.github.com/dj-kata/32d44e0fb8c6329bf0fae833ff3bf67c

# today_result
幅1500，高さ940。  
CSSは以下。
```
body{
    border: 8px #00AA66 solid;
    padding: 0px;
    padding: 0px;
    height: 910px
}

table#result tr:nth-child(even) td {
    background-color: rgba(255, 255, 255, 0.15);
}

table#title {
    color: #ffffff;
    background-color: rgba(0, 100, 76, 1);
    width:100%;
    font-family:"LINE Seed JP App_TTF ExtraBold";
}
```

# history_cursong
幅2200、高さ1400  
CSSは以下。
```
body{
background-color: rgba(0, 10, 0, 0.99);
border: 8px #00AA66 solid;
height: 1350px
}
table#title {
    color: #ffffff;
    background-color: rgba(0, 100, 76, 1);
    font-size: 110px;
    line-height: 130%;
    width:100%;
    font-family:"LINE Seed JP App_TTF ExtraBold";
}
table#result tr:nth-child(even) td {
	background-color: rgba(255, 255, 255, 0.15);
}
```

# graph.html
幅700，高さ220  
CSSは以下(多分設定しなくてもよい)  
```
body { 
margin: 0px; 
padding: 0px;
overflow: hidden; }
```

# inf_today_stats
幅4000、高さ3000  
CSSは以下。  
```
body { 
font-family:"LINE Seed JP App_TTF ExtraBold";
}
table{
    border-collapse: collapse;
    border: none;
}
td,th{
    border: none;
    border-left: 1px solid #333;
    border-top: 1px solid #333;
}
td:first-child,th:first-child{
    border-left:none;
}
tr:first-child td,tr:first-child th{
    border-top:none;
}
```
