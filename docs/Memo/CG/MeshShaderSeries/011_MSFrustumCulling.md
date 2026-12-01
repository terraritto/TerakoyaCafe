# Mesh Shaderによるカリング ～ ポリゴン編2 フラスタムカリング ～  
引き続きポリゴンに対するカリング、MSの最初でもフラスタムカリングはやった[^1].  
あれはMeshletに対して視錐台に収まっているかどうかを見たが、ポリゴン単位でも含まれているかどうかを見てみようというやつだ.  
あくまでMeshletはポリゴンの集まりなので、こいつでOKでもポリゴン単位で見ると更に省けるものもあるはずである.  

今回のフラスタムカリングは前回みたいに6面を比較するのではなく、もう少し簡単な方法で判定をしていく.  
頂点は座標変換をしていく過程で、以前の座標変換の記事[^2]で書いたところのディスプレイ座標系に近いところまで持って行くことができる.  
これは$`x,y \in [-1,1]`$の空間(NDC空間)であり、これにスクリーン行列を掛けるとスクリーンの大きさに対応することになる.    
この空間に対して$`0.5`$を掛けて,0.5を足すと、  

```math
x,y \in [-1,1] * 0.5 + 0.5 = [0,1]
```

つまり、$`[0,1]`$となる!!  
要は頂点をNDC空間に持って行ったあと、$`[0,1]`$にしたのと同じ演算を掛けたのと同じ手順を行い,その頂点が範囲内かを見ればカリングが可能になる.  
これは図にすれば次のような感じ.  

![meshlet_011_01](Image/meshlet_011_01.webp)  

全ての点に対して外側になる場合はこんな感じで、x,yが0より全部小さいor1より全部大きいというのが分かればよい.  
感覚としてはCohen-Sutherlandのアルゴリズム[^3]がやってることがかなり近いかなと思う.  
あれは線分だったけど、これをポリゴンに拡張して完全に出ているかを判定しているようなもん.  

さて、とはいえこれをちゃんとやるとかなり面倒...  
が、AABBを考えると、AABBは最小値の点と最大値の点で構成される.  
要は最小値と最大値を三点に対してかき集める.  
この時例えばxについて調べてるとき、最大値が0よりも小さい場合,画像の`all x<0`と全く同じ状態といえる！  
最小値が1よりも大きい場合、画像の`all 1<x`と同じ.  
こんな感じで三角形を覆うようなAABBを構築して比較するだけで、今回の判定は可能なのである.  

さて、そしたらshaderのコードを見ていこう.  

まずはIndexをuint3に持つようにする.  
そしてカリング用に`posSS`を用意.  
```c++
uint3 Index = uint3(vIndex0, vIndex1, vIndex2);
triangles[groupThreadIndex] = Index;

// for Culling
float2 posSS[3];
```
そして、各頂点にアクセスして頂点座標変換を行う．  
前回までよりもここは3頂点を処理するので、3倍の負荷になってます.  
```c++
// vertex transform
for (uint j = 0; j < 3; j++)
{
    uint idx = Index[j];
    
    // Check Array Region.
    if (idx >= meshlet.VertexCount) { continue; }

    // Vertex
    uint vertexIndex = meshlet.VertexOffset + idx;
    vertexIndex = VertexIndices[vertexIndex];

    float4 localPosition = float4(Vertices[vertexIndex].Position, 1.0f);
    float4 worldPosition = mul(Instances[instanceIndex].Mat, localPosition);
    float4 projectionPosition = mul(Scene.Proj, mul(Scene.View, worldPosition));

    VertexOutput vout;
    vout.Position   = projectionPosition;
    vertices[idx] = vout;
```
そして、3頂点をここまでの計算でプロジェクション空間まで持ってきているので、Wで割ってNDC空間にする.  
そして、NDC空間は$`[-1,1]`$なので,$`[0,1]`$になるようにしておく.  
```c++
    // set culling parameter
    if (Scene.DebugFrustum == 0.0f)
    {
        posSS[j] = (projectionPosition.xy / projectionPosition.w) * 0.5f + 0.5f;
    }
    else
    {
        float4 debugVp = mul(Scene.DebugMVP, worldPosition);
        posSS[j] = (debugVp.xy / debugVp.w) * 0.5f + 0.5f;
    }
}
```

そして、カリング判定はこの`posSS`を渡せばOK.  

```c++
// culling calculation
bool culled = false;
culled |= PrimitiveCulling(posSS);
```

今回のカリングは次のような感じ.  
minとmaxを取って、AABBとなるような最小値と最大値を取る.  
最後にany関数を使って、最小値が1を超えてるか？最大値が0より小さいか？の2つを判定すればOK.  
any関数を使ってるので、これだけで$`x,y`$の両方が判定されます.  
```c++
bool PrimitiveCulling(float2 posSS[3])
{
   bool culled = false;

   float2 minValue = 1.0f.xx;
   float2 maxValue = 0.0f.xx;

   // frustum culling
   for (uint i = 0; i <3; ++i)
   {
        minValue = min(minValue, posSS[i]);
        maxValue = max(maxValue, posSS[i]);
   }
   culled |= (any(minValue >= 1.0f) || any(maxValue <= 0.0f));

   return culled;
}
```

ここまでできれば完成、結果を見てみよう.  

![meshlet_011_02](Image/Meshlet_011_02.webp)  

うん、いい感じ!!  
緑色が今回のカリング位置だけど、確かにちゃんとカリングされていそう.  

といったところで今回はここまで.  
次回でMSのカリングも終了！もうちっとだけ頑張ろう.  

[^1]: [Mesh Shaderによるカリング ～ Meshlet編1 FrustumCulling ～](./007_MeshletCulling.md)  
[^2]: [3D座標変換](./../Basics/Trans.md)  
[^3]: [Cohen-Sutherlandのアルゴリズム](./../Basics/CohenSutherland.md)