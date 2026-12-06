# CIE1931を近似する論文を読んだ
CIE1931は自分のサイトでも何回も取り扱った.  
実際に自分のサイトでプロットした[^1]際は、データをダウンロードしてそれを流用という形を取っている.  

しかし、LUT方式ではデータが必要なためメモリも食うし、GPU上だと中々にデータを乗せて計算するのは面倒.  
使いたいとなってもちょっとなぁ...という感じだが、このCIE1931を関数で近似させたという論文[^2]がある.  
JCGTで2013年に公表された論文で、シンプルな計算のみで再現ができる.  
Wikiにも近似する関数が載っている[^3]が、これはまさしくこの論文で述べてるものと同じである.  
今回はそんな訳でこの論文を軽く見ていこう.  

まず近似するにしても何かしら基準となるものが必要.  
この論文ではまず最初に1つのローブ、要はガウシアン分布1つで近似をしていったっぽい.  
ただし、ちょっと以下の図を見てほしい.  

![XYZColorSpace_01](Image/XYZColorSpace_01.webp)

青と緑は良いが、赤に関しては二つの山がある.  
これは流石にガウス分布1つだと分が悪い...  
ということで赤に関しては2つのガウス分布を用いて、その二つの和をフィッティングさせたっぽい.  
フィッティング手法はlevenberg-marquardt法を使用、久々に聞いたよこの方法.  
確かなんかしらのBRDF近似でも見た記憶があるんだけど、あまり覚えてない...  

さて、実際にフィッティングさせた結果、以下の式で近似が出来た.  

```math
\begin{split}
\tilde{x_{31}}(\lambda) &= 
1.065 \exp(-\frac{1}{2}(\frac{\lambda - 595.8}{33.33})^2)
+0.366 \exp(-\frac{1}{2}(\frac{\lambda - 446.8}{19.44})^2) \\
\tilde{y_{31}}(\lambda) &= 
1.014 \exp(-\frac{1}{2}(\frac{\ln(\lambda) - \ln(556.3)}{0.075})^2) \\
\tilde{z_{31}}(\lambda) &= 
1.839 \exp(-\frac{1}{2}(\frac{\ln(\lambda) - \ln(449.8)}{0.051})^2)
\end{split}
```

コードに落とし込むと以下のような感じ.  

```c++
auto CalcX = [](double wave)
    {
        double TermA = 1.065 * Exp(-0.5 * Pow((wave - 595.8) / 33.33, 2.0));
        double TermB = 0.366 * Exp(-0.5 * Pow((wave - 446.8) / 19.44, 2.0));
        return TermA + TermB;
    };

auto CalcY = [](double wave)
    {
        return 1.014 * Exp(-0.5 * Pow((Log(wave) - Log(556.3)) / 0.075, 2.0));
    };

auto CalcZ = [](double wave)
    {
        return 1.839 * Exp(-0.5 * Pow((Log(wave) - Log(449.8)) / 0.051, 2.0));
    };
```

これを実際のCIE1931と比較して描画してみよう.  

![JCGT2013CMF_01](Image/JCGT2013CMF_01.webp)  

それっぽい形にはなってるが、ちょっと誤差も多い感じがする...  
よく見ると青の分布なんかはズレが顕著なのが分かるかと思う.  
とはいえ、実用上はそこまで問題でもないので、正式なものでなくてもよいなら計算量が少ないこれでもいいっぽい.  

論文内ではSingleLobeでCIE1964の方も近似したっぽい.  
こちらの式は以下のような感じ.  

```math
\begin{split}
\tilde{x_{64}}(\lambda) &= 
0.398 \exp(-1250(\ln(\frac{\lambda + 570.1}{1014})^2))
+1.132 \exp(-234(\ln(\frac{1338 - \lambda}{743.5})^2)) \\
\tilde{y_{64}}(\lambda) &= 
1.011 \exp(-\frac{1}{2}(\frac{\lambda - 556.1}{46.14})^2) \\
\tilde{z_{64}}(\lambda) &= 
2.060 \exp(-32(\ln(\frac{(\lambda-265.8)}{180.4}))^2)
\end{split}
```

こちらも式に落とし込んだら大体同じ形.  

```c++
auto CalcX = [](double wave)
    {
        double LogA = Pow(Log((wave + 570.1) / 1014.0), 2.0);
        double LogB = Pow(Log((1338.0 - wave) / 743.5), 2.0);
        double TermA = 0.398 * Exp(-1250.0 * LogA);
        double TermB = 1.132 * Exp(-234.0 * LogB);
        return TermA + TermB;
    };

auto CalcY = [](double wave)
    {
        double Term = Pow(((wave - 556.1) / 46.14), 2.0);
        return 1.011 * Exp(-0.5 * Term);
    };

auto CalcZ = [](double wave)
    {
        double Term = Pow(Log((wave - 265.8) / 180.4), 2.0);
        return 2.060 * Exp(-32.0 * Term);
    };
```
実際にCIE1964のXYZと比較した際はこんな感じ.  

![JCGT2013_02](Image/JCGT2013CMF_02.webp)

こっちは結構いけてる感じ.  
精度としても問題なく、実際にSingle Lobeのこの近似を使用するので問題ないらしい.  

さて、CIE1931に戻ると、やっぱりローブ1つでは精度的に足りてないことが分かる.  
これを改善するためにはやはり複数の山を足したもので、つまり「Single-Lobe」のような単峰ではなく、「Multi-Lobe」のような複数の峰で近似をしよう！となるのは自然な流れだと思う.  
実際にこれを行い、simplex法で解いたらしい.線形計画法に落とし込んだのかな？  

