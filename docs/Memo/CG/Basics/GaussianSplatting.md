# CPUでガウシアンスプラッティングを描画してみる  
2025のSiv3Dアドベントカレンダー[^1]の7日目で動画を作った内容だけど、ここにもまとめておこうと思う.  
ガウシアンスプラッティングを学習して～、みたいな内容ではなく、学習したものをどうやって描画するかの内容.  

そもそもガウシアンスプラッティングとはどういう描画なのか？  
イメージとしては次のような感じ.  

![GS_01](Image/GS_01.webp)  

上が通常の場合、普通のラスタライザはあくまでポリゴンをスクリーンに描画する.  
これに対してガウシアンスプラッティングでは空間内の点のような広がりを持つボリュームを描画する.  
ボリュームなので、感覚としては透過ポリゴンを大量に重ねている感じがイメージとしては合ってるかもしれない.  
透過ポリゴンではなく、空間上の楕円状のボリュームを使って透過のような足し算で表現しちゃおうというわけだ.  

さて、このボリュームはどんな感じかというと、PLYで出力されたもので、以下のような形となっている.  

![GS_02](Image/GS_02.png)  

一つずつ見ていこう.  

* x,y,z: ガウシアンの位置
* f_dc_0\~f_dc_2: SHの色(l=0)
* f_rest_0\~f_rest_44: SHの色(l=1,2,3)
* opacity: 透明度
* scale_0\~scale_2: ガウシアンのスケール
* rot_0\~rot_3: ガウシアンの回転(クォータニオン)

こんな感じ.  
位置、スケール、回転は分かりやすいね.  
単純にTransformを表してるだけだ.  
f_dc,f_restが色,RGBみたいなもん.  
そして、opacityがA.  

つまりまとめると、TransformとRGBAが含まれているに過ぎないわけだ！  
因みにSHは球面調和関数というやつ.  
これで空間上の色を上手く畳み込んでるわけだけど、正直$`l=0`$のみでもそれっぽい色になる.  
軽量な計算だけでいい場合は、これだけでも良い.  
(というか、自分の実装だとそもそも$`l=1`$以降は上手くいかなかった記憶...)  

さて、まずはこいつを読み込むところから始めよう.  
Siv3DにはBinaryReaderがあるため、これを積極的に使って読み込んでいく.  
ガウシアン毎に読み込んでいくが、読み込む途中に特殊な操作が必要な場面があるので、そこを見ておこう.  

まず位置とSH,これは純粋に読み込むだけ.  
```c++
float x, y, z, w;
m_gsData.m_shCoefficients.resize(15);
for (int k = 0; k < v; k++)
{
    // position
    binaryReader.read(&x, 4);
    binaryReader.read(&y, 4);
    binaryReader.read(&z, 4);
    m_gsData.m_positions.push_back(Vec4{ x,y,z,1 });

    // dc
    binaryReader.read(&x, 4);
    binaryReader.read(&y, 4);
    binaryReader.read(&z, 4);
    m_gsData.m_dcs.push_back(Vec4{ x,y,z,1 });

    // rest
    for (int i = 0; i < 15; i++)
    {
        binaryReader.read(&x, 4);
        binaryReader.read(&y, 4);
        binaryReader.read(&z, 4);
        m_gsData.m_shCoefficients[i].push_back(Vec4{ x,y,z,1 });
    }
```
Opacityはちょっと特殊.  
実はこの係数はシグモイド関数を掛ける前のデータになっている!!  
そのため、入ってる値を$`\alpha`$とすると、

```math
opacity = \frac{1}{1+\exp{-\alpha}}
```
という計算が必要なわけだ.  
これを考慮しつつ取り出せばよい.  

```c++
    // opacity
    binaryReader.read(&x, 4);
    m_gsData.m_opacities.push_back(1.0 / (1.0 + Exp(-x)));
```

次にスケール.  
スケールもちょっと特殊で、$`\exp`$を入れる前のデータとなってる点に注意.  
そのためExp演算をしてあげる.  
```c++
    // scale
    binaryReader.read(&x, 4);
    binaryReader.read(&y, 4);
    binaryReader.read(&z, 4);
    m_gsData.m_scales.push_back(Mat4x4::Scale(Vec3{ Exp(x),Exp(y),Exp(z) }));
```

最後にクォータニオン.  
読みだす際、w,x,y,zの順なのには注意.  
x,y,z,wと思って読みだすと痛い目に合う.  

