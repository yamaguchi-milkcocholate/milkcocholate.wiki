### 20181002時点

適応度の計算処理をするクラス。計算にはテクニカル分析が必要であるので、そのクラスのインスタンスを持つ。(MacDクラスなど)

遺伝的アルゴリズムのクラス(SimpleGeneticAlgorithmクラスなど)にインスタンスを持たせて、GeneticAlgorithmクラス内でcalc_fitness()メソッドを呼ぶ。

```SimpleMacDParams``` : MacDの計算に使う「短期」、「長期」、「シグナル」のパラメータを最適化するときの適応度を計算するクラス。

fitnessfunction のクラスはSimpleMacDParamsクラスの実装の仕方を参考に作るとよい。

```python
# GeneticAlgorithmクラスの clac_fitness()メソッドにインスタンスを渡す。
from modules.fitnessfunction import simple_macd_params

candle_type = # '5min' or '15min' or '1hour'
fitness_function = simple_macd_params.SimpleMacDParams(candle_type)

...

def calc_fitness(geno_type, fitness_function):
    fitness = fitness_function.calc_fitness(geno_type)
    return fitness
```