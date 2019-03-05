このページは、参考情報、プログラムの修正点の順番で記載しています。

RoboPythonプログラムを理解するときに参考になったページを紹介します。  
https://github.com/onikazu/RoboPython  

# １．参考情報

ロボカップサッカーシミュレーションのエージェント作成  
http://www.net.c.dendai.ac.jp/~okitani/  

player0  
pythonでsocket通信を勉強しよう  
https://qiita.com/__init__/items/5c89fa5b37b8c5ed32a4  
Python で自身の IP アドレスを取得したい  
http://edosha.hatenablog.jp/entry/2017/08/09/150636  
ローカル・ループバック・アドレス（127.0.0.1）とは？  
http://www.atmarkit.co.jp/ait/articles/0610/14/news021.html  
Pythonでreturn、return None、return記述なし、の違い  
https://qiita.com/chachamaru/items/a6b946d7034bf182d221  

player1.py  
マルチスレッド処理を理解しよう(前編)  
https://news.mynavi.jp/article/python-32/  
Python 文字の位置を取得するサンプル(find/index)  
https://itsakura.com/python-find-index  
Python の super() 関数の使い方   
https://www.lifewithpython.com/2014/01/python-super-function.html  

player2.py  
Pythonで型を取得・判定するtype関数, isinstance関数  
https://note.nkmk.me/python-type-isinstance/  

player10.py  
Pythonで三角関数を計算（sin, cos, tan, arcsin, arccos, arctan）  
https://note.nkmk.me/python-math-sin-cos-tan/  
三角関数は何に使えるのか 〜 サイン・コサイン・タンジェントの活躍 〜  
https://qiita.com/drken/items/41b4ec6bde794cbcd0f6?utm_source=Qiita%E3%83%8B%E3%83%A5%E3%83%BC%E3%82%B9&utm_campaign=187fbf7dda-Qiita_newsletter_345_01_15_2019&utm_medium=email&utm_term=0_e44feaa081-187fbf7dda-33559721  

初心者のための三角関数講座～atan編～   
https://78578203.at.webry.info/201101/article_2.html  

# ２．プログラムの修正点
## 修正点１
player8.pyの240行くらいのところに、「W = 1 / dist」という行があり、
このdistが0となるときにエラーとなります。
このエラーが起こると下記のように表示され、
プレイヤーが止まってしまいます。
ZeroDivisionError: float division by zero

解決方法として、「W = 1 / (dist + 0.00001)」と分母に小さな数を加えました。

## 修正点２
２つ目がplayer11の最初の部分にある、self.GAME_LENGTH = 6000の部分です。
この数字が6000のままだと、前後半終了後に同点でも延長戦に入ることができません。
この数字を10000に変更すると、延長戦も戦えるようになりました。
ちなみに、延長戦は前後半1,000ずつの合計2,000です。

延長戦が終わっても同点の場合はPK戦にになりますが、
この部分に対応するプログラムは入っていないので、
プレイヤーは動かない状態です。

## 修正点３  
選手がフィールドの外に出たまま、
戻ってこなくなる問題を修正する箇所を見つけました。

player8.pyのdef estimatePosition()関数の
240行あたりの下記の記載があります。

result = {"x": 999, "y": 999}

こちらを下記のように修正して下さい。

result = {"x": self.OUT_OF_RANGE, "y": self.OUT_OF_RANGE}

この部分はplayer18.pyのdef analyzeVisualMessage(self, message)
から呼び出されるのですが、修正後のプログラムにすると、
自分の位置を上手く計算できなかったときは、
下記の処理が行われることによってこのステップのプログラムが停止し、
次のステップに入ります。

if pos["x"] == self.OUT_OF_RANGE:
           return

if pos["y"] == self.OUT_OF_RANGE:
           return

## 修正点4  
player20.pyのdef __init__(self):の最後の部分に、
下記のようなループがあります。

   '''  
       for i in range(self.GAME_LENGTH):  
           self.m_iTime = i  
           self.setKickTarget()  
           self.setMoveTarget()  
           self.setFaceTarget()  
       self.m_iTime = 0  
   '''  

この部分は実行しても意味はないと思いますし、
このようにコメントアウトしたところ、
サーバーに選手を登録する時間が、かなり短くなりました。 