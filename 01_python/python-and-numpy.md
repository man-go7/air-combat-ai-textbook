# PythonとNumPy：AI開発で使う最小限

**優先度：必須**

## 到達目標
- dict/listで表現された観測データから値を取り出せる。
- 関数に入力を渡し、戻り値を受け取れる。
- NumPy配列でベクトル演算ができる。
- 配列の形状・型を確認できる。

## 1. 観測データの例

~~~python
observation = {
    "own": {"position": [100.0, 200.0, 300.0], "speed": 250.0},
    "contacts": [
        {"position": [500.0, 600.0, 350.0]},
        {"position": [700.0, 100.0, 280.0]},
    ],
}
own_position = observation["own"]["position"]
first_contact_position = observation["contacts"][0]["position"]
~~~

キーや単位は説明用であり、特定の競技APIを表すものではない。

## 2. listとNumPy配列
Pythonのlistは汎用的な入れ物。NumPyのndarrayは数値配列を効率よくまとめ、要素単位・行列単位の演算を行う。

~~~python
import numpy as np

a = [1, 2, 3]
b = np.array([1.0, 2.0, 3.0])
print(b.shape)  # (3,)
print(b.dtype)  # float64 など
print(b * 2)    # [2. 4. 6.]
~~~

listに対する * 2 はリストの繰り返し、NumPy配列に対する * 2 は各要素の乗算である。

## 3. ベクトル演算

~~~python
import numpy as np

own = np.array([100.0, 200.0, 300.0])
target = np.array([500.0, 600.0, 350.0])
relative = target - own
distance = np.linalg.norm(relative)
print(relative)
print(distance)
~~~

target - own は自機位置から目標位置への変位ベクトル。normはその長さを求める。

## 4. 関数と入力検証

~~~python
import numpy as np

def parse_position(value):
    position = np.asarray(value, dtype=float)
    if position.shape != (3,):
        raise ValueError("position must contain exactly 3 values")
    if not np.all(np.isfinite(position)):
        raise ValueError("position must contain finite numbers")
    return position
~~~

外部入力にはキー欠落、None、配列長違い、非数値などがあり得る。公式仕様に従い、正常入力と異常入力を区別する。

## 理解度チェック
1. listとndarrayの * 2 の挙動はどう違うか。
2. shape == (3,) は何を表すか。
3. target - own の向きはどちらからどちらか。
4. 外部入力を数値計算に使う前に検証する理由は何か。

## 実機で試すこと
- 3次元位置を2組入力し、変位と距離を表示する。
- 要素数を2や4にして入力検証を試す。
- pytestで正常系・異常系をテストする。
