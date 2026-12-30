# StyleBlit  
以前にMatCapをやった[^1]けど、それのちょっとした別提案手法.  
StyleBlitはこちらの論文[^2]を参照したもの.  
日本語の解説としてはこちら[^3]が分かりやすい.  
ただしこの記事はMATLABによるCPUの近似処理的実装なので、そこは注意.  
論文ではGPUでの実装提案をしているが、自分もCPUでの実装を前提にやっていく予定.  

さて、MatCapでは法線のXYの値をみて強制的に円状にマップを行っていた.  
今回はこの円状マップを2段階に分け、最初に法線、次にマップといった風に段階分けをすることになる.  
言うならば次のような手順になるわけだ.  

![StyleBlit_01](Image/StyleBlit_01.webp)  

モデルが持つ法線からテクスチャで指定した法線の中で一番近い値を見つけ出す.  
そして、その値を通じて模様の位置を確定させる.  
やるのはこれだけだ.  

GPUでやる場合の障壁として、テクスチャ内のどこが最小値かを見つけるは非常に難しい.  
論文内ではLUTか木構造で高速判定すると書いてあったが、まあ面倒なのでCPU側で全ピクセルに対して判定を取る方式を取ることにした.  
この方式はSupplement Material[^4]の方でもやってる方式ではあるが、死ぬほど重い...  
死ぬほど重いが、理解としては一番単純である.  

さて、実装を見つつ理解していこう.  
今回はCPUということでSiv3Dを利用して実装を行った.  
まず必要な画像類の用意.  
```c++
	Image GT{ Scene::Size() }, GS{ U"example/normals.png" }, CS{ U"example/cs.png"};
```

このデータの内訳としては、  

* GT: モデルの法線描画用
* GS: 用意した法線のテクスチャ
* CS: 模様のテクスチャ

となる.  
GSとCSは単に画像を読みこめばいいが、GTは自分で描画が必要.  
今回は以下のような処理で、RTに焼き付けたモデルをImageに書き込んだ状態にしている.  
```c++
auto DrawModel = [&]()
    {
        // 描画
        {
            Graphics3D::SetCameraTransform(camera);

            const ScopedCustomShader3D shader{ psNormal };
            const ScopedRenderTarget3D target{ renderTexture.clear(backgroundColor) };

            bunny.draw();
        }

        // Imageに書き込み
        {
            Graphics3D::Flush();
            renderTexture.resolve();
            renderTexture.readAsImage(GT);
        }

        dynamicTexture = DynamicTexture{ GT };
    };
```

さて、そしたら実際の処理だ.  
resultという画像を用意して、そこに書き込んでいくことにする.  
```c++
auto DrawCT = [&]()
    {
        Image result{ Scene::Size(), Palette::Black };
```
まずResult内Pixel処理での除外条件.  
GTのアルファが0というのは、モデルが描画されていない部分.  
これはモデルが描画されてない位置なので除外.  

また、初期化時のresultは黒なので、グレースケール計算の値は0.  
もし何かしらの値が設定されてる場合はグレースケールが0ではなくなる.  
そのため、0でなければ既に対応済みということで除外する.   
```c++
        for (int ct_w = 0; ct_w < result.width(); ct_w++)
        {
            for (int ct_h = 0; ct_h < result.height(); ct_h++)
            {
                // 除外条件
                if (GT[ct_h][ct_w].a <= 0) { continue; }
                if (result[ct_h][ct_w].grayscale() > 0.0) { continue; }
```
次にGTをサンプルして現在のピクセルの法線の値を取得.  
取得した法線の値とGS,つまり法線テクスチャ内の値のうち、一番小さくなるものを選ぶ.  
非常に長いが、単純に差が最小値となる位置を見つけてるだけだ.  
これを`u`とする.  
```c++
                // GTをサンプル
                auto gt = Vec3{ GT[ct_h][ct_w].r,GT[ct_h][ct_w].g, GT[ct_h][ct_w].b } / 255.0;

                // 最小の位置を探索
                // GTと近いGSを見つける
                double uMin = 1e+10;
                Point u = Point::Zero();
                for (int gs_w = 0; gs_w < GS.width(); gs_w++)
                {
                    for (int gs_h = 0; gs_h < GS.width(); gs_h++)
                    {
                        auto gs = Vec3{ GS[gs_h][gs_w].r,GS[gs_h][gs_w].g, GS[gs_h][gs_w].b } / 255.0;
                        double l = (gs-gt).length();
                        if (l <= uMin) { uMin = l; u = { gs_w, gs_h }; }
                    }
                }
```
つまり、Resultのpixel位置を$`p`$とすると、$`p,u`$が近い点を選んでるともいえる.  