この結果、以下のような式にまとめた.  

```math
\begin{split}
\tilde{x_{31}}(\lambda) &=  \sum_{i=0}^{2} \alpha_{xi}
\exp(-\frac{1}{2}((\lambda-\beta_{xi}) S(\lambda-\beta_{xi},\gamma_{xi},\delta_{xi}))^2) \\
\tilde{y_{31}}(\lambda) &=  \sum_{i=0}^{2} \alpha_{yi}
\exp(-\frac{1}{2}((\lambda-\beta_{yi}) S(\lambda-\beta_{yi},\gamma_{yi},\delta_{yi}))^2) \\
\tilde{z_{31}}(\lambda) &=  \sum_{i=0}^{2} \alpha_{zi}
\exp(-\frac{1}{2}((\lambda-\beta_{zi}) S(\lambda-\beta_{zi},\gamma_{zi},\delta_{zi}))^2)
\end{split}
```

これを計算してあげればよいというわけである.  
ここで現れる$`S`$は参考演算子のようなもので,

```math
S(x,y,z) = 
\begin{cases}
y & (x < 0) \\
z & (0 \leq x)
\end{cases}
```

ということだ.  
数学的に書くならヘヴィサイトの階段関数[^4]である$`H(x)`$を用いて、

```math
S(x,y,z) = y(1-H(x)) + zH(x)
```

としてもよいらしい.  

さて、後は係数が分かればよいが、これは以下の形となる.  

|  | $`\tilde{x_{0}}`$ | $`\tilde{x_{1}}`$ | $`\tilde{x_{2}}`$ | $`\tilde{y_{0}}`$ | $`\tilde{y_{1}}`$| $`\tilde{z_{0}}`$ | $`\tilde{z_{1}}`$|
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $`\alpha`$ | 0.362 | 1.056 | -0.065 | 0.821 | 0.286| 1.217 | 0.681 |
| $`\beta`$ | 442.0 | 599.8 | 501.1 | 568.8 | 530.9 | 437.0 | 459.0 |
| $`\gamma`$ | 0.0624 | 0.0264 | 0.0490 | 0.0213 | 0.0613 | 0.0845 | 0.0385 |
| $`\delta`$ | 0.0374 | 0.0323 | 0.0382 | 0.0247 | 0.0322 | 0.0278 | 0.0725 |

あとはこれを当てはめてコードに落とし込むと次のような形.  

```c++
auto CalcX = [](double wave)
    {
        double t1 = (wave - 442.0) * ((wave < 442.0) ? 0.0624 : 0.0374);
        double t2 = (wave - 599.8) * ((wave < 599.8) ? 0.0264 : 0.0323);
        double t3 = (wave - 501.1) * ((wave < 501.1) ? 0.0490 : 0.0382);
        double Term1 = 0.362 * Exp(-0.5 * t1 * t1);
        double Term2 = 1.056 * Exp(-0.5 * t2 * t2);
        double Term3 = 0.065 * Exp(-0.5 * t3 * t3);
        return Term1 + Term2 - Term3;
    };

auto CalcY = [](double wave)
    {
        double t1 = (wave - 568.8) * ((wave < 568.8) ? 0.0213 : 0.0247);
        double t2 = (wave - 530.9) * ((wave < 530.9) ? 0.0613 : 0.0322);
        double Term1 = 0.821 * Exp(-0.5 * t1 * t1);
        double Term2 = 0.286 * Exp(-0.5 * t2 * t2);
        return Term1 + Term2;
    };

auto CalcZ = [](double wave)
    {
        double t1 = (wave - 437.0) * ((wave < 437.0) ? 0.0845 : 0.0278);
        double t2 = (wave - 459.0) * ((wave < 459.0) ? 0.0385 : 0.0725);
        double Term1 = 1.217 * Exp(-0.5 * t1 * t1);
        double Term2 = 0.681 * Exp(-0.5 * t2 * t2);
        return Term1 + Term2;
    };
```

こう見ると$`x`$は3つの峰で近似してるのに対し、$`y,z`$は2つの峰のみで近似させてるんだね.  
やっぱり$`x`$は2峰あるので、2つだけじゃ厳しいんだろうな...確かに感覚的にもそんな気はする.  

さて、実際に元のCIE1931とSingle LobeとMulti Lobeで結果を比較してみよう.  

![JCGT2013CMF_03](Image/JCGT2013CMF_03.webp)  

赤の点がMulti Lobeで青の点がSingle Lobe.  
こう見ると一目瞭然だね、赤の方が圧倒的に近しい色になっている！！  
実際に正確に使用する必要がある場合はMulti Lobeを使うという選択肢でも問題なさそうなくらい近い.  
GPUでもこれくらいの計算であれば書くことはできると思うし、LUTをリソースとして渡す必要がない分こっちの方が楽だと思う.  

是非何かしらで使うことがあればMulti Lobeを使用していきたいなと思う.  
といったところで今回はここまで.  

[^1]: [XYZ表色系と色度図](./XYZColorSpace.md)  
[^2]: [Simple Analytic Approximations to the CIE XYZ Color Matching Functions](https://jcgt.org/published/0002/02/01/)  
[^3]: [CIE 1931 色空間](https://w.wiki/7DEQ)  
[^4]: [ヘヴィサイドの階段関数](https://w.wiki/54nH)  