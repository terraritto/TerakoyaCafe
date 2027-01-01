# TD学習とランダムウォーク
久々に強化学習.もうほぼ忘れてたけど、前回まではモンテカルロ法をというものをやっていたらしい.  

モンテカルロ法は簡単だ.  
時刻$`t`$の状態を$`S(t)`$とし、その時の収益の推定値を$`V(S_{t})`$とする.  
そして、その時に得られた収益を$`G_{t}`$とすると、  

```math
V(S_{t}) \gets V(S_{t}) + \alpha [G_{t} - V(S_{t})] 
```

のように更新することで予測問題を解くのである.  
これを「定数 $`\alpha`$-MC法」と呼ぶことにしておく.  

これの欠点は特に$`G_{t}`$である.  
収益が確定するまで回さないと結果が分からないのである.  
そのため、エピソードの終了まで結果が分からないのである.  

ではこれをどうにかしようということで出てくるのが「TD(Temporal Difference)法」である.  
モンテカルロ法とDPを組み合わせた方法で、エピソード終了まで待つのではなく、各ステップで更新を行う.  

$`t`$が$`t+1`$になるとき、報酬$`R_{t+1}`$と収益の推定値$`V(S_{t+1})`$が手に入るため、これを使って前回の収益の推定と比較して更新を行う.  

```math
V(S_{t}) \gets V(S_{t}) + \alpha [R_{t+1} + \gamma V(S_{t+1}) - V(S_{t})] 
```

これはTD法の中でもかなり特別なパターンなので、「TD(0)法」と呼んだりもする.  

誤解を恐れずに簡単に言えば

* モンテカルロ法: エピソード終了時にまとめて評価
* TD法: エピソード内で都度評価

といった感じ.  
まあこういうのはコードを見た方がいいので、今回もコードを見つつ確認してみる.  

今回解くのはランダムウォークという問題である.  
次のようなケースを考える.  

![RL_06_01](Image/RL_06_01.webp)  

スタート位置は3で左右のどっちに行くかを$`\frac{1}{2}`$の確率で決める.  
基本的には$`reward=0`$であるが、6に移動するときのみ$`reward=1`$となる.  
今回は$`v_{i},i \in [1,5]`$の値が正しい値になるかを観察する.  

因みに正しい値、つまり真値は$`v_{i}=\frac{i}{6},i \in [1,5]`$となる.  
これに近づくように学習できていればよい.  

さて、まず最初の初期状態は$`v_{i}=\frac{1}{2} i \in [1,5]`$とし、$`v_{0}=0,v_{6}=1`$とする.  
真値もついでに設定しよう.  

```c++
// [0]: 0, [1]~[5]: 0.5 [6]: 1となるデータを作成
Array<double> values(7, 0.0);
for (int i = 1; i <= 5; i++) { values[i] = 0.5; }
values[6] = 1.0;

// 真値
// [0]: 0, [1]~[6]: i/6となるデータを作成
Array<double> trueValues(7, 0.0);
for (int i = 1; i <= 6; i++) { trueValues[i] = i / 6.0; }
```

行動に関してはLEFTとRIGHTを用意.  
そして、いつも通りに$`\frac{1}{2}`$で動くようの確率分布を用意しておく.  

```c++
// 行動
enum class Action { LEFT, RIGHT };

// binormalによる選択
std::random_device seed_gen;
std::uint32_t seed = seed_gen();
std::default_random_engine engine(seed);
std::binomial_distribution<> dist(1, 0.5);
auto Behavior = [&]()
    {
        return static_cast<Action>(dist(engine) == 1);
    };
```

そしたら$`\alpha`$-MC側のランダムウォーク.  
こちらはエピソード内の行動をすべて`trajectory`に記録をし、最後に値の更新を行うだけ.  
更新の計算は最初の式に示したものを行ってるだけである.  

```c++
// MCによるRandomWalkの試行
auto MonteCarlo = [&](Array<double>& v, double alpha = 0.1)
    {
        Array<int> trajectory;
        int state = 3; // 中央から開始

        double reward = 0.0;
        while (true)
        {
            // 1/2で左か右かを決める
            switch (Behavior())
            {
            case Action::LEFT: state--; break;
            case Action::RIGHT: state++; break;
            }

            // 行動を記録
            trajectory.push_back(state);

            // 左端は0,右端は1の報酬で終わり
            if (state == 6) { reward = 1.0; break; }
            if (state == 0) { break; }
        }

        // 行動に応じて値を更新しておく
        for (const auto& s : trajectory)
        {
            v[s] += alpha * (reward - v[s]);
        }
    };
```

次にTD(0)法の実装.  
こちらは毎回の試行で更新を行う.  
今回はRewardに関しては特に何もしなくてよい.  
理由は単純で$`v_{0}=0,v_{6}=1`$と設定しているため、ここで値が取れるから.  
あくまで毎回の更新は`oldState`なため、`0,6`の位置は更新されることがない.  
そして、更新の式は式通り.単純に$`\gamma = 1`$としているので、$`\gamma`$は省略されている.  

