### 20181002時点

```GeneticAlgorithm``` : 基本的に遺伝的アルゴリズムがもつメソッドを持つクラス。

GeneticAlgorithmクラスを継承する形より、SGAなどの遺伝的アルゴリズムの派生クラスがGeneticAlgorithmクラスのインスタンスを持つような実装が好ましい。

これは「継承より集約  = is-a-kind-of より has-a 」のデザインパターンから取り入れた。

以降追加されるであろう遺伝的アルゴリズムのクラスはGeneticAlgorithmクラスのメソッドを呼び出すことで、テストの際に引数のチェックや独自に持つメソッドのチェックだけで済むという恩恵がある。(依存関係があるともいえるが...。)

GeneticAlgorithmクラスが持つ遺伝的アルゴリズムの基本的なメソッド

| メソッド | 処理 | 戻り値 |
|:------------:|:---------------:|:------------------------:|
| init_population() | situationをもとにランダムに値を入れる。geno_typeの初期化。 |  |
| generation(step, geno_type, fitness_function, selected_ga) | 進化 | geno_type, fitness |
| selecte_elite(geno_type, fitness) | 優秀な個体を残す | elites |

```python
# GeneticAlgorithmクラス
from module.ga import ga

situation = [(1, 50), (1, 100), (1, 50)]
# 最適化するパラメータが3つ。それぞれの範囲は'1~50', '1~100', 1~50'ということ。

genetic_algorithm = ga.GeneticAlgorithm(mutation=2, cross=70, situation=situation, elite_num=1, population=100)
```

``` SimpleGeneticAlgorithm``` : SGAのクラス

遺伝的アルゴリズムの派生クラスをつくる時にこのクラスのような実装にするとよい。

遺伝子の初期化(init_populationメソッド), 世代交代(generationメソッド)はGeneticAlgorithmクラスに処理を任せる。

独自のメソッドは、determine_next_generation()。例えば、SGAの場合では一点交叉の処理を書く。

```python
from module.ga import sga
from module.ga import ga 

...

  def __init__(...):
    ...
    self.ga = ga.GeneticAlgorithm(...)  # インスタンスをつくる。(継承より集約 = is-a-kind-of より has-a)
    
  def init_population():
    self.geno_type = self.ga.init_population()  # 処理はGeneticAlgorithmクラスを利用
  
  def generation():
    self.geno_type, self.fitness = self.ga.generation(steps, self.geno_type, self.fitness_function, selected_ga=self) 
    # selected_gaには自らのインスタンスを渡す。この場合SGAを選択したことになる。
    # また、GAである必要条件は独自の交叉方法を持つこと。 =  determine_next_generationメソッドを持つこととなる。
    # これは依存関係を生んでしまうので良いのか悪いのか

```