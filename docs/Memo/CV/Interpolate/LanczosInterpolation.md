# Lanczos補間  
前回はバイキュービック補間[^1]をやった.  
今回はとりあえず最後にLanczos補間[^2]をやってリサイズ周りの実装を一区切りとしようと思う.  

今回のLanczos補間もSinc関数にまつわる補間方法.  
そこでSinc関数についてちょっと確認しておこう.  
まずフーリエ変換から考える、この記事[^3]は結構わかりやすかった.  

そもそものフーリエ変換は時間領域を周波数領域に、逆も然りでこの二つの領域を扱えるという点で非常に便利な理論.  
このフーリエ変換の処理において、重要なものとしてローパスフィルタというものがある.  
低い周波数では値を通過、高い周波数では値を減衰させるといったものだ.  
この時のローパスフィルタの理想は矩形で、これを周波数に適用させたイメージが次のような感じ.  

![Lanczos_04](Image/Lanczos_04.webp)  

赤色が元の波長域関数で、青がローパスフィルタ.  
この青色のローパスフィルタを適用すると、緑色のように特定の波長域に切り取りが可能.  
こうやって周波数領域で切り取りをできるわけだけど、画像のリサイズ時も高周波ではなく欲しいのは低周波.  
高周波は模様の細かい部分といったものに相当し、モアレやギザギザの要因となるため低周波だけ残したいというわけである.  
となると矩形のローパスフィルタを掛けるのが最適というのは分かると思う.  

この矩形には面白い性質がある.  
フーリエ変換を掛けて計算を行うと、何とSinc関数となる.  

```math
\int_{-\infty}^{\infty} rect(f)e^{-i2 \pi ft}df=sinc(t)
```

$`t`$は時間領域、画像で言えば空間領域である.  
そして$`f`$は周波数領域.  
つまり周波数領域での矩形のローパスフィルタは、画像空間ではsinc関数を適用するのと同じと言える！  

が、ここで大事なこととしてsinc関数は無限に広がっている.  
つまり画像で言えば、画像の空間領域全体が計算に必要...  
そのため、有限の値に近似する必要があり、有限区間に打ち切っての近似が必要.  
ここで登場するのが窓関数[^4].  
定義は以下の形.  

```math
w(x) = 
\begin{cases}
g(x) & a \le x \le b \\
0 & otherwise
\end{cases}
```

この有限の窓関数を用いれば、

```math
y(x) = w(x)f(x)
```

みたいな感じで近似した状態で計算が出来るようになる.  
では実際の$`w(x)`$は今回どのような形なのか？  
Lanczos窓の場合は以下の形となる.  

```math
\begin{split}
w(x)=
\begin{cases}
sinc(x)sinc(\frac{x}{a}) & -a < x < a \\
0 & otherwise
\end{cases}
\end{split}
```

この窓に関してもグラフを描画して確認してみよう.  
ゼロ除算が起きないように特異点に気をつけつつ、数式通りに計算すればよい.  
```c++
auto Calc = [](double v, double a = 1.0)
    {
        double av = Abs(v);
        double r = 0.0;

        if (av <= a)
        {
            double x = Math::Pi * v;
            double fx = x / a;
            double base = x == 0.0 ? 1.0 : Sin(x) / x;
            double f = fx == 0.0 ? 1.0 : Sin(fx) / fx;
            r = base * f;
        }
        else
        {
            r = 0.0;
        }

        return r;
    };
```

さて、これを描画していこう.  
試しにまずは$`a=1`$.  

![Lanczos_02](Image/Lanczos_02.webp)

次に$`a=3`$を描画.  

![Lanczos_01](Image/Lanczos_01.webp)  

赤色がLanczosの窓関数で緑がsinc関数である.  
うん、$`a`$が多くなるほどsinc関数に近づくっぽい.  
つまりフィルタサイズが大きくなるほど正確になっていくが、その分計算量も増えるってことなんだろうなぁ...  

さて、そしたらLanczos補間を実装していく.  
やることは何も難しくない.  
ピクセルを拾い上げて重みと合わせて計算するだけ.  
重みは積み重ねておいて、最後に割れば完成.  
これはフィルタ処理ではよくやることですね.  
```c++
Vec3 r = Vec3::Zero();
double totalWeight = 0.0;

for (int i = -a; i <= a; i++)
{
    for (int j = -a; j <= a; j++)
    {
        double weight = hx[ConvertIndex(i)] * hy[ConvertIndex(j)];
        if (weight == 0.0) { continue; } // 0なら意味ないのでスキップ

        // Look-up
        auto p = Point{ i, j } + minPos;
        p.x = Clamp(p.x, 0, image.size().x);
        p.y = Clamp(p.y, 0, image.size().y);
        ColorF v = image[p.y][p.x];

        r += v.rgb() * weight;
        totalWeight += weight;
    }
}

r = totalWeight == 0.0 ? r : r / totalWeight;

// 格納
result[h][w] = ColorF{ r, 1.0 };
```

さて、結果を見てみよう.  

![Lanczos_03](Image/Lanczos_03.webp)  

うん、いい感じ！  
他にも補間系は手法としてあるとは思うけど、一旦この辺で閉じておく.  
またやる気があればやるので、何かあればひっそりと教えてください.  

[^1]: [バイキュービック補間](./BiCubicInterpolation.md)  
[^2]: [Lanczos resampling](https://w.wiki/hqG5)  
[^3]: [【信号処理の基礎数学１】フーリエ変換でつながる「矩形関数」と「sinc関数」](https://chaosmemo.com/entry/2025/01/25/022644)  
[^4]: [窓関数](https://w.wiki/5SSZ)  