# JavaScript を軽く確認する方法

mozilla の JavaScript リファレンスで`forEach`や`filter`等を検索すると実行環境があります。

https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach

---

# JavaScript で重要なこと 3 つ

最初に JavaScript において重要な３つのことを覚えましょう！

## 1.動かす環境やそのバージョンによって書き方が違う

Node.js やブラウザ（Chrome/Safari/Firefox）など、動作する環境によって記述方法が変わります。  
別に珍しいことではなく、どの言語でも、たとえば Java でもバージョンによって書き方が変わりますが、
JavaScript はその差が激しく、また更新も頻繁です。  
加えて、Java は JVM 上でしか動かないけれど、JavaScript は様々な環境で動作することもあり、問題はどんどん複雑化して行きます。  
一応解決する方法はいくつかあり、Babel(+Webpack)などが提供する、様々な環境で動作する JavaScript に変換、もしくは TypeScript で記載し JavaScript に変換などがこれに該当します。
これらの変換をトランスパイルと呼びます。（コンパイルのイメージに近い）

## 2.メソッドではなく関数

JavaScript ではサブルーチンのことを「メソッド」ではなく、「関数」と呼びます。  
似たようなもんだろ、と思うかもしれませんが、関数は変数に格納できるという違いがあります。  
それができると何が違うかは長くなるので割愛しますが、現実問題として関数のことをメソッドと言うと周りから「うわぁ...」と思われます。

## 3.配列をつくれ

Java の場合は「オブジェクト指向に則り、オブジェクトを作成せよ」ですが、JavaScript は「配列をつくり、加工して、また配列をつくる」です。（データ指向プログラミングや関数型プログラミングと呼ばれたりします）  
JavaScript でもオブジェクト指向プログラミングをすることも可能ですが、オブジェクト指向はもう時代じゃないんで、無理に覚えなくていいでしょう。

---

# パッケージ読込

`npm install xxx`でインストールしたパッケージを使用するには`require`でパッケージを指定します。

```javascript
const axios = require("axios");
```

よく見かける`import xxx from xxx`は Node だけでは*使えません*。

```javascript
import axios from "axios";
```

使っているサンプルをよく見かけますが、間違いなく、なんらかのトランスパイルをしています。

- webpack + Babel
- webpack + ts-loder
- webpack + tsc
- ts-loder
- tsc

---

# 変数

JavaScript は型を指定する必要がないので、覚えることは 2 つです。

変更不可

```javascript
const aaa = "abc";

// 書き換えできない
//　× aaa = "def";
```

変更可能

```javascript
let aaa = "abc";

// 書き換え可能
aaa = "def";
```

可能な限り書換不能の`const`を使うようにしましょう。  
「書き換えられた方が便利では？」と思うかも知れませんが、後から見たとき「書き変わる変数」というのは処理が追いにくく、また意図しない変更がバグの元になったりします。（あとはメモリ効率がちょっとよかったり）  
やっていくうちに「あー、書き変わらない方が安心できる」と思うようになってきます。

---

# 文字列結合

文字列結合はよく使います。
2 通り方法がありますが、` ` `（バッククオート）を使う方法が今風です。

` ` `（バッククオート）を使う方法

```javascript
const day = "7月1日";
const weather = "晴れ";

console.log(`${day}は${weather}です。`);
// 7月1日は晴れです。
```

`+`を使う方法

```javascript
const day = "7月1日";
const weather = "晴れ";

console.log(day + "は" + weather + "です。");
// 7月1日は晴れです。
```

---

# JSON

JSON はただの文字列ですが、決められたルールで記述することで多くのプログラミング言語で JSON を読み込む(パースする)したり生成したりすることができます。  
JavaScript の場合は JSON 文字列はオブジェクトとして扱われ、参照・追加・更新・削除が行えます。

