# ベクトルと座標

**優先度：必須**

## 到達目標
位置・速度・方向をベクトルで表し、距離・大きさ・方向の関係を計算できる。

## 1. ベクトル
ベクトルは大きさと向きを持つ量。3次元位置は次のように表せる。

$$
\\mathbf{p}=\\begin{bmatrix}x\\\\y\\\\z\\end{bmatrix}
$$

軸の向き・単位・原点はシミュレーターごとに定義されるため、仕様を確認する。

## 2. ベクトルの差と距離
位置Aから位置Bへの変位は

$$
\\mathbf{r}_{AB}=\\mathbf{p}_B-\\mathbf{p}_A
$$

距離はユークリッドノルム

$$
d=\\|\\mathbf{r}_{AB}\\|=\\sqrt{x^2+y^2+z^2}
$$

で求められる。

~~~python
import numpy as np

a = np.array([1.0, 2.0, 3.0])
b = np.array([4.0, 6.0, 3.0])
r = b - a
d = np.linalg.norm(r)
assert np.allclose(r, [3.0, 4.0, 0.0])
assert np.isclose(d, 5.0)
~~~

## 3. 内積と角度
$$
\\mathbf{a}\\cdot\\mathbf{b}
=\\|\\mathbf{a}\\|\\|\\mathbf{b}\\|\\cos\\theta
$$

両方がゼロベクトルでなければ、

$$
\\theta=\\cos^{-1}\\left(
\\frac{\\mathbf{a}\\cdot\\mathbf{b}}
{\\|\\mathbf{a}\\|\\|\\mathbf{b}\\|}
\\right)
$$

で求められる。浮動小数点誤差を考慮し、arccosの引数は-1から1にclipする。

~~~python
def angle_degrees(a, b):
    import numpy as np
    a = np.asarray(a, dtype=float)
    b = np.asarray(b, dtype=float)
    denom = np.linalg.norm(a) * np.linalg.norm(b)
    if denom == 0:
        raise ValueError("zero vector has no defined direction")
    cosine = np.clip(np.dot(a, b) / denom, -1.0, 1.0)
    return float(np.degrees(np.arccos(cosine)))
~~~

## 4. 座標系で確認すること
- 原点はどこか。
- 各軸はどの方向を正とするか。
- 単位は何か。
- 座標はワールド基準か、自機基準か。
- 高度・地面・地球曲率をどう扱うか。

## 理解度チェック
1. AからBへの変位を求める式を書け。
2. 距離と変位ベクトルの違いは何か。
3. 内積が0のとき、2つの非ゼロベクトルはどのような関係か。
4. ゼロベクトルから方向を求められないのはなぜか。
5. 座標系の軸定義を取り違えると何が起こるか。
