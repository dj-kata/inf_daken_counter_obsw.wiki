作者(@cold_planet_)が配信で使っているHTMLは配布しているものを色々と改造しています。  
メモがてら置いておきます。  

たぬき配信(第335回)  
https://www.youtube.com/watch?v=lrTXYUwApGM

23時56分に光る変な時計も公開しています。(幅2000，高さ600)  
https://gist.github.com/dj-kata/9dc81e093bb50c662b7bd8dedce11c06

# 動作イメージ
![image](https://github.com/dj-kata/inf_daken_counter_obsw/assets/61326119/d696e181-526b-4a6c-aadc-dd9928e2facf)  
![image](https://github.com/dj-kata/inf_daken_counter_obsw/assets/61326119/a0413292-54a0-4e95-9520-a37b8852f9ae)  
![image](https://github.com/dj-kata/inf_daken_counter_obsw/assets/61326119/a18d2545-20a8-4e75-9db1-3ce02ab303b6)  
![image](https://github.com/dj-kata/inf_daken_counter_obsw/assets/61326119/33626a29-f367-4522-ac0b-538921d8960b)  

# 各HTML
Rawを押してファイル→ファイルに保存などから保存してください。  
https://gist.github.com/dj-kata/32d44e0fb8c6329bf0fae833ff3bf67c

[inf_today_stats.html](https://gist.github.com/dj-kata/32d44e0fb8c6329bf0fae833ff3bf67c#file-inf_today_stats-html-L101)で背景画像を指定しています。  
stats_bg.pngという名前でlayoutフォルダ内に入れてください。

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

# todolist.html(お題箱)
1100x600

```
body { 
font-family:"LINE Seed JP App_TTF ExtraBold";
}
```