```c++
    //rot
    binaryReader.read(&w, 4);
    binaryReader.read(&x, 4);
    binaryReader.read(&y, 4);
    binaryReader.read(&z, 4);
    Quaternion q;
    q.set(x, y, z, w);
    // 回転行列に変換,ただし転置されてるので、転置を入れて正しくしておく
    m_gsData.m_rotations.push_back(Mat4x4{ q.normalized() }.transposed());
}
```
これで読み込み完了！  

さて、そしたらまず位置が取れたということで点群で表示をしてみよう.  
実際はボリュームとして計算しなければならないが、点だけであれば形状が見えるはず.  
書くのは簡単でとりあえず点に対して座標変換をするだけ.  
ビューポート座標まで持って行ったものを白色で渡せばよい.  
詳しく知りたい人は座標変換の記事[^2]を読んでほしい.  

```c++
for (const auto& v : m_gsData.m_positions)
{
    auto tempV = DirectX::XMVector4Transform(DirectX::XMVectorSet(v.x, v.y, v.z, v.w), viewMat.transposed());

    // Viewに移した位置は後で使うので保持
    m_gsCalculateData.m_viewPos.push_back(Vec4{ tempV.m128_f32[0], tempV.m128_f32[1], tempV.m128_f32[2], tempV.m128_f32[3] });

    tempV = DirectX::XMVector4Transform(tempV, projMat);

    // 正規化デバイス座標へ
    float w = Abs(tempV.m128_f32[3]);
    tempV.m128_f32[0] = tempV.m128_f32[0] / w;
    tempV.m128_f32[1] = tempV.m128_f32[1] / w;
    tempV.m128_f32[2] = tempV.m128_f32[2] / w;
    tempV.m128_f32[3] = 1.0f;

    tempV = DirectX::XMVector4Transform(tempV, viewportMat.transposed());
    auto vv = Vec4{ tempV.m128_f32[0], tempV.m128_f32[1], tempV.m128_f32[2], tempV.m128_f32[3] };

    // Viewport座標のものを用意
    m_gsCalculateData.m_us.push_back(vv);

    if (IsCorrectRegionVertex(m_renderImage.width() - 1, m_renderImage.height() - 1, vv.xy()))
    {
        m_renderImage[static_cast<int>(vv.y)][static_cast<int>(vv.x)] = Palette::White;
    }
}
```

さて、この結果を見てみよう.  

![GS_03](Image/GS_03.png)  

うん、サボテンのモデルなんだけど、それっぽいのが見えてきている！  
このモデルはここ[^3]から持ってきた.  
これに色を付けるために色々頑張ることになる.  

そしたら実際にガウシアンスプラッティングをするために、まずは便利関数を用意する.  

1つ目は4x4行列から3x3行列を作る関数.  
```c++
auto Mat3_3FromMat4_4 = [](const Mat4x4& mat)
    {
        return Mat3x3
        {
            mat.value.r[0].m128_f32[0], mat.value.r[0].m128_f32[1], mat.value.r[0].m128_f32[2],
            mat.value.r[1].m128_f32[0], mat.value.r[1].m128_f32[1], mat.value.r[1].m128_f32[2],
            mat.value.r[2].m128_f32[0], mat.value.r[2].m128_f32[1], mat.value.r[2].m128_f32[2],
        };
    };
```

2つ目は3x3行列を転置する関数.  
```c++
auto Mat3_3Transposed = [](const Mat3x3& mat)
    {
        return Mat3x3
        {
            mat._11, mat._21, mat._31,
            mat._12, mat._22, mat._32,
            mat._13, mat._23, mat._33,
        };
    };
```
3つ目は3x3行列の掛け算.  
```c++
auto Mat3_3Mul = [](const Mat3x3& lhs, const Mat3x3& rhs)
    {
        return Mat3x3
        {
            // 1row
            lhs._11 * rhs._11 + lhs._12 * rhs._21 + lhs._13 * rhs._31,
            lhs._11 * rhs._12 + lhs._12 * rhs._22 + lhs._13 * rhs._32,
            lhs._11 * rhs._13 + lhs._12 * rhs._23 + lhs._13 * rhs._33,
            // 2row
            lhs._21 * rhs._11 + lhs._22 * rhs._21 + lhs._23 * rhs._31,
            lhs._21 * rhs._12 + lhs._22 * rhs._22 + lhs._23 * rhs._32,
            lhs._21 * rhs._13 + lhs._22 * rhs._23 + lhs._23 * rhs._33,
            // 3row
            lhs._31 * rhs._11 + lhs._32 * rhs._21 + lhs._33 * rhs._31,
            lhs._31 * rhs._12 + lhs._32 * rhs._22 + lhs._33 * rhs._32,
            lhs._31 * rhs._13 + lhs._32 * rhs._23 + lhs._33 * rhs._33,
        };
    };
```