そしたら次に各模様空間のPixelについてを調べる.  
現在のResult側のpixelを$`p`$とし、模様側のpixelを$`q`$とする.  
この時、近傍点を$`s=p+(q-u)`$で表す.  
この後点$`q,s`$を比較するが、$`s`$は$`q,u`$が近いほど$`s \to p, q \to u`$に近づいていく.  
先程の計算で、$`u,p`$が近い点を選出したので、最小点を中心に周囲の値を探っている処理と言えそう.  
```c++
                Color color = RandomColorF();
                for (int cs_w = 0; cs_w < CS.width(); cs_w++)
                {
                    for (int cs_h = 0; cs_h < CS.height(); cs_h++)
                    {
                        Point p = { ct_w, ct_h }, q = { cs_w, cs_h };
                        Point s = p + (q - u);
                        s.x = Clamp(s.x, 0, GT.width()-1);
                        s.y = Clamp(s.y, 0, GT.height()-1);
```
勿論ここでも除外条件、resultが既に初期化されてるかGTが0なら次の処理に移ってしまってよい.  
```c++
                        if (result[s.y][s.x].grayscale() > 0.0) { continue; } // 既に探索済みなら何もしない
                        if (GT[s.y][s.x].a <= 0) { continue; }
```

そしたら$`s`$を使ってGTの法線を取得.  
そして、$`q`$を使ってテクスチャ側の法線も取得.  
```c++
                        // 値が近い場合は更新
                        auto gts = Vec3{ GT[s.y][s.x].r,GT[s.y][s.x].g, GT[s.y][s.x].b } / 255.0;
                        auto gsq = Vec3{ GS[q.y][q.x].r,GS[q.y][q.x].g, GS[q.y][q.x].b } / 255.0;
```
この2つの値を使って長さを取り、一定以下の閾値に収まっていれば色として塗る.  
要は各点毎に塗るのではなく、ある点$`p,q`$に対して、その周辺についても近い範囲で塗ってしまおうということである.  
点で塗るのではなく面のようにクラスターを取っていってると言ってもよいかもしれない.  
```c++
                        if ((gts - gsq).length() < t)
                        {
                            result[s.y][s.x] = isCluster ? color : CS[q.y][q.x];
                        }
                    }
                }
            }
        }

        dynamicTexture = DynamicTexture{ result };
    };
```

これで処理が出来たので結果を見てみよう.  
データに関してはGithub[^5]に落ちていたので、そこのdataフォルダに入っている`0.png`と`normals.png`を参照.  
`0.png`は`cs.png`にrenameしてます.  

![StyleBlit_02](Image/StyleBlit_02.webp)  

ちょっとおかしいところがあるけど、概ね良好.  
ちょっとグレー担ってるところがあるけど、そこは円状の範囲から外れた部分.  
正直この方式だと範囲外になることもあるので、う～んという部分ではある.  
個人的にはOctahedronMappingとかを考慮したデータならいい気はするんだけど、ストロークが途切れる気はする...  

この範囲から外れるというのもあるが、閾値的にある程度法線が一致しないといけないので、広い面とかの場合は不利かもしれない.  
まあそれも仕方ないかぁ...といったところで今回の実装はこれくらいでやめとく.  

[^1]: [MatCap](./MatCap.md)  
[^2]: [StyleBlit: Fast Example-Based Stylization with Local Guidance](https://dcgi.fel.cvut.cz/home/sykorad/styleblit.html)  
[^3]: [StyleBlit](https://hideki-todo.com/cgu/blog/article/styleblit/)  
[^4]: [StyleBlit: Fast Example-Based Stylization with Local Guidance(Supplement Material)](https://dcgi.fel.cvut.cz/home/sykorad/Sykora19-EG_supp.pdf)  
[^5]: [StyleBlit: Fast Example-Based Stylization with Local Guidance (SourceCode)](https://github.com/jamriska/styleblit/tree/master/data)  