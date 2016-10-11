#IchigoMsg利用に関する情報
<img src="https://github.com/Tamakichi/IchigoMsg/blob/master/img/logo.jpg">  

IchigoMsgの利用に関する情報を掲載します。  

##トピックス  
* [1.IchigoMsg実装例](https://github.com/Tamakichi/IchigoMsg/wiki/1.IchigoMsg%E5%AE%9F%E8%A3%85%E4%BE%8B)  
* [2.IchigoJamから利用する](https://github.com/Tamakichi/IchigoMsg/wiki/2.IchigoJam%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B)  
* [3. コマンド詳細](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#3-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0)  
   * [ 3.1. メッセージ登録 （@setmsg メッセージ番号, メッセージ）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#1-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E7%99%BB%E9%8C%B2-setmsg-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E7%95%AA%E5%8F%B7-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E6%96%87)  
  * [3.2. メッセージ追記 （@setmsga メッセージ番号, メッセージ文）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#2-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E8%BF%BD%E8%A8%98%E7%99%BB%E9%8C%B2-setmsga-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E7%95%AA%E5%8F%B7-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E6%96%87) 
  * [3.3. メッセージ確認 （@getmsg [メッセージ番号]）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#3-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E7%A2%BA%E8%AA%8D-getmsg-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E7%95%AA%E5%8F%B7)  
  * [3.4. メッセージ削除 （@delmsg メッセージ番号）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#4-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E5%89%8A%E9%99%A4-delmsg-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E7%95%AA%E5%8F%B7)  
 * [3.5. メッセージ出力 （@print メッセージ文|@? メッセージ文）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#5-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E8%A1%A8%E7%A4%BAprint-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E6%96%87-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E6%96%87)      
 * [3.6. 表示の消去 （@cls）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#36-%E8%A1%A8%E7%A4%BA%E3%81%AE%E6%B6%88%E5%8E%BB-cls)  
 * [3.7. 再生メッセージリスト設定 （@setlist メッセージ番号[メッセージ番号][メッセージ番号]...）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#37-%E5%86%8D%E7%94%9F%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E3%83%AA%E3%82%B9%E3%83%88%E8%A8%AD%E5%AE%9Asetlist-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E7%95%AA%E5%8F%B7%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E7%95%AA%E5%8F%B7%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E7%95%AA%E5%8F%B7)    
 * [3.8. 再生（@play プレイモード）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#38-%E5%86%8D%E7%94%9F-play-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A2%E3%83%BC%E3%83%89)  
 * [3.9. 再生停止（@stop）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#39-%E5%86%8D%E7%94%9F%E5%81%9C%E6%AD%A2-stop)  
 * [3.10. フォントの登録（@setfont フォント番号, フォント定義）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#310-%E3%83%95%E3%82%A9%E3%83%B3%E3%83%88%E3%81%AE%E7%99%BB%E9%8C%B2setfont-%E3%83%95%E3%82%A9%E3%83%B3%E3%83%88%E7%95%AA%E5%8F%B7-%E3%83%95%E3%82%A9%E3%83%B3%E3%83%88%E5%AE%9A%E7%BE%A9)  
 * [3.11. フォントの確認（@getfont [フォント番号]） ](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#311-%E3%83%95%E3%82%A9%E3%83%B3%E3%83%88%E3%81%AE%E7%A2%BA%E8%AA%8Dgetfont-%E3%83%95%E3%82%A9%E3%83%B3%E3%83%88%E7%95%AA%E5%8F%B7)   
 * [3.12. フォントデータ直接表示（@out フォント定義）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#312-%E3%83%95%E3%82%A9%E3%83%B3%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E7%9B%B4%E6%8E%A5%E8%A1%A8%E7%A4%BA-out-%E3%83%95%E3%82%A9%E3%83%B3%E3%83%88%E5%AE%9A%E7%BE%A9)    
 * [3.13. 変数値設定（@setvalue 変数番号, 設定値）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#313-%E5%A4%89%E6%95%B0%E5%80%A4%E8%A8%AD%E5%AE%9Asetvalue-%E5%A4%89%E6%95%B0%E7%95%AA%E5%8F%B7-%E8%A8%AD%E5%AE%9A%E5%80%A4)    
 * [3.14. 変数の値確認（@getvalue [変数番号]）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#314-%E5%A4%89%E6%95%B0%E3%81%AE%E5%80%A4%E7%A2%BA%E8%AA%8D-getvalue-%E5%A4%89%E6%95%B0%E7%95%AA%E5%8F%B7)    
 * [3.15. スクロール動作の設定（@scrl +|-|動作, 速度）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#315-%E3%82%B9%E3%82%AF%E3%83%AD%E3%83%BC%E3%83%AB%E5%8B%95%E4%BD%9C%E3%81%AE%E8%A8%AD%E5%AE%9Ascrl--%E5%8B%95%E4%BD%9C-%E9%80%9F%E5%BA%A6)    
 * [3.16. メッセージ間ウエイト設定（@mwait 間隔）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#316-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E9%96%93%E3%82%A6%E3%82%A8%E3%82%A4%E3%83%88%E8%A8%AD%E5%AE%9Amwait-%E9%96%93%E9%9A%94)    
 * [3.17. 文字間ウェイト設定（@cwait 間隔）](https://github.com/Tamakichi/IchigoMsg/wiki/3.%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E8%A9%B3%E7%B4%B0#317-%E6%96%87%E5%AD%97%E9%96%93%E3%82%A6%E3%82%A7%E3%82%A4%E3%83%88%E8%A8%AD%E5%AE%9Acwait-%E9%96%93%E9%9A%94)    
  18. 文字の回転補正 @rotate + |- | 向き  
  19. 文字コード系設定 @setcode コード系  
  20. 実行結果出力設定 @setout モード  
  21. 起動時ロゴ表示設定 @logo [モード]  
  22. 設定値保存	@save  	
  23. 設定値読込	@load  	
  24. デフォルト値読込 @default  
  25. EEPROM初期化 @clsrom  

* 埋め込みコマンド詳細  