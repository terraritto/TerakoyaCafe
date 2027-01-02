# TD学習とランダムウォークのバッチ更新
今までもそうだったが、無限にデータを収集できるとは限らないのが世の常.  
データがすぐに集められない場合なんかは、限られた量で精度良くする必要がある.  
そのため、計算量が増えてでも精度を良くしたいときに使うのがバッチ更新.  

バッチ更新では今までその場で計算していた結果を格納し、全部の結果が出揃った後にまとめて計算するだけである.  
そして、指定した値まで収束してるかどうかを確認するだけである.  
これはTD(0)法と$`\alpha`$-MC法のどちらででも対応が可能である.  
とはいえやっぱり文章だけではわかりにくいので、実際にランダムウォークを計算するコードで見てみよう.  

まずはTD(0)から.  
`trajectory`と`rewards`を用意して、そこに状態と報酬を記録する.  
これを格納して、返り値渡すだけだ.  
前回の場合はここで逐一更新をしていたが、今回はここで更新はせず後ほどに回す.  

```c++
auto TemporalDifference = [&](double alpha = 0.1)
    {
        int state = 3; // 中央から開始
        Array<int> trajectory;
        Array<double> rewards(1, 0.0); // 1つは投げ込んでおく

        while (true)
        {
            double reward = 0.0;

            // 1/2で左か右かを決める
            switch (Behavior())
            {
            case Action::LEFT: state--; break;
            case Action::RIGHT: state++; break;
            }

            trajectory.push_back(state); // 記録

            // 端に着いたら終了
            if (state == 6 || state == 0) { break; }

            rewards.push_back(reward); // 記録
        }

        return std::make_tuple(trajectory, rewards);
    };
```

こう見ると報酬は確定で0になる.  
前回と同じ通り、報酬が0でも初期状態側で$`v_{0}=0,v_{6}=1`$という設定をしているので問題ない.  

さて、次は$`\alpha`$-MC法の方を見ていく.  
こちらもほぼ同じ.  
違いとしてはこちらは報酬が0か1で全部埋まるように変わる.  
まあこれは前回の計算でも終端状態のrewardですべてを一括更新してたので、これで問題ないのである.  

```c++
// MCによるRandomWalkの試行
auto MonteCarlo = [&](double alpha = 0.1)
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

        Array<double> rewards(trajectory.size()-1, reward);

        return std::make_tuple(trajectory, rewards);
    };
```

さて、今回はErrorを描画するためのデータを用意していく.  
Batch更新ではまず最初に今まで通り1度だけ計算を行う.  

```c++
auto BatchUpdating = [&](bool isTD, double alpha = 0.001)
    {
        Array<Array<double>> result;

        Array<double> totalErrors(EPISODES, 0.0);
        for (int r = 0; r < RUNS; r++)
        {
            auto currentValues = values;
            for (int i = 1; i < 6; i++) { currentValues[i] = -1; }

            Array<double> errors;
            Array<Array<int>> trajectories;
            Array<Array<double>> rewards;
            for (int i = 0; i < EPISODES; i++)
            {
                // 試行
                auto [trajectory, reward] = isTD ? TemporalDifference() : MonteCarlo();
                trajectories.push_back(trajectory);
                rewards.push_back(reward);
```
計算した結果が`trajectories`と`rewards`に保存される.  
エピソードが進めばデータ量も増えるが、最初の方はデータ量がほぼない状態で学習をしていくことになる.  

更新に関しては基本的にまず$`\alpha`$以降の計算をまず行う.  
式でいうのであれば,

```math
\begin{split}
MC &\to G_{t} - V(S_{t}) \\
TD &\to R_{t+1} + \gamma V(S_{t+1}) - V(S_{t})
\end{split}
```

の部分の計算である.  
rewardがMCなら$`G_{t}`$であり、TDなら$`R_{t+1}`$なので計算式として同じである.  
TDのみ$`V(S_{t+1})`$が必要なので、ここは足してあげる.  
ただし、前回同様$`\gamma=1`$なので、ここは省略されている.  

```c++
                while (true)
                {
                    Array<double> updates(currentValues.size(), 0.0);
                    for (int j = 0; j < trajectories.size(); j++)
                    {
                        auto TrajectoryData = trajectories[j];
                        auto rewardData = rewards[j];

                        for (int k = 0; k < TrajectoryData.size() - 1; k++)
                        {
                            updates[TrajectoryData[k]] += rewardData[k] - currentValues[TrajectoryData[k]];
                            updates[TrajectoryData[k]] += isTD ? currentValues[TrajectoryData[k + 1]] : 0.0;
                        }
                    }
```

収束判定としては$`\alpha`$を掛けた状態で計算を行う.  
つまり

```math
\begin{split}
MC &\to \alpha(G_{t} - V(S_{t})) \\
TD &\to \alpha(R_{t+1} + \gamma V(S_{t+1}) - V(S_{t}))
\end{split}
```

を計算して、これを合計した結果が0に近ければ収束しているとする.  
大雑把に言えば、報酬部分に差がなければ収束していると言えるので打ち切りしてるわけだ.  

```c++
                    // 収束してれば終わり
                    double sum = 0.0;
                    std::for_each(updates.begin(), updates.end(), [alpha, &sum](double& v) { v *= alpha; sum += Abs(v); });
                    if (sum < 1e-3) { break; }
```

もしも収束していなければ、

```math
\begin{split}
MC &\to V(S_{t}) + \alpha(G_{t} - V(S_{t})) \\
TD &\to V(S_{t}) + \alpha(R_{t+1} + \gamma V(S_{t+1}) - V(S_{t}))
\end{split}
```

を計算するだけ.  
`currentValues[u]`自体が$`V(S_{t})`$なので、そこを考慮して足して更新している.  
後は誤差を蓄積して、また収束してるかの判定をするための計算に戻る.  

```C++
                    for (int u = 0; u < updates.size(); u++)
                    {
                        currentValues[u] += updates[u];
                    }
                }

                errors.push_back(f(currentValues));
            }
```

最後に`totalErrors`にデータを蓄積すれば終わり.  
これで誤差に関してみることができるようになる.  

```C++
            for (int u = 0; u < errors.size(); u++)
            {
                totalErrors[u] += errors[u];
            }
        }

        std::for_each(totalErrors.begin(), totalErrors.end(), [RUNS](double& v) { v /= RUNS; });
        return totalErrors;
    };
```

さて、そしたら結果を見てみよう.  

![RL_06_04](Image/RL_06_04.webp)  

青がTDでMCがオレンジ.  
小さいほど良いので、TDの方が性能がいいのが分かる.  

なんでMCよりTDの方がいいの？っていうのは

* TD(0): マルコフ過程の最尤推定値に収束
* $`\alpha`$-MC: MSEの最小値に収束

といった違いがある.  
逆にこれが今回の例でTDの方が良い精度が出たのが分かる.  
TD法はマルコフ過程的なので、繋がりを重視している.  
これって

```math
\gamma V(S_{t+1}) - V(S_{t})
```

の部分に表れていると自分は思っていて、バッチ更新時でも流れるように全体を更新ができる.  
それに比べてMC側は

```math
G_{t} - V(S_{t})
```

なんだよね、これは報酬に依存しているため、rewardが0の場合あまり遷移が起こりにくいのが難点.  
特にEPISODE数が少ないとこれは顕著になるんではないかなと思う.  

まあ自分の感覚的な予測ではあるけどもね.  
といったところで今回はここまで.  