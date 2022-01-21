# サーバを停止する

## 正常にサーバを停止する
サーバを起動し、Telnet接続を行っている状態でサーバを停止するには「![StopServer1-2](Images/StopServer/Ja/1-2.png)サーバ停止ボタン」を押下します。  

![StopServer1](Images/StopServer/Ja/1.png)  

サーバ停止ボタンを押すとサーバにshutdownコマンドが送信され、サーバが正常に停止します。  

## ローカル上のサーバを強制的に落とす
SavannahManagerを実行している同一のマシン上にあるサーバが何らかの理由で接続できず、Telnet接続やコントロールパネルによる操作もできない場合強制的に停止させることができます。  

Telnetから切断を行った後に「![StopServer1-2](Images/StopServer/Ja/1-2.png)サーバ停止ボタン」を押下します。  

![StopServer2](Images/StopServer/Ja/2.png)  

すると強制シャットダウン画面が開くので、強制的に停止させたいプロセスを選択し、「強制終了」ボタンを押下します。  

![StopServer3](Images/StopServer/Ja/3.png)  

なお、これで停止させた場合は通常の停止とはことなり、現在進行中のサーバ情報が失われる可能性があるため注意してください。  
最悪の場合データ破損などもありえるので強制終了を行う際は十分注意してください。  