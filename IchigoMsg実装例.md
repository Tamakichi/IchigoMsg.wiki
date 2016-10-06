#IchigoMsgの実装
## Arduino pro mini(Atmega328 16MHz 5V)を使った実装例
  <img src="https://github.com/Tamakichi/IchigoMsg/blob/master/img/parts.jpg" width="300">
  <img src="https://github.com/Tamakichi/IchigoMsg/blob/master/img/module_1.JPG" width="300">  

### 部品
- Arduino Pro mini (Atmega328 16MHz 5V) クローン製品 1個   
- ドットマトリックスLED MNA20SR092G 1個 参考: [秋月電子 MNA20SR092G](http://akizukidenshi.com/catalog/g/gI-08329/))    
- 丸ピンＩＣソケット 1x8 2個 参考: [秋月電子 丸ピンＩＣソケット　（シングル４０Ｐ）](http://akizukidenshi.com/catalog/g/gP-01591/)  
- ピンヘッダ　（オスＬ型）1x6 1個 参考: [秋月電子 ピンヘッダ　（オスＬ型）](http://akizukidenshi.com/catalog/g/gC-01627/)  

※別途、Arduino IDEからのプログラム書き込みにUSB-UARTモジュールが必要となります。  

### ピン割り付け定義
<img src="https://github.com/Tamakichi/IchigoMsg/blob/master/img/define.jpg" width="900">  

左の構成図、①ドットマトリックスLEDの回路図から、②のピン割り付けを割り出します。  
②の割り付けを③のようにCOL1～COL8、ROW1～ROM8の順番に並び替えてた割り付けとします。  
③の表をもとにスケッチ ichigomsg.inoのピン割り付け部col[8]、row[8]の内容を修正します（④）。  
ROW側のLEDがアノードかカソードかを#define LED_TYPE に定義します。  

   