詳しくはこちらを一読
[https://developer.mozilla.org/ja/docs/Learn/JavaScript/Objects/JSON](https://developer.mozilla.org/ja/docs/Learn/JavaScript/Objects/JSON)

ブラウザとサーバーでデータをやり取りする場合も JSON を使う場合が多いです。（AJax とか）

## 作成

```javascript
const jsonObject = {
  city: "東京",
  year: 2016,
  active: true,
  members: [
    {
      name: "山田",
      age: 29,
    },
    {
      name: "佐藤",
      age: 31,
    },
  ],
};
console.log(jsonObject);
// Object { city: "東京", year: 2016, active: true, members: Array [Object { name: "山田", age: 29 }, Object { name: "佐藤", age: 31 }] }
```

## 参照

```javascript
const city = jsonObject.city;
const active = jsonObject.active;
const members = jsonObject.members[0];
const membersName = jsonObject.members[0].name;

// このような書き方も出来る、key名が特殊文字なんかだと、こうしないとダメな場合もある
// const city = jsonObject["city"];
// const active = jsonObject["active"];
// const members = jsonObject["members"][0];
// const membersName = jsonObject["members"][0]["name"];

console.log(city);
// "東京"

console.log(active);
// true

console.log(members);
// Object { name: "山田", age: 29 }

console.log(membersName);
// "山田"
```

## 追加

```javascript
jsonObject.mail = "hoge@fuga.com";
// jsonObject["mail"] = "hoge@fuga.com";
console.log(jsonObject);

// Object { city: "東京", year: 2016, active: true, members: Array [Object { name: "山田", age: 29 }, Object { name: "佐藤", age: 31 }], mail: "hoge@fuga.com" }
```

## 更新

```javascript
jsonObject.city = "埼玉";
// jsonObject["city"] = "埼玉";
console.log(jsonObject);

// Object { city: "埼玉", year: 2016, active: true, members: Array [Object { name: "山田", age: 29 }, Object { name: "佐藤", age: 31 }] }
```

## 削除

削除は特殊

```javascript
delete jsonObject.city;
// delete jsonObject["city"];
console.log(jsonObject);

// Object { year: 2016, active: true, members: Array [Object { name: "山田", age: 29 }, Object { name: "佐藤", age: 31 }] }
```

## JSON オブジェクトから文字列に変換

画面に埋め込んだり、ログに出したり、ただの文字列に変換したい場合は結構あります。

```javascript
const jsonString = JSON.stringify(jsonObject);
console.log(jsonString);
// '{"city":"東京","formed":2016,"active":true,"members":[{"name":"山田","age":29},{"name":"佐藤","age":31}]}'

// 小技
const wazaJsonString = JSON.stringify(jsonObject, null, 2);
console.log(wazaJsonString);
// '{
//   "city": "東京",
//   "formed": 2016,
//   "active": true,
//   "members": [
//     {
//       "name": "山田",
//       "age": 29
//     },
//     {
//       "name": "佐藤",
//       "age": 31
//     }
//   ]
// }'
```

## 文字列から JSON オブジェクトに変換

その逆、こちらも結構ある。

```javascript
const json =
  '{"city":"東京","formed":2016,"active":true,"members":[{"name":"山田","age":29},{"name":"佐藤","age":31}]}';
const jsonObject = JSON.parse(json);

console.log(jsonObject);
// Object { city: "東京", formed: 2016, active: true, members: Array [Object { name: "山田", age: 29 }, Object { name: "佐藤", age: 31 }] }
```

---

# ループ

ループの仕方はいくつかありますが、4 つ覚えれば OK です。

---

## for 文

昔からある書き方、あまり書く機会は少ないが、「指定した回数だけループしたい」「配列の３番目以降を決め打ちで取りたい」など、

```javascript
for (let step = 0; step < 5; step++) {
  // 値が 0 から 4 まで計 5 回実行される
  console.log("一歩西に歩く");
}
```

---

## while 文

```javascript
let n = 0;
while (n < 5) {
  // 値が 0 から 4 まで計 5 回実行される
  console.log("一歩西に歩く");
  n++;
  // n = n + 1
  // n += 1
}
```

## for...of 文

```javascript
const strArray = ["a", "b", "c"];
for (let str of strArray) {
  console.log(str);
  // a, b, c が出力される
}
```

## forEach

今風、高速、慣れると見やすい。  
全部これでいいじゃん、と思うところだが、すごい制約がある。

- ループを途中で止められない
- 非同期処理がループないで行えない（async-await）

使いどころには注意する必要があるが、積極的に使っていきたい。  
逆説的に`forEach`が使われている場合は絶対全部ループするし、非同期処理もない、と言える。

```javascript
const strArray = ["a", "b", "c"];
strArray.forEach((str) => console.log(str));
// a, b, c が出力される

// ちなみに丁寧に書くとこうなる
// strArray.forEach(
//     function (str) {
//          console.log(str);
//     }
// );
```

---

# ループして配列をつくる

「配列を加工して、別の配列を作る」という状況に非常に多く遭遇します。  
その際に使用されるのが`filter`、`map`、`reduce`などで、これらはループと配列を作る作業を同時にすることができます。  
非常に強力で慣れてくると、これらばかり使いたくなりますが、使い方には癖があるので、とりあえず`map`だけ覚えておきましょう。

```javascript
// 配列の文字列に「new_」の接頭語を追加する
const strArray = ["a", "b", "c"];

// `new_${str}`の文字列が新しい配列に詰め込まれていく
const newStrArray = strArray.map((str) => `new_${str}`);

// 新しい配列 newStrArray の中身
console.log(newStrArray);
// Array ["new_a", "new_b", "new_c"]

// ちなみに strArray の中身は変わらず
console.log(strArray);
// Array ["a", "b", "c"]

// 丁寧版
// const newStrArray = strArray.map(
//     function (str) {
//         return `new_${str}`;
//     }
// );
```

---

# 配列に追加

# if 文

# async/await

# モジュールに分割
