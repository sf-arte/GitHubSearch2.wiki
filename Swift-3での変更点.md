### Swift 3での変更点

##### インクリメントの削除
```Swift
// before
self.page ++
// after
self.page += 1
```

##### 名称，文法の変更
Xcodeがほぼ自動で修正してくれる．<br>
例:

| Before | After |
|:-------|:------|
| ErrorType | ErrorProtocol |
| NSxxx | xxx |
| NSUTF8StringEncoding | String.Encoding.utf8 |
| prepareForSegue(segue: | prepare(for segue: |

##### 第1引数名の明示
```Swift
// before
getValue(JSON, key: "score")
// after
getValue(JSON: JSON, key: "score")
```
あるいは，関数の定義でアンダーバーをつけることで引数名を省略可とする．
```Swift
// before
getValue<T>(JSON: JSONObject, key: String) throws -> T {
// after
getValue<T>(_ JSON: JSONObject, key: String) throws -> T {
```

##### 引数のvarの削除
```Swift
//　内部で変更しても元の変数には影響がない（廃止）
let failure = { (task: URLSessionDataTask!, var error: NSError!) -> Void in ...
```
