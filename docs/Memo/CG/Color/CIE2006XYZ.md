# CIE2006 XYZについて  
ちょうど読んでた論文[^1]で出てきたので、ついでにメモ.  
これは公式の説明[^2]が分かりやすいかもしれない.  
データが少ないので、とりあえずこれを読んでみる.  

CIE1931には問題[^3]があって、  

* 短波長があまり考慮されてない
* 人間の生理学的な特徴を考慮してない

といった風な問題がある.  
なので、もう少しちゃんとしたものが欲しくなるのは分かるところ.  

そこで2000年のStockman/SharpeのLMSを元にしたのがCIE2006.  
目の生理学に基づいてLMSをちゃんとモデル化.  
そして短波長も考えるように補正もされている.  

面白いのは老化による水晶体の変化も考慮に入れてるところ.  
人間は年を取ると水晶体が青色を通しにくくなり、見え方も変わる.  
更にそれに加えて角度によっても変わる.  
これは今までもCIE1931とCIE1964でも見てきたところだ.  

ということで

* 年齢: 20\~80歳
* 角度: 1\~10°

をパラメータとしてCMFを計算可能にした.  
さて、ということで実際に描画をしてみよう.  

[^1]: [CIE1931を近似する論文を読んだ Part.2](./Jcgt2025.md)  
[^2]: [Fundamental chromaticity diagram with physiological axes - Part 1](https://cie.co.at/publications/fundamental-chromaticity-diagram-physiological-axes-part-1)  
[^3]: [等色関数の個人差による色の見え方の問題](https://annex.jsap.or.jp/photonics/kogaku/public/34-06-sougou1.pdf)  