この辺はよくある関数だけど、Siv3Dだと用意されてなかった...  
なので、自前で用意しただけである.  
まあ面倒ではあるけど、こういうのは用意すりゃいいんよね.  

さて、そしたら実際に計算をしていく.  
一番最初は3Dの共分散を計算する.  
これは次の式となる.  

```math
\Sigma = RSS^{T}R^{T}
```

回転行列とスケールを使って計算する感じだ.  
コードにすると次のような感じ.  

```c++
// まず3D共分散を計算
Mat4x4 RS =  m_gsData.m_rotations[i] * m_gsData.m_scales[i];
Mat4x4 transRS = RS.transposed();
Mat3x3 sigma3D3_3 = Mat3_3FromMat4_4(RS * transRS);
```

$`RS`$に対しての転置をしてるものを掛けている.  
これは

```math
(RS)^{T} = S^{T}R^{T}
```

という性質を上手く使ってるだけ.  
行列でよくやるやつだ.  

さて、そしたらこの3Dの共分散を次は2Dの共分散に落とし込む.  
やってることとしては2Dピクセル位置なので、まあ感覚としては確かにという感じだ.  
透視投影に変換してスクリーン座標系に持ってくのと、似たようなことをやっているだけに過ぎない.  
計算式としては以下の形.  

```math
\Sigma^{\prime} = JW \Sigma W^{T}J^{T}
```

ここにおいて$`W`$はビュー行列の3x3行列部分.  
$`\Sigma`$が3x3なのでそらそう.  
コードは以下の形.  

```c++
Mat3x3 W = Mat3_3FromMat4_4(viewMat);
```


次の$`J`$はちょっと複雑で、次のような形.  

```math
J = 
\begin{bmatrix}
\frac{f_{x}}{z} & 0 & -f_{x} \frac{x}{z^{2}} \\
0 & \frac{f_{y}}{z} & -f_{y} \frac{y}{z^{2}} \\
0 & 0 & 0
\end{bmatrix}
```

$`z`$に関してはviewの位置.  
ということでコードにすると次のような形となる.  

```c++
// WJを計算
Vec4 v = m_gsCalculateData.m_viewPos[i];
Mat3x3 J{
    static_cast<float>(fx / v.z),  0, -static_cast<float>(fx * v.x / (v.z * v.z)),
    0,  static_cast<float>(fy / v.z), -static_cast<float>(fy * v.y / (v.z * v.z)),
    0,0,0
};
```

最後にまだ触れてない$`f_{x},f_{y}`$について見る.  
今回のこれは焦点距離の$`f`$であり、計算としては

```math
f = \frac{resolution}{2} \frac{1}{\tan{\frac{FOV}{2}}}
```

で計算が可能!!  
後はこれを使って計算するだけ.  

```c++
// f= 0.5 * resolution /Tan(fov/2)より焦点距離を事前計算
float fov = m_camera->GetFov();
double tan_fov = Math::Tan(0.5 * fov);
double fx = 0.5 * ::Scene::Size().x / tan_fov;
double fy = 0.5 * ::Scene::Size().x / tan_fov;
```

今回はx,yのどちらもxを基準で計算することにする.  
ここまでで全部用意できたので、あとは計算をまとめて$`\Sigma^{\prime}`$を計算するだけ！  

```c++
Mat3x3 T = Mat3_3Mul(J , W);
Mat3x3 transT = Mat3_3Transposed(T);
Mat3x3 Result = Mat3_3Mul(T, sigma3D3_3);
Result = Mat3_3Mul(Result, transT);
m_gsCalculateData.m_sigmaMatrices.push_back(Result);
```

