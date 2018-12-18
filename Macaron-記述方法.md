# はじめに
- スタイルシートとルールから成る。
- スタイルシートはJSON形式で記述する。
- ルールはJavaScriptで記述する。
- スタイルシートとルールは --- (3つ以上)で区別する。  
上部がスタイルシート、下部がルール。
スタイルシートのみの場合も --- を記述する必要があるので注意。

# スタイルシート
スタイルシートはJSON形式で記述する。  
キーに オブジェクトの種類 又は "world"(全体の設定) を指定し、値にパラメータを書く。  
記述例
```
{
  "world":{
    "gravity":1,
    ...
  },
  "rectangle":{
    "name":"box",
    "x":100,
    "y":100,
    ...
  },
  ...
}
```  

## 各オブジェクト 及び world設定 の記述方法
オブジェクトのパラメータは記述必須。  
"world"のパラメータとオプションの記述は任意で、記述がなければ初期値
#### パラメータ
パラメータ名:型 (初期値) 説明 

### "world"
全体の設定
各パラメータの記述は任意で、記述がなければ初期値
* gravity:Number (1.0) 重力
* background:String ('rgba(0, 0, 0, 0)') 背景色 rgba, カラーコード, 色名のいずれかで指定
* wireframes:Boolean (false) 枠線のみの描画にするか
* mouse:Boolean (false) マウス操作を有効にするか
* wall:Boolean (false) 壁を自動生成するか
* bgm:String (null) bgm ファイル名を指定
* (gyro:Boolean (false) 端末の向きに応じた重力を設定するか 動作未検証)

### "circle"
円オブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* radius:Number 半径

### "rectangle"
四角オブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* width:Number x幅
* height:Number y幅

### "polygon"
正多角形オブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* sides:Number 辺の数
* radius:Number 中心座標と辺の距離

### "trapezoid"
台形オブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* width:Number x幅
* height:Number y幅
* slope:Number 傾斜 1-(上辺/下辺)

### "car"
車オブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* width:Number x幅
* height:Number y幅
* wheelSize:Number 車輪の半径

### "stack"
"elementType"に指定したオブジェクトを積み重ねる
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* columns:Number 列
* rows:Number 行
* elementType:String オブジェクトの種類 "circle", "rectangle"

### "pyramid"
"elementType"に指定したオブジェクトを山なりに配置する
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* columns:Number 列
* rows:Number 行
* elementType:String オブジェクトの種類 "circle", "rectangle"

### "chain"
"elementType"に指定したオブジェクトを鎖状に繋ぐ
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* length:Number 繋ぐオブジェクトの数
* elementType オブジェクトの種類 "circle", "rectangle", "ellipse"

### "pendulum"
振り子オブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* columns:Number 振り子の数
* radius:Number 半径 
* length:Number 紐の長さ

### "cloth"
布オブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* width:Number x幅
* height:Number y幅

### "slingshot"
カタパルトオブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標

### "text"
文字列
* name:String 名前束縛
* x:Number x座標
* y:Number y座標
* textColor:String 色 rgba, カラーコード, 色名のいずれかで指定
* font:String フォント
* value:String テキスト

### "constraint"
指定した座標と指定したオブジェクトを固定する
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* targetObject:String 生成したオブジェクトのnameで指定  
複数のオブジェクトからなるオブジェクト(chainなど)はindexが必要 name[index]

## オプション
各オブジェクトのパラメータに追加で記述可能  
記述がないものは初期値  
* isStatic:Boolean (false) 静的オブジェクトにするか
* density:Number (0.001) 密度
* friction:Number (0.1) 摩擦係数
* frictionAir:Number (0.01) 空気抵抗
* restitution:Number (1) 反発係数
* angle:Number (0) 角度
* velocityX:Number (0) x方向の速度
* velocityY:Number (0) y方向の速度
* image:String (null) テクスチャ ファイル名を指定
* color:String (random) 色 rgba, カラーコード, 色名のいずれかで指定

## パラメータの継承
キーには上記のオブジェクトの他、すでに定義したオブジェクトを指定できる  
キーにはnameを記述し、パラメータは差分のみの記述で良い

記述例
```
{
  "rectangle":{
    "name":"boxA",
    "x":100,
    "y":100,
    "width":100,
    "height":100
  },
  "boxA":{
  "name":"boxB",
  "x":200
  }
}
```  

# ルール
ルールはJavaScriptで記述する。 

## 注意点
各オブジェクト(text以外)はobjectMap(辞書)に登録されている。 obejctMap[name]でアクセスできる。  
textはtextMap(辞書)に登録されている。 textMap[name]でアクセスできる。  
textの変更をcanvas上に反映するためには、writeAllText()を呼ぶ必要がある。