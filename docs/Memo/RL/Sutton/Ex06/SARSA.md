# SARSA法と風の吹くグリッドワールド
TD(0)法は状態$`S_{t}`$だけを見てたけど、実際場合によっては行動$`A_{t}`$と合わせてやりたいとなるのが次の段階.  
ここで出てくるのがSARSA法である.  

SARSA法は状態の組で、

```math
(S_{t}, A_{t}, R_{t+1}, S_{t+1}, A_{t+1})
```

の5つを取るのでSARSAだ.  
流れとしては

* 現在の状態$`S_{t}`$から行動$`A_{t}`$を行う.  
* その結果、報酬$`R_{t+1}`$を得て次の状態$`S_{t+1}`$となる.  
* そして、次の行動$`A_{t+1}`$を決める.  

という感じ.  
この上で価値が$`Q(S_{t},A_{t})`$といった風に状態と行動の上で決まるので、価値があるということはTD法と同じような形式で以下のように書ける.  

```math
Q(S_{t}, A_{t}) \gets Q(S_{t}, A_{t}) +
\alpha [R_{t+1} + \gamma Q(S_{t+1}, A_{t+1}) - Q(S_{t}, A_{t})]
```

どうだろう？かなりTD法に近くない？TD(0)法は

```math
V(S_{t}) \gets V(S_{t}) + \alpha [R_{t+1} + \gamma V(S_{t+1}) - V(S_{t})]
```

なので、こう並べるとActionを考慮したのがSARSA法というのがイメージできてくるんじゃないだろうか？  
さて、そしたら今回もコードで見ていこう.  

今回の例題は以前からお世話になってるグリッドワールド.  
ただし、今までとは違い風が吹いているグリッドワールドである.  
以下の図を見てほしい.  

![RL_06_05](Image/RL_06_05.webp)  

今回のグリッドワールドは10x7の世界で、赤がスタート地点で青が目指すゴール.  
この世界を上下左右に移動してゴールを目指していくことになる.  

これだけであれば今までと同じだけど、今回は一つ違うことがあって上に移動してしまうような風が吹いている.  
この風によって、単純に横に移動するだけではゴールすることになっている.  
風がどれだけ強いかは下のグリッド外の数字で表されている.  

分けてみてみると、

* 0の部分: 風の影響を受けないので横に+!移動するだけ
* 1の部分: 普通だと点線のように横の1マス動くところが斜め上のような動きになっている
* 2の部分: それよりも強い風が吹いていて、より+1上に動くようになる

また、グリッドワールドから外には風が吹いていても出ることはない.  
この時は横に1つずれるだけなので、0の部分と同じ動きになる.  

そしたら実際に解いてみよう.  
まずは必要な定義から.  
今までのグリッドワールドとほぼ同じだけども、違う点として風を定義しているところ.  
そして、$`\epsilon=0.1,\alpha=0.5,reward=-1`$として定義.  
基本的にはこれはSARSA用だけど、$`\epsilon`$は$`\epsilon`$-Greedy法のためのものだ.  
```c++
	constexpr int WORLD_HEIGHT = 7;
	constexpr int WORLD_WIDTH = 10;
	constexpr int ACTION_COUNT = 4;

	const Array<int> WIND{ 0,0,0,1,1,1,2,2,1,0 };

	enum class Action { UP, DOWN, LEFT, RIGHT };

	constexpr double EPSILON = 0.1;
	constexpr double ALPHA = 0.5;
	constexpr double REWARD = -1.0;

	constexpr Vector2D<int> START{ 0, 3 };
	constexpr Vector2D<int> GOAL{ 7, 3 };
	const Array<Action> ACTIONS{ Action::UP, Action::DOWN, Action::LEFT,Action::RIGHT };
```

行動に関しては非常に簡単.  
今までと同じように上下で移動するだけ、ただ$`x`$の値を参照して風をpickして減算している点に注意.  
上は$`y`$値が減少した際のものなので、単純に減算でよい.  
```c++
auto ActionStep = [&](const Vector2D<int> state, const Action action)
    {
        auto [x, y] = state;

        switch (action)
        {
        case Action::UP:
            return Vector2D{ x, Max(y - 1 - WIND[x], 0) };
        case Action::DOWN:
            return Vector2D{ x, Max(Min(y + 1 - WIND[x], WORLD_HEIGHT - 1), 0) };
        case Action::LEFT:
            return Vector2D{ Max(x - 1,0), Max(y - WIND[x], 0) };
        case Action::RIGHT:
            return Vector2D{ Min(x + 1,WORLD_WIDTH - 1), Max(y - WIND[x], 0) };
        }

        assert(false);
        return Vector2D{0,0};
    };
```
今回の選択は$`\epsilon=0.1`$に沿うような選択をすればよい.  
```c++
	// binormalによる選択
	std::random_device seed_gen;
	std::uint32_t seed = seed_gen();
	std::default_random_engine engine(seed);
	std::binomial_distribution<> behavior(1, EPSILON);
	auto Choice = [&]()
		{
			return behavior(engine) == 1;
		};
```
成功確率が0.1なので、基本的には失敗するね.  

そしたら、実際に次の行動.  
基本的にはGreedyに選択をするが、時々適当に行動を選ぶことになる.  

```c++
auto GetNextAction = [&](const Array<double>& q, const Vector2D<int>& state)
    {
        Action action;
        if (Choice())
        {
            // すべての中から選ぶ
            action = ACTIONS.choice();
        }
        else
        {
            // Greedyに選択
            Array<std::tuple<double, Action>> actionValues, results;
            for (int i = 0; i < ACTION_COUNT; i++)
            {
                actionValues.push_back({ q[(state.y * WORLD_WIDTH + state.x) + i * WORLD_WIDTH * WORLD_HEIGHT] ,static_cast<Action>(i) });
            }

            // 最大値を放り込んでおく
            const auto maxData = *std::max_element(actionValues.begin(), actionValues.end(), [](auto lhs, auto rhs) { return std::get<0>(lhs) < std::get<0>(rhs); });
            for (auto value : actionValues)
            {
                if (std::get<0>(maxData) == std::get<0>(value))
                {
                    results.push_back(value);
                }
            }
            action = std::get<1>(results.choice());
        }

        return action;
    };
```

そしたら実際に行動を行っていく.  
今回保存しているのは$`w \times h \times Action`$で、三次元配列を1次元に圧縮している.前もなんか同じことやったな.  
因みに$`w \times h \to State`$である,なので本質は$`State \times Action`$だ.  
そして、$`(S,A)`$が分かるということはもうお分かりですね、$`Q(S,A)`$を入れてるわけだ！これが$`q`$となる.  

まず初期状態で与えられてる$`S_{t}`$を`GetNextAction`に代入して$`A_{t}`$を求める.  
ここからがループ、$`S_{t},A_{t}`$を`ActionStep`に入れて$`S_{t+1}`$を求める.  
$`S_{t+1}`$から$`A_{t+1}`$を求めておく.  
そして、報酬は常に固定なので$`R_{t+1}=-1`$である.  
ここまで求めたらSARSA法による更新を行えばよい.  
これをゴールするまで行うだけ.  

```c++
auto Episode = [&](Array<double>& q)
    {
        int counter = 0;
        auto state = START;

        // 行動をGreedyに行うかをランダムに決定
        Action action = GetNextAction(q, state);

        while (state != GOAL)
        {
            auto nextState = ActionStep(state, action);

            // 次の行動を選択
            Action nextAction = GetNextAction(q, nextState);

            // SARSAによるアップデート
            double& currentActionValue =
                q[(state.y * WORLD_WIDTH + state.x) + static_cast<int>(action) * WORLD_WIDTH * WORLD_HEIGHT];
            double nextActionValue =
                q[(nextState.y * WORLD_WIDTH + nextState.x) + static_cast<int>(nextAction) * WORLD_WIDTH * WORLD_HEIGHT];
            currentActionValue += ALPHA * (REWARD + nextActionValue - currentActionValue);

            // 次の状態のための更新
            state = nextState;
            action = nextAction;
            counter++;
        }

        return counter;
    };
```

これでOK.`counter`を返してるので、何stepで終わったのかもわかる.  
そしたら実際にプロットをしてみよう.  
まずは横軸step数、縦軸エピソード数でプロットしてみる.  

![RL_06_06](Image/RL_06_06.webp)  

縦軸は最大500Episode,横軸は最大14966stepである.  
本の方では170Episodeで8000stepになってて、この段階で最適になってるらしい.  
となると、500エピソードで2倍にもなってないことを考えると最適にはなってるかなとは思う.  

そして最適行動も出力してみた.  

![RL_06_07](Image/RL_06_07.webp)  

本に載ってる最適方向を緑で示してみた.  
こう見てみると黒の矢印方向でも正しいものになってることが分かると思う.  
(ちなみにAはどの方向も同じ確率のもの)  

最後に言及しておくと、今回の問題ではモンテカルロ法では中々に解くのが難しい.  
まあこれは確かにという感じがする、都度ステップで評価をしないため最初のエピソードが最悪だった場合はそもそも次の処理では終わらない可能性も出てくるからだ.  
SARSA法なら都度評価を行うため、この問題に対してもうまく対応が可能.うまく考えられてるね.  
といったところで今回はここまで.  