# 開発環境

## 方針
既存のWSL Ubuntu + VS Codeを利用し、最初から複雑な環境を増やさない。公式シミュレーターが特定の実行環境を要求する場合は、その指定を優先する。

| 用途 | 選択 |
|---|---|
| OS | WSL Ubuntu |
| エディタ | VS Code |
| 言語 | Python 3（公式指定に合わせる） |
| 仮想環境 | venv |
| 数値計算 | NumPy |
| データ分析 | Pandas（必要時） |
| 可視化 | Matplotlib（必要時） |
| 機械学習 | scikit-learn |
| 深層学習 | PyTorch（必要時） |
| テスト | pytest |
| バージョン管理 | Git |

## 仮想環境

~~~bash
mkdir -p ~/lab/air-combat-ai
cd ~/lab/air-combat-ai
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install numpy pytest
~~~

## 動作確認

~~~python
import sys
import numpy as np

print(sys.version)
print(np.array([1, 2, 3]).sum())
~~~

## 注意
- 公式のPython・依存パッケージ指定があれば合わせる。
- 公式配布物は不用意に改変せず、変更箇所を分離する。
- 実験条件、乱数シード、依存パッケージのバージョンを記録する。
- 認証情報をリポジトリにコミットしない。
- 提出物に不要なライブラリを追加しない。