```c++
// RandomWalkの試行
auto TemporalDifference = [&](Array<double>& v, double alpha = 0.1)
    {
        int state = 3; // 中央から開始

        while (true)
        {
            int oldState = state;
            double reward = 0.0;
            
            // 1/2で左か右かを決める
            switch (Behavior())
            {
            case Action::LEFT: state--; break;
            case Action::RIGHT: state++; break;
            }

            // 値を更新
            v[oldState] += alpha * (reward + v[state] - v[oldState]);

            // 端に着いたら終了
            if (state == 6 || state == 0) { break; }
        }
    };
```

さて、これで各Episodeでの処理が構築完了！  
次は実際に描画して結果を確かめていく.  

まず最初はTD(0)法について確認していこう.  
まず$`episode=100`$で回して、$`episode \in [0,1,10,100]`$の際に正しい値に向かって言っているかを確認していこう.  
今回は以下のようなコードで`TemporalDifference`を回して結果を見ていく.  

```C++
// Stateの計算
auto ComputeStateValue = [&]()
    {
        Array<Array<double>> result;
        auto currentValue = values;

        Array<int> episodes{ 0,1,10,100 };

        for (int i = 0; i <= episodes.back(); i++)
        {
            // 特定Episodeで保存しておく
            if (episodes.contains(i)) { result.push_back(currentValue); }
            TemporalDifference(currentValue); // 試行
        }

        // 真値も入れとく
        result.push_back(trueValues);

        return result;
    };
```

さて、この結果が以下のようになる.  

![RL_06_02](Image/RL_06_02.webp)  

青、黄、緑、赤の順でEpisode数が大きくなっている.  
そして、真値はピンクだ.  
こう見ると回数が増えるごとにちゃんと正しい値に近づいてるのが分かる！  

さて次に$`\alpha`$の値を変えて計算をして、RMSを求めて性能を比較してみよう.  

まずはRMSEを求める式、こちらを見てみよう.  
これは次のような式.  

```math
RMSE = \sqrt{\frac{1}{n} \sum_{i=0}^{n-1}(x_i - \bar{x_i})^2}
```

真値との差を二乗して、それを平均した値に平方根を取るだけ.  
これを式にしたのが以下.  

```c++
// RMSEの計算
auto f = [&](const Array<double>& v)
    {
        double sum = 0.0;
        for (int i = 0; i < v.size(); i++)
        {
            sum += Pow(trueValues[i] - v[i], 2);
        }

        return Sqrt(sum / 5.0);
    };
```

ここまで来たら各Episodeに対してRMSEを計算するだけ.  
まずはTD(0)法、$`\alpha \in [0.15,0.1,0.05]`$で計算.  

```c++
// TD
{
    Array<double> alphaList{ 0.15,0.1,0.05 };

    for (const auto& alpha : alphaList)
    {
        Array<double> totalErrors(EPISODES + 1);

        for (int r = 0; r < RUNS; r++)
        {
            auto currentValues = values;

            // 計算
            for (int i = 0; i <= EPISODES; i++)
            {
                totalErrors[i] += f(currentValues);
                TemporalDifference(currentValues, alpha);
            }
        }

        // 割っておく
        std::for_each(totalErrors.begin(), totalErrors.end(),
            [&RUNS](double& error) {error /= RUNS; });

        resultTD.push_back(totalErrors);
    }
}
```

次に$`\alpha`$-MC法、こちらは$`\alpha \in [0.01,0.02,0.03,0.04]`$で計算.  

```c++
// MC
{
    Array<double> alphaList{ 0.01,0.02,0.03,0.04 };

    for (const auto& alpha : alphaList)
    {
        Array<double> totalErrors(EPISODES + 1);

        for (int r = 0; r < RUNS; r++)
        {
            auto currentValues = values;

            // 計算
            for (int i = 0; i <= EPISODES; i++)
            {
                totalErrors[i] += f(currentValues);
                MonteCarlo(currentValues, alpha);
            }
        }

        // 割っておく
        std::for_each(totalErrors.begin(), totalErrors.end(),
            [&RUNS](double& error) { error /= RUNS; });

        resultMC.push_back(totalErrors);
    }
}
```

さて、結果のグラフを見てみよう.  

![RL_06_03](Image/RL_06_03.webp)  

通常の線側がTD(0)法、破線側が$`\alpha`$-MC法となる.  
こう見るとTDの方が精度が良いことが分かる.  
数学的にはどっちが優位とかはわかってないが、経験的にはTD法の方が確率的なタスクにおいては早めに収束するらしい.  
これは大事な視点だね、といったところで今回はここまで.  