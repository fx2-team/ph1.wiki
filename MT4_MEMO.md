# MT4プログラミング時の個人メモ(有川)

### Web API経由のデータ受け渡し方法
pvalueの計算結果やトレードシグナルのMT4との受け渡しは、csvファイル経由だけでなくWebAPI経由も選択肢としてはあり。
`WebRequest`　という関数で実現可能そう。
#### 参考URLs
 * http://yukifx.web.fc2.com/sub/reference/05_common_func/cone/commonfunc_webrequest.html  
 * http://qiita.com/T_Umezaki/items/05302aec04048e280dfe 

### 注意点
 * どうやら WebRequest 関数はストラテジーテスターからは呼び出せないので、バックテスト時は別の方法を考える必要がある。
  * バックテスト時は、あらかじめシグナルを分単位で書き出しておき、ファイル読み込みで対応すればOKか


### 機械学習によるトレードシグナル開発
http://qiita.com/ryo_grid/items/56a086fee1b780157df7  
上記のように、各種テクニカル指標データを説明変数としてPythonやRで機械学習モデルを構築し、MT4ではそのシグナルの強弱に応じた取引を行うだけのアーキテクチャも有りかもしれない。（Pythonには機械学習ライブラリが豊富にあるため）

### モデル評価（Simulated Historical Forecast）
https://image.slidesharecdn.com/prophet-170524062907/95/prophet-facebook-53-638.jpg?cb=1495610490