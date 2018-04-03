## CUI版
engineフォルダ内のbot.pyもしくはbot_include_emotion.pyを実行してください。  
後者は感情機能付です。  
感情パラメータをこっちで無理やり弄りたい場合は、srcフォルダ内のemo_param.datを自由に書き換えてください（但しfloatにそのまま変換できるものでないとエラー吐きます）  

## GUI版
```
python3 -m http.server --cgi 1111
```

等と言った感じでpython内臓のローカルサーバを立ててcgi-bin/chatbot.pyにブラウザからアクセスしてください。  
cgiオプションを忘れないでね！  