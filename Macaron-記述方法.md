# はじめに
- スタイルシートとルールから成る。
- スタイルシートはJSON形式で記述する。
- ルールはJavaScriptで記述する。
- スタイルシートとルールは --- (3つ以上)で区別する。  
上部がスタイルシート、下部がルール。
スタイルシートのみの場合も --- を記述する必要があるので注意。

# スタイルシート
スタイルシートはJSON形式で記述する。  
キーに オブジェクトの種類 又は 'world'(全体の設定) を指定し、値にパラメータを書く。  
記述例
```
{
  'world':{
    'gravity':1,
    ...
  },
  'rectangle':{
    'name':'box',
    'x':100,
    'y':100,
    ...
  },
  ...
}
```  

## 各オブジェクト 及び world設定 の記述方法
オブジェクトのパラメータは記述必須。  
'world'のパラメータとオプションの記述は任意で、記述がなければ初期値になる。
#### パラメータ
パラメータ名:型 (初期値) 説明 

### 'world'
全体の設定を記述する。  
各パラメータの記述は任意で、記述がなければ初期値になる。   
* gravity:Number (1.0) 重力
* background:rgba, カラーコード, 色名(String) ('rgba(0, 0, 0, 0)') 背景色
* wireframes:Boolean (false) 枠線のみの描画にするか
* mouse:Boolean (false) マウス操作を有効にするか
* (gyro:Boolean (false) 端末の向きに応じた重力を設定するか 動作未検証)

### 'circle'
円オブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* radius:int 半径

### 'rectangle'
四角オブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* width:Number x幅
* height:Number y幅

### 'polygon'
正多角形オブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* sides:Number 辺の数
* radius:Number 中心座標と辺の距離

### 'trapezoid'
台形オブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* width:Number x幅
* height:Number y幅
* slope:Number 1-(上辺/下辺)

### 'car'
車オブジェクト
* name:String 名前束縛
* x:Number 中心x座標
* y:Number 中心y座標
* width:Number x幅
* height:Number y幅
* wheelSize:Number タイヤの半径

### 'stack'
* name
* x
* y
* columns
* rows
* elementType

### 'pyramid'
* name
* x
* y
* columns
* rows
* elementType

### 'chain'
* name
* x
* y
* columns
* elementType

### 'slingshot'
* name
* x
* y

### 'text'
* name
* x
* y
* color
* value

### 'constraint'
* name
* x
* y
* targetObject

### オプション
* isStatic
* density
* friction
* frictionAir
* restitution
* angle
* image

### パラメータの継承