球面調和関数の計算もやっておく.  
これはパワー,式通りに計算するだけである.  
因みに書いたけどバグが取れなかったので、$`l=0`$以外はコメントアウトした.  
これでも結構それっぽい結果になったのでまあええか...と去年もなったなぁ...  
```c++
// SHを計算
for (int i = 0; i < m_gsData.m_rotations.size(); i++)
{
    Vec3 direction = m_gsData.m_positions[i].xyz() - m_camera->GetOrigin();
    direction.normalize();
    double x = direction.x, y = direction.y, z = direction.z;
    double xy = x * y, xz = x * z, yz = y * z, xx = x * x, yy = y * y, zz = z * z;

    Vec3 color =
        // l=0
        0.5 * Vec3::One()
        + 0.28209479177387814 * m_gsData.m_dcs[i].xyz() //float3(f_dc_0, f_dc_1, f_dc_2)
        /*
        // l=1
        - 0.48860251190291987 * y * m_gsData.m_shCoefficients[0][i].xyz()
        + 0.48860251190291987 * z * m_gsData.m_shCoefficients[1][i].xyz()
        - 0.48860251190291987 * x * m_gsData.m_shCoefficients[2][i].xyz()
        // l=2
        + 1.0925484305920792 * xy * m_gsData.m_shCoefficients[3][i].xyz()
        - 1.0925484305920792 * yz * m_gsData.m_shCoefficients[4][i].xyz()
        + 0.31539156525252005 * (2.0 * zz - xx - yy) * m_gsData.m_shCoefficients[5][i].xyz()
        - 1.0925484305920792 * xz * m_gsData.m_shCoefficients[6][i].xyz()
        + 0.54627421529603959 * (xx - yy) * m_gsData.m_shCoefficients[7][i].xyz()
        // l=3
        - 0.59004358992664352 * y * (3.0 * xx - yy) * m_gsData.m_shCoefficients[8][i].xyz()
        + 2.8906114426405538 * xy * z * m_gsData.m_shCoefficients[9][i].xyz()
        - 0.45704579946446572 * y * (4.0 * zz - xx - yy) * m_gsData.m_shCoefficients[10][i].xyz()
        + 0.3731763325901154 * z * (2.0 * zz - 3.0 * xx - 3.0 * yy) * m_gsData.m_shCoefficients[11][i].xyz()
        - 0.45704579946446572 * x * (4.0 * zz - xx - yy) * m_gsData.m_shCoefficients[12][i].xyz()
        + 1.4453057213202769 * z * (xx - yy) * m_gsData.m_shCoefficients[13][i].xyz()
        - 0.59004358992664352 * x * (xx - 3.0 * yy) * m_gsData.m_shCoefficients[14][i].xyz()*/;

    m_gsCalculateData.m_colors.push_back(Vec4{ color, 1.0 });
}
```

ここから実際に描画するターン.  
まず各頂点に対してZソートをして、手前から描くようにする.  
Zの基準はビュー空間におけるZである点は注意.  
```c++
// Z-Sort
Array<std::pair<double, int>> zSortList;
for (int i = 0; i < m_gsData.m_positions.size(); i++)
{
    zSortList.push_back({ m_gsCalculateData.m_viewPos[i].z, i });
}
std::sort(zSortList.begin(), zSortList.end(),
    [](const std::pair<double, int>& a, const std::pair<double, int>& b)
{
    return a.first > b.first;
});
```

ソートが終わったら色を計算する.  
色はAlpha値を使って手前から足していくような感じで計算をする.  
式として書くならこんな感じ.  

```math
\gamma_{j} = \sum_{i \in N} \alpha_{ij} c_{i} \tau_{ij}
```

ここで

* $`\gamma`$: 最終的な色
* $`\alpha`$: 現在のガウシアンの透過
* $`c`$: 現在のガウシアンの色
* $`\tau`$: 現在の手前との透過度

となる.  
ここで色は簡単、最初に読み込んだ値のまま.  

他の2つがちょっと特殊.  
先に$`\tau`$から見てみよう.  
$`\tau`$は手前の$`\alpha`$値を考慮して変化する値.  
書くのであればこんな感じ.  

```math
\tau_{ij}= \prod_{k=1}^{i-1}(1-\alpha_{ij}), \tau_{1j} = 1
```

こんな感じで手前の$`\alpha`$の影響を考えつつ減らしていくだけの処理だ.  
例えば先頭のガウシアンが計算の結果`opacity=0.7`となってるとすると、ここの値は

```math
\tau = 1-0.7=0.3
```

という感じになる.  
次のガウシアンではこれが掛けられるので、手前の濃いガウシアンがあったとしたら奥は影響力が弱くなるというわけだ.  
ここまでをコードで書くと次のような感じ.  

```c++
// 色を算出して足し合わせる
resultList[x][y] += opacity * m_gsCalculateData.m_colors[index] * alpha;

// 次のOpacityを減衰させるように
alphaList[x][y] *= (1.0 - opacity);
```

さて、ではガウシアンの透過度とは何か？  
ということで、$`\alpha`$を見ていこう.  

$`\alpha`$は次の式で定義されている.  

```math
\alpha_{ij} = \exp ({-\frac{1}{2}(u_{i}-x_{j})\Sigma_{i}^{\prime -1}(u_{i}-x_{j}^{T})}) * opacity
```

最後のOpacityは簡単だ、最初に読み込んだガウシアンの透過度だ.  
では$`\exp`$の部分は？これはマハラノビス距離というやつ.  
ガウシアンの中心からどれくらい近いかを表している.  
近ければ1に近づき、遠くなるほど0になるわけだ.  

![GS_04](Image/GS_04.webp)  

こんな感じで中心は値が大きいけど、遠くになるほど0に近づく.  
要は透過度だけでなく、そもそもガウシアン内かどうかを表す距離というのをマハラノビス距離というもので考慮しているわけだ！  

今までの計算で$`\Sigma`$は求まっている.  
なので、まずはこれを使って逆行列を計算する.  
実はこの$`\Sigma`$はここまでの計算で以下のような形になっている.  

```math
\Sigma = 
\begin{bmatrix}
A & B & 0 \\
B & D & 0 \\
0 & 0 & 0
\end{bmatrix}
```
なので、2x2の逆行列を求めりゃいいことになる.  3x3だけど実質必要なのは2x2なわけだ.  
まあスクリーン行列でスクリーン座標にしてるので、もともと縦横の2Dだから、3次元もいらないわけだね.  
そうなると計算としては

```math
\frac{1}{AD-BB}
\begin{bmatrix}
D & -B \\
-B & A
\end{bmatrix}
```

を行えば逆行列になる.  
これをコードに起こすと次のようになる.  

```c++
double determinant = 1.0 / (matrix._11 * matrix._22 - matrix._12 * matrix._12);
double m00 = (matrix._22) * determinant;
double m01 = -matrix._12 * determinant;
double m11 = (matrix._11) * determinant;
```

Bの部分は$`m_{01}`$で使いまわせるので、わざわざ4つ計算する必要はない.  

さて、そしたら後は$`u_{i}-x_{j}`$だが、

* $`u`$: ガウシアンの位置
* $`x`$: ピクセルの位置

となればよい.  
これは分かりやすくがうさんからの距離感出てるね.  
ということでコードにするとこんな感じ.  

```c++
const Vec2 pixelPos{ x,y };

// Opacityを計算
Vec2 d = m_gsCalculateData.m_us[index].xy() - pixelPos;
```
最後に先ほどのマハラノビス距離を計算して、opacityを掛ければ終わり.  

```c++
double opacity = -0.5 *
    (m00 * d.x * d.x + m11 * d.y * d.y + 2.0 * m01 * d.x * d.y);
opacity = Exp(opacity) * m_gsData.m_opacities[index];
```

これちょっとわかりにくいかもだけど、実際に行列計算するとこれであってます.  
$`d=u-x`$より,

```math
\begin{split}
&
\begin{bmatrix}
d.x & d.y
\end{bmatrix}
\begin{bmatrix}
D & -B \\
-B & A
\end{bmatrix}
\begin{bmatrix}
d.x \\ d.y
\end{bmatrix}
= \\
&
 \begin{bmatrix}
d.x & d.y
\end{bmatrix}
\begin{bmatrix}
Dd.x -Bd.y \\
-Bd.x+Ad.y
\end{bmatrix} = \\
& d.x(Dd.x -Bd.y) + d.y(-Bd.x+Ad.y) = \\
& Ad.y*d.y -2Bd.x*d.y + Dd.x*d.x
\end{split}
```
となるわけだ.  

少し注意してほしいがコードだと$`+`$で符号違う...みたいなコードになってる.    
そもそも$`m_{01}=-B*determint`$と今回は定義してるため、符号がこれは符号反転してるので正解.  
もし$m_{01}=B*determint$と定義するとしたら、$`-`$のままでよい.  

さて、描画した結果は以下のような感じ.  

![GS_05](Image/GS_05.webp)  

うん、いい感じだ.  
CPUだとこのレベルの描画でもかなり重い...  
次やるとしたらGPUでの組み込みも検討したいところ.  

[^1]: [Siv3D Advent Calendar 2025](https://qiita.com/advent-calendar/2025/siv3d)  
[^2]: [3D座標変換](./Trans.md)  
[^3]: [【ダウンロード可】3Dガウシアン スプラッティング データ(PLY)](https://note.com/steam_studio/n/n71bdee0991be)  
