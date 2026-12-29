# CIE2015 XYZについて  
前にCIE2006[^1]についてやった.  
CIE2006ではある意味LMSを用意しただけで、XYZといった色空間への変換がまだ行われていない.  
なので、これを行ったのがCIE2015となる.  

情報はこのPart.2の内容[^2]だが、内容は購入しないと分からないので、説明のところだけからくみ取る.本当にメモ程度の内容.  
要はLMSだけだとXYZになってないので,LMSから線形変換をすることでXYZに変換するっぽい？  
よくある行列形式でXYZに変換するのかな？とは思いつつも、これ以上は調べても情報がなくわからず...  

が、そんなことが分からなくてもXYZのデータのみは手に入ります.  
今回はこれを描画だけしておこうかなと思う.  
データに関しては先ほどのところ[^2]にあり、2°と10°があるが、今回は2°の方を使用.  
実際に2°の比較が可能なCIE1931と並べて描画してみた結果がこちら.  

![CIE2015XYZ_01](Image/CIE2015XYZ_01.webp)  

うん、予想以上に違うもんだね.  
全ての色で低波長側のずれが大きく、赤や緑は長波長側も若干ずれてる感じかな？  
図が正しいかどうかを確かめられるものないかな～？と思って調べてたら、Wiki[^3]に同じような図があって比較できた.Wikiは優秀ね.  
ちゃんと形状的にも問題なさそう.これで安心.  

ということで正確な設定が必要な場合はCIE2015かな.  
とはいえ、まだまだ限定的な部分も多いので使うのはCIE1931の方かもなぁとは思った.  

[^1]: [CIE2006 LMSについて](./CIE2006LMS.md)  
[^2]: [Fundamental Chromaticity Diagram with Physiological Axes – Part 2: Spectral Luminous Efficiency Functions and Chromaticity Diagrams](https://cie.co.at/publications/fundamental-chromaticity-diagram-physiological-axes-part-2-spectral-luminous)  
[^3]: [CIE 1931 色空間](https://w.wiki/7DEQ)  