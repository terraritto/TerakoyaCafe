# Fast Guided Filter  
さて、準備が整ったのでGuided Filter[^1]の最適化Ver.をやっていこう.  
これはArxivに載ってるこの論文[^2]が元っぽい.  
short paperかな？すらっと読めるので、内容も非常に明快で賢い.  

さて、やることは簡単.  
普通のGuided Filterでやりたいことと言えば$`q`$を計算することである.  
これは$`q_{i} = \bar{a_{i}} I + \bar{b_{i}}`$という式を解く必要がある.  

$`I`$は入力なので特に今回の場合もそのまま使えばよいだけだ.  
今回最適化を行うのは$`\bar{a_{i}},\bar{b_{i}}`$の方.  
こいつらは平均値なので要はボケたような結果になるわけだが、それならダウンサンプリングして画像を縮小してぼやけてても問題なくない？というわけだ.  
エッジ保存に関しては$`I`$側が担っているので、別段ぼけててもいいよね？となる.  

ということで、論文内では手順として  

1. 画像をNearest Neighbor[^3]かBilinear補間[^4]でダウンサンプリングを行う
2. ダウンサンプリングした画像から$`a_{k},b_{k}`$を計算  
3. アップサンプリングを行い$`a_{k},b_{k}`$を$`a_{k}^{up}, b_{k}^{up}`$として次元を元に戻す  
4. $`a_{k}^{up}, b_{k}^{up}`$から$`\bar{a_{i}},\bar{b_{i}}`$を計算

といった風にダウンサンプリングしたもので計算量小さめで計算を行い、最後の$`q`$計算手前で元の画像サイズにアップサンプリングして戻すわけだ.  
ここで画像の補間が必要なため、ちょっと別で寄り道をして記事を書いたということ.  
こういうことをしてるから先に進まないんだと言われたらおっしゃる通りで...となる.  

さて、そしたら実装.  
今回はダウンサンプリングとアップサンプリングは簡単にNearest Neighborの方を採用.  
```c++
auto MakeSubSampleImage = [](int s, const Image& src)
    {
        Vec2 size = src.size() / s;
        Image result = Image{ static_cast<size_t>(size.x), static_cast<size_t>(size.y) };

        for (int w = 0; w < result.width(); w++)
        {
            for (int h = 0; h < result.height(); h++)
            {
                Point pos = { w,h };
                pos.x = Floor((pos.x + 0.5) * s);
                pos.y = Floor((pos.y + 0.5) * s);
                pos.x = Clamp(pos.x, 0, src.size().x);
                pos.y = Clamp(pos.y, 0, src.size().y);
                result[h][w] = src[pos.y][pos.x];
            }
        }

        return result;
    };

auto MakeUpSampleData = [](int s, const Array<Array<double>>& src)
    {
        Vec2 size = Vec2{ src[0].size() * s, src.size() * s };
        Array<Array<double>> result(size.y, Array<double>(size.x, 0.0));

        for (int w = 0; w < size.x; w++)
        {
            for (int h = 0; h < size.y; h++)
            {
                Point pos = { w,h };
                pos.x = Floor((pos.x + 0.5) / s);
                pos.y = Floor((pos.y + 0.5) / s);
                pos.x = Clamp(pos.x, 0, static_cast<int>(src[0].size()));
                pos.y = Clamp(pos.y, 0, static_cast<int>(src.size()));
                result[h][w] = src[pos.y][pos.x];
            }
        }

        return result;
    };
```
関数が用意出来たら、一番最初にダウンサンプリングを行っておく.  
サイズに関してもダウンサンプリングした画像基準で行う.  

```c++
auto result = MakeSubSampleImage(scale, image);
int WIDTH = result.width(), HEIGHT = result.height();
```

計算過程は特に変化はないためスキップ.  
最後の$`q`$を計算する手前で以下のアップサンプリングの処理を追加してやる.  

```c++
result = image;
WIDTH = image.width(), HEIGHT = image.height();
a = MakeUpSampleData(scale, a);
b = MakeUpSampleData(scale, b);
```

resultは元々ダウンサンプリングしたものとして使ってたので、最後の計算のためにサイズを元しておく.  
$`a,b`$をアップサンプリングすれば、あとは前回と同じ通りに$`q`$の計算をすれば終了～.  

結果を見てみよう,$`\frac{1}{2}`$倍にダウンサンプリングした場合.  

![FastGuidedFilter_01](Image/FastGuidedFilter_01.webp)

画像を圧縮して鵜関係でつぶれてるが、灰色部分が広がってるのは確認済み.  
あまりにダウンサンプリングするとアーティファクトが見えちゃうけど、これくらいだと大丈夫.  
自分の場合はもっと小さい画像で$`\frac{1}{64}`$倍にしたら、ブロックが見えた.まあそれもそうか.  
この方法であれば、ちょっとフィルタサイズを上げても高速に処理が可能.  
今回は21x21という結構大き目な範囲を取ったが、別段問題ない速度で動作している.  
一応どれくらいの速度かは出力しているが、

```
等倍: 164756
1/2: 71764
1/8: 46649
```

といった感じ.  
結構速度は変わるもんだね.  
ただし、1/4以降は大体同じ感じに落ち着いたのでこの辺からはあまり速度的には変わらんかも？  
まあキャッシュ的に高速な読み込みとかを考慮したコードではないので、その辺頑張ればもっと早くなるかもしれない.  
といったところで今回はここまで.  

[^1]: [Guided Filter](./GuidedFilter.md)  
[^2]: [Fast Guided Filter](https://arxiv.org/abs/1505.00996)  
[^3]: [NearestNeighbor法](./../../CV/Interpolate/NearestNeighbor.md)  
[^4]: [バイリニア補間](./../../CV/Interpolate/BilinearInterpolation.md)  