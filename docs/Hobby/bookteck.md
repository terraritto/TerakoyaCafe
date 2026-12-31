# 技術書まとめ
持ってる技術書の羅列.  
実装してみたいなとかも羅列していきたい.  

| 本 | 確認済み | 実装したいもの |
| :--- | :--- | :--- |
| CG洋書(和訳あり) |||
| Jim Blinn’s Corner 日本語版 (1) A Trip Down the Graphics Pipeline | ✅ | 円を描く<br>スプラインでティーポット<br>正四面体の描画<br>隠線消去<br>~~クリッピング~~<br>テクスチャマッピング |
| Jim Blinn's Corner: Dixty Pixels (Jim Blinn's Corner Series) | ✅ | 離散フーリエ変換<br>逆離散フーリエ変換<br>FFT<br>box filter<br>tent filter<br>~~sinc~~<br>~~lanczos~~<br>warnock's algorithm<br>YCrCb<br>YIQ<br>S-Video(YC)<br>low pass filter<br>notch filter<br>comb filter<br>DCT<br>random dither<br>ordered dither<br>error diffusion dither |
| An Integrated Introduction to Computer Graphics and Geometric Modeling | ✅ | ~~シェルピンスキの三角形~~<br>pentagonal gasket<br>fractal swiss flag<br>~~koch snowflake~~<br>C-curve<br>fractal hangman<br>fractal bush<br>fractal tree<br>fractal star<br>fractal flower<br>fractal leaf<br>~~hilbert curve~~<br>fractal staircase<br>~~カントール集合~~<br>fractal pentagram<br>fractal diamond<br>fractal tower<br>fixed-point root finding algorithm<br>ガウスの消去法<br>~~ヤコビ法~~<br>~~ガウス・ザイデル法~~<br>Ron's algorithm<br>Tao's algorithm<br>~~マンデルブロ集合~~<br>Cylinder intersection<br>Cone Intersection<br>トーラス<br>general quadric surface<br>Surface of revolution<br>CSG<br>B-Rep<br>winged-edge<br>Octree<br>~~グローシェーディング~~<br>~~フォンシェーディング~~<br>~~depth buffer~~<br>スキャンライン法<br>~~depth sort法~~<br>BSP tree<br>ラジオシティ法<br>de Casteljauのアルゴリズム<br>バーンステイン基底関数<br>de Casteljauによる曲面<br>バーンステイン基底関数による曲面<br>de Casteljauの細分割アルゴリズム<br>ベジェ曲線のレイトレ<br>ベジェ曲面のレイトレ<br>B-スプライン曲線<br>NURBS曲線<br>Boehm's knot insertion algorithm<br>Oslo algorithm<br>B-スプライン曲線のレイトレ<br>B-スプライン曲面のレイトレ<br>lane-Riesenfield algorithm<br>schaefer's knot insertion algorithm<br>box splineの細分割<br>quadrilateral meshの細分割<br>triangular meshの細分割 |
| Graphics Gems (Graphics Gems - IBM) |||
| SHADER X7 Advanced Rendering Techniques |||
| GPU PRO Advanced Rendering Techniques |||
| GPU PRO 3 Advanced Rendering Techniques |||
| GPU PRO 4 Advanced Rendering Techniques |||
| GPU Gems 2 日本語版 —ハイパフォーマンス グラフィックスとGPGPUのためのプログラミング テクニック— |||
| GPU Zen: 02 |||
| RAYTRACING GEMS |||
| RAYTRACING GEMS II |||
| Physically Based Rendering 4th Edition |||
| Realtime Rendering 4th Edition |||
| Advanced Global Illumination | ✅ | ~~グローシェーディング~~<br>~~フォンシェーディング~~<br>~~テクスチャマッピング~~<br>bump mapping<br>displacement mapping<br>environment mapping<br>lafortune brdf<br>he brdf<br>bvh<br>octree<br>bsp tree<br>ビュフォンの針<br>~~台形公式~~<br>重点サンプリング<br>層化サンプリング<br>N-Rooks Sampling<br>MIS<br>QMC<br>Hammersley列<br>halton列<br>sobol列<br>niederreiter列<br>van der corput列<br>light tracing<br>BDPT<br>Gauss-Seidelラジオシティ<br>progressiveラジオシティ<br>bidirectionalラジオシティ<br>metropolis light transport<br>box filter<br>通常のライト選択<br>面積によるライト選択<br>光量によるライト選択<br>flood fill algorithm<br>環境マップの2D LUTの作成<br>RIS<br>photon mapping<br>beam tracing<br>hemicube algorithm<br>southwellの緩和法<br>chebyshev iteration<br>conjugate gradient method<br>random walkによるラジオシティ<br>photon輸送シミュレーション<br>ヒストグラム法 for radiosity<br>カーネル密度推定(photon)<br>最近傍推定(photon mapping)<br>instant radiosity<br>MIS<br>AMR法<br>final gathering<br>BLPT<br>MLT<br>irradiance caching<br>lightcuts<br>multidimensional lightcuts<br>ボリュームレンダリング<br>henyey-Greestein位相関数の可視化<br>Rayleighの位相関数<br>フォトンマッピングでのボリュームレンダリング<br>SSS<br>ダイポールモデル<br>Nonconstant media<br>tumblin rushmeier tonemap<br>ward tonemap<br>ward's histogram methods<br>kd-tree<br>precomputed radiance transfer(PRT)<br>All-Frequency PRT |
| Realistic Ray Tracing, Second Edition | ✅ | ~~liner congruence generator~~<br>n rooks<br>jittered<br>multi-jittered<br>poisson disk sampling<br>box filter<br>tent filter<br>cubic spline filter<br>QMC sampling<br>thin lens<br>motion blur<br>stripe texture<br>perlin texture<br>marble texture<br>球へのマッピング<br>biliner interpolation<br>bicubic interpolation<br>BVH<br>schlick近似<br>対数平均輝度<br>輝度スケーリング演算子<br>Reinhard tone mapping<br>extended Reinhard tone mapping<br>photon mapping<br>participating media<br>henyey-Greenstein位相関数<br>3D lineのレイトレ<br>nurbus surfaceのレイトレ<br>displacement map<br>sunlight and skylight<br>subsurface scattering |
| An Introduction to Ray Tracing | ✅ |adaptive supersampling<br>statistical supersampling<br>球のuv<br>凸四角形の逆マッピング<br>Boxの交差<br>二次方程式の交差<br>円の逆マッピング<br>シリンダーの逆マッピング<br>コーンの逆マッピング<br>CSG表現<br>binary search<br>newton法<br>regular falsi<br>ラゲール法<br>スツルム列<br>デカルトの符号則<br>トーラスの交差判定<br>superquadricsの交差判定<br>メタボールの交差判定<br>octree<br>bsptree<br>bicubic patch<br>BFGS法<br>poisson disk sampling<br>box filter<br>weighted reconstruction filter<br>ラジオシティ法<br>コーントレーシング<br>DOF<br>BVH<br>convex hull<br>lagrange multiplier<br>regular grid<br>chi-Square Distribution<br>students-T分布<br>beam tracing<br>whitted method<br>heckbert method |
| Raytracing from the Ground Up |||
|Foundations of Game Engine Development, Volume 1: Mathematics|||
| Foundations of Game Engine Development, Volume 2: Rendering | ✅ |~~CIE XYZ色空間~~<br>sRGB色空間<br>ガンマ補正<br>トポロジーリスト<br>~~face culling~~<br>fullscreen pass(三角形一つで画面全部描画する奴)<br>~~perspective correct~~<br>scissor rect<br>depth test(階層化あり)<br>stencil test<br>depthbounds test<br>blending<br>全部の描画を行う projection matrix<br>ortho graphic projection<br>oblique clipping planes<br>キューブテクスチャマッピング<br>接空間表示<br>normal mapping<br>parallax mapping<br>horizontal mapping<br>AO mapping<br>cascade shadow map<br>shadow depth offset<br>stencil shadows<br>polygon clipping<br>polyhedron clipping<br>frustum culling<br>light culling<br>shadow culling<br>decal<br>billboard<br>halo<br>HBAO<br>atmospheric shadowing<br>motion blur<br>marching cubes |
| Geometry for Computer Graphics: Formulae, Examples and Proofs |||
| Geometry for Programmers |||
| Computer Graphics Through OpenGL From Theory to Experiments |||
| 3D Graphics Rendering Cookbook |||
| The Modern Vulkan Cookbook |||
| Mastering Graphics Programming with Vulkan |||
| WebGL Gems | ✅ ||
| WebGL Insights 日本語版 |||
| Computer Graphics From Scratch |||
| CG和書 |||
| CG Magic:レンダリング | ✅ | ラジオシティ法<br>分散レイトレーシング<br>拡散レイトレーシング<br>双方向パストレーシング<br>metropolis light transport<br>層化サンプリング<br>QMCサンプリング<br>irradiance caching<br>irradiance gradient<br>kd-tree<br>レイキャスティング法<br>adaptive ray sampling<br>marching cube<br>participating media<br>henyey-Greenstein<br>Volume Rendering Equation<br>ray marching<br>Adaptive Ray Marching<br>Volume Photon mapping<br>deep shadow map<br>bssrdf<br>single scattering<br>multi scattering<br>ダイポールモデル<br>TranslucentMaterial<br>マルチポールモデル<br>マルチレイヤーモデル<br>lucas-kanade法<br>depth from stereo<br>light field<br>~~XYZ色空間~~<br>Luv色空間<br>LogLuv<br>IBL<br>環境マップによるIBL<br>k-means<br>pre filtering<br>irradiance enviroment map<br>Ambient Occlusion Map<br>schlick model<br>Ashikhmin & Shirley model<br>He & Torrance Model<br>Oren-Nayar Model<br>Lafortune Model<br>BTF<br>SVD/PCA<br>PRT<br>wavelet変換 |
| 粒子ボリュームレンダリング | ✅ | marching cube<br>LIC法<br>IDW法<br>ニュートン・ラプソン法<br>blinnモデル<br>kajiyaモデル<br>sabellaモデル<br>ray casting法<br>slice by slice法<br>格子投影法<br>事前積分法<br>粒子ボリュームレンダリング<br>PBVR<br>メトロポリスサンプリング<br>平行投影 |
| DirectX9 実践プログラミング |||
| DirectX11 3Dプログラミング |||
| Direct3D 12 ゲームグラフィックス実践ガイド |||
| DirectX12の魔導書 3Dレンダリングの基礎からMMDモデルを踊らせるまで |||
| HLSLシェーダーの魔導書 シェーディングの基礎からレイトレーシングまで |||
| フォトンマッピング ー実写に迫るコンピュータグラフィックス |||
| リアルタイムシャドウ |||
| Computer Graphics Gems JP 2012 |||
| Computer Graphics Gems JP 2013/2014 |||
| Computer Graphics Gems JP 2015 |||
| ゲーム制作者になるための3Dグラフィックス技術 |||
| リアルタイムグラフィックスの数学 GLSLではじめる シェーダプログラミング |||
| 実例で学ぶゲーム3D数学 | ✅ | 2D直線交差<br>ray同士の交差<br>光線と平面の交差<br>AABBと平面の交差<br>3つの平面の交差<br>光線と円の交差<br>~~光線と球の交差~~<br>2つの円の交差<br>2つの球の交差<br>球とAABBの交差<br>球と平面の交差<br>~~光線と三角形の交差~~<br>光線とAABBの交差<br>2つのAABBの交差<br>Winged edge model<br>三角形ストリップ<br>stripe(ストリップ処理アルゴリズム)<br>三角形ファン<br>プログレッシブメッシュ<br>距離フォグ<br>4分木<br>8分木<br>BSP木<br>ポータルカリング<br>~~線形合同法~~<br>メルセンヌツイスター |
| 流体エンジンアーキテクチャ |||
| VPythonで見て学ぶ物理シミュレーション入門 | ✅ ||
| 色彩工学 第二版 |||
| IT Text コンピュータグラフィックスの基礎 |||
| メディア学体系11 CGによるシミュレーションと可視化 |||
| CGは数学でできている 映像数学の展望 |||
| ディジタル画像処理 CG-ARTS |||
| 計算機科学 |||
|ヒューリスティック探索　合理的なAIを作るためのアルゴリズム| ✅ | ベルマン・フォード法<br>重みつきA*<br>anytime repairing A*<br>山登り法(HC)<br>強制山登り法(EHC)<br>焼きなまし法(SA)<br>二分ヒープ<br>フィボナッチヒープ<br>基数ヒープ<br>バケットプライオリティキュー<br>連鎖法(ハッシュ解決)<br>開番地法(ハッシュ解決)<br>置き換え法(ハッシュ解決)<br>剰余法(ハッシュ関数)<br>積算ハッシュ法(ハッシュ関数)<br>ゾブリストハッシュ法(ハッシュ関数)<br>差分ハッシュ(ハッシュ関数)<br>遅延重複検出(ハッシュ)<br>反復深化深さ優先探索(DFID)<br>コスト制限付き深さ優先探索(CLDFS)<br>反復深化A*(IDA*)<br>コスト制限付き深さ優先探索A*(CLDFS-IDA*)<br>両方向探索<br>meet in the middle法<br>perimeter search<br>シンボリック幅優先木探索<br>シンボリック幅優先グラフ探索<br>シンボリックA*探索<br>ビームサーチ<br>単調ビームサーチ<br>Top-kサンプリング<br>Top-pサンプリング<br>モンテカルロ木探索<br>深さ優先分枝限定法(DFBnB)<br>幅制限探索(WBS)<br>反復幅制限探索<br>最良優先幅制限探索(BFWS)<br>並列A*探索(PA*)<br>ハッシュ分配A*探索(HDA*)<br>簡約ゾルリストハッシュ法(AZH)<br>PRA*<br>TDS<br>外部記憶幅優先探索(External BrFS)<br>外部記憶A*探索(external A*)<br>パターンデータヒューリスティック<br>Structured Duplicate Detection<br>Batch A*<br>Expectiminimax法 |
| 人工知能入門 ー歴史、哲学、基礎・応用技術ー |||
| パターン認識と機械学習 上(PRML) |||
| パターン認識と機械学習 下(PRML) |||
| 続・わかりやすい パターン認識 教師なし学習入門 |||
| ゼロから作るDeepLearning 3 |||
| CV最前線 2022 Spring |||
| CV最前線 2022 Summer |||
| CV最前線 2022 Autumn |||
| CV最前線 2022 Winter |||
| CV最前線 2023 Spring |||
| CV最前線 2023 Summer |||
| 計算統計学の方法 -ブートストラップ・EMアルゴリズム・MCMC- |||
| ゼロからできるMCMC | ✅ | ~~線形合同法~~<br>メルセンヌツイスター<br>重点サンプリング<br>メトロポリス法<br>ジャックナイフ法<br>再重み付け法<br>HMC法<br>RHMC法<br>ギブスサンプリング法(熱浴法)<br>メトロポリス・ヘイスティングス法<br>wolffアルゴリズム<br>最急降下法<br>焼きなまし法<br>レプリカ交換法<br>多重ステップ法<br>共役勾配法(CG法)<br>BiCG法<br>multi-masp CG法 |
| 基本からわかる信号処理 講義ノート |||
| ディジタル信号処理 萩原将文 |||
| コードコンプリート CODE COMPLETE 上 |||
| ルールズ・オブ・プログラミング より良いコードを書くための21のルール |||
| はじめて学ぶプログラム設計 |||
| プリンシプルオブプログラミング |||
| アルゴリズムイントロダクション 第三版 第一巻 基礎・ソート・データ構造・数学 |||
| SCHAUM's outlines principles of computer science |||
| 情報理論 今井秀樹 |||
| 計算理論の基礎 2 計算可能性の理論 |||
| コンパイラ 作りながら学ぶ |||
| プログラミング言語処理系 |||
| オートマトン・言語理論の基礎 |||
| 白と黒のとびら オートマトンと形式言語をめぐる冒険 |||
| 数値計算の常識 |||
| データベース入門 |||
| マスタリング TCP/IP 入門編 第5版 |||
| ネットワークはなぜつながるのか |||
| プログラミングコンテストチャレンジブック |||
| x86系コンピュータを動かす理論と実装 作って理解するOS |||
| Operating System Concepts Ninth Edition |||
| コンピュータの構成と設計 上 |||
| 絵で見てわかるOS/ストレージ/ネットワーク  |||
| マンガとイラストでわかる！ GPU最適化入門 |||
| 猫でもわかるC++プログラミング |||
| 明快C++入門編 |||
| C++実践プログラミング 第二版 |||
| C++プログラミング入門 新版 |||
| Effective C++ 第三版 |||
| C++ポケットリファレンス |||
| C++11/14コア言語 |||
| Mastering the C++17 STL |||
| C++で作る |||
| Unreal Engine 4で極めるゲーム開発 |||
| User Interface programming for games |||
| ゲームプログラマーになる前に覚えておきたい技術 |||
| Game Programming Primer |||
| 物理・化学 |||
| 力学 原島 鮮 |||
| 大学生のための基礎シリーズ4 物理学入門 I.力学 |||
| 大学生のための基礎シリーズ5 物理学入門 2.電磁気学 |||
| 物理入門コース 力学 |||
| 物理入門コース 電磁気学 I |||
| 物理入門コース 量子力学 I |||
| 電磁気学 砂川重信 |||
| 基幹物理学 こつこつと学ぶ人のためのテキスト |||
| 新版 量子論の基礎 その本質のやさしい理解のために |||
| 現代の量子力学 上 J.J.サクライ |||
| 量子力学 I 小出昭一郎 |||
| 量子力学 II 小出昭一郎 |||
| 趣味で相対論 |||
| 力学 キャンパス・ゼミ |||
| 化学の基礎 化学入門コース1 |||
| 数学 |||
| 集合と位相 裳華房 |||
| 基礎統計学I 統計学入門 |||
| セガ的基礎線形代数講座 |||
| テキスト 複素解析 |||
| 曲線と曲面の微分幾何 |||
| 曲線と曲面 ー微分幾何学的アルプローチー |||
| 理工系の数学入門コース 1 微分積分 |||
| 理工系の数学入門コース 3 ベクトル解析 |||
| 理工系の数学入門コース 6 フーリエ解析 |||
| 理工系の数理 線形代数 |||
| シリーズ 工学のための数学 5 確率 |||
| ラング 解析入門 |||
| ラング 続 解析入門 |||
| 基礎数学 1 線形代数入門 |||
| 線形代数 キャンパス・ゼミ |||
| 微分積分 キャンパス・ゼミ |||
| 統計学 キャンパス・ゼミ |||
| 常微分方程式 キャンパス・ゼミ |||
| ベクトル解析 キャンパス・ゼミ |||
| 複素関数 キャンパス・ゼミ |||
| 数学ソフトウェアの作り方 コンピュータと数学の織り成す革新 |||
| これならわかる最適化数学 基礎原理から計算手法まで |||
| マグロウヒル大学演習 離散数学 コンピュータサイエンスの基礎数学 |||
| 同人 |||
| 最新 Visual Studio とDirectX9.0Exで戦う3Dプログラミング |||
| DirectX12 Programming Vol.2 |||
| DirectX12 Programming Vol.3 |||
| DirectX12 Programming Vol.4 |||
| DirectX Raytraing Programming Vol.1 |||
| DirectX12 MASTERY Vol.1 |||
| DirectX12 MASTERY Vol.2 |||
| Vulkan Programming Vol.2 |||
| Vulkan Programming Vol.4 |||
| Vulkan Raytraing Programming Vol.1 |||
| Vulkan MASTERY Vol.1 |||
| Vulkan MASTERY Vol.2 | ✅ | 圧縮テクスチャ<br>ダウンサンプルによるMip生成<br>SPD法によるMip生成<br>テクスチャにして保存する方法<br>中間バッファなしのアップロード(WriteToSubresource)<br>GDeflate |
| 3DグラフィックスAPI Vulkanを出来るだけやさしく解説する本 |||
| Mathematics Behind RayTracing |||
| 今から始めるイメージベースドライティング | ✅ | GGX<br>重要度サンプリング<br>diffuse IBL<br>specular IBL<br>sRGB<br>Reinhard Tonemap<br>ACES filmic Tonemap<br>PBR neural ToneMapper |
| BSDF for Raytracing |||
| GGXは何処から来たのか |||
| Rust Graphics Fundamentals Vol.1 | ✅ ||
| Rust Graphics Fundamentals Vol.2 |||
| ジェネラティブアートの本 |||
| p5.jsでつくるテックノスタルジア | ✅ | ゲームボーイ風<br>アスキーアート風 |
| ランレングスコード法による高速ブロッブ解析 | ✅ | 周辺画素参照法<br>輪郭線追跡法<br>シードフィル<br>ランレングスコード法<br>ランレングスコード符号化 |
| 今すぐ使う JPEG XL |||
| JPEGの裏側 | ✅ | YCbCr表色系<br>クロマサンプリング<br>離散コサイン変換<br>量子化テーブル<br>量子化テーブルのスケーリング<br>ハフマン符号化<br>ランレングス符号化|
| WebPの秘密 | ✅ | ハフマン符号<br>LZ77 |
| MPEGの魔法 | ✅ ||
| 理想のカラーピッカー作ってみた！ | ✅ ||
| TinySRPG アルゴリズムブック JavaScriptのコードで学ぶシミュレーションRPGの処理 |||
| UNIBOOKS 8 |||
| unitips Vol.09 2022 |||
| unitips Vol.10 2023 |||
| unitips Vol.12 2025 | ✅ ||
| Unity シェーダープログラミング Vol.1 |||
| Unity シェーダープログラミング Vol.2 |||
| Unity シェーダープログラミング Vol.3 |||
| Unity シェーダープログラミング Vol.4 |||
| Unity シェーダープログラミング Vol.5 |||
| Unityで分かる！！作ってみる！シェーダー入門 |||
| Unity実践Universal Render Pipeline 基礎からポストエフェクトまで |||
| Unity JobSystemで大群を動かす！ 実用Boidsシミュレーション | ✅ | Boids<br>近傍探索<br>当たり判定 |
| UnityでつくるGPU駆動Boidsシミュレーション |||
| SDF Draws a Unreal Engine Shader Book |||
| 日向基研紀要 1 |||
| ピーテク通信2023年 夏号 |||
| C++プログラミング診断室 |||
| ゼロから作る自作ライブラリ ー標準C++ユーザ定義編ー |||
| C++でWebページ作成 EmscriptenとSDLでWebページを作る本 | ✅ ||
| C++で挑む2Dアニメーションシステム制作演習 |||
| C++で挑む2Dアニメーションシステム制作演習 第二版 |||
| C++でできる！OS自作入門 |||
| C/C++ 警告集 ～その警告大丈夫ですか？～ |||
| C++プログラム高速化のための知識と計測 |||
| C++ しゅうせいたい！ |||
| C++20 コア言語機能 |||
| C++20 Ranges |||
| C++20 Modules |||
| C++20 ライブラリ機能 Vol.1 |||
| C++20 ライブラリ機能 Vol.2 |||
| C++20 落穂拾い |||
| C++23 Ranges |||
| C++23 ライブラリ機能1 | ✅ ||
| C++23 ライブラリ機能2 | ✅ ||
| ゲーム開発者のためのC++11\~C++20 |||
| ゲーム開発者のためのC++17\~C++23 |||
| Rustコンパイラをハックする rustc_privateの歩き方 |||
| 作ってわかるTEX言語 |||
| Layer Walker Vol.1 ファミコンエミュレータを作る本 |||
| GBAで学ぶ低レイヤー GBAで始めるベアメタルプログラミング | ✅ ||
| RUBYで作るCPU | ✅ ||
| レーザー本総編集 |||
| 積み基板を作らないための電子工作入門 |||
| Rustで始めるTCP自作入門 |||
| QUICの参考書 |||
| くいっく プロトコル解説シリーズHTTP/3 編 |||
| KLab Teck Book Vol.4 |||
| KLab Teck Book Vol.6 |||
| KLab Teck Book Vol.10 |||
| KLab Teck Book Vol.12 |||
| 4x4リバーシで強化学習!! ～テーブルベースの強化学習～ |||
| モザイク除去から学ぶ最先端ディープラーニング |||
| 2021年のディープラーニング論文を1人で読む 上 |||
| 2021年のディープラーニング論文を1人で読む 下 |||
| AI論文年鑑 2025 | ✅ ||
| ローカルLLM環境構築ノート 2026・秋号 | ✅ ||
| ローカルLLMで挑戦 コーディングエージェントとAIチーム～DirectX12プログラミング～ | ✅ ||
| 物理ガール ケプラーの法則 |||
| 量子ガール |||
| 量子ガール～グローバーのアルゴリズム |||
| How To Hello Quantum |||
| 超伝導量子コンピュータの物理 |||
| 量子計算機事始め |||
| 量子コンピュータ手習い |||
| Effective 量子コンピュータ |||
| More Effective 量子コンピュータ |||
| 螺旋タイリング 成立史から現代的解釈へ | ✅ | reguiar tiling<br>semi-regular tiling |
| 代数的数を作る 多項式の根と因数分解のアルゴリズム |||
| 図解 低レイヤーの挑戦 仮想の技術 |||
| ひとりぼっちの数学生活 |||
| 技術者のためのやさしい数学 Vol.2 |||
| チルノの数学ノート Vol.1 |||
| チルノの数学ノート Vol.2 |||
| チルノの数学ノート Vol.3 |||
| せつラボ ～圏論の基本～ |||

集めるかは別としてメモってある本  

| タイトル |
| :--- |
| Developing Graphics Frameworks with Java and OpenGL |
| Computer Graphics Programming in Opengl With Java |
| A Biography of the Pixel |
| Image Objects: An Archaeology of Computer Graphics |
| Developing Graphics Frameworks with Python and OpenGL |
| Math for Programmers: 3D graphics, machine learning, and simulations with Python |
| Learn OpenGL: Learn modern OpenGL graphics programming in a step-by-step fashion. |
| Robust and Error-Free Geometric Computing |
| VR Developer Gems |
| The Ray Tracer Challenge: A Test-Driven Guide to Your First 3D Renderer |
| Real-Time 3D Graphics with WebGL 2: Build interactive 3D applications with JavaScript and WebGL 2 (OpenGL ES 3.0), 2nd Edition |
| OpenGL 4 Shading Language Cookbook: Build high-quality, real-time 3D graphics with OpenGL 4.6, GLSL 4.6 and C++17, 3rd Edition |
| GPU Pro 2 |
| GPU Pro 5: Advanced Rendering Techniques |
| GPU Pro 6: Advanced Rendering Techniques |
| GPU Pro 7: Advanced Rendering Techniques |
| Metal Programming Guide: Tutorial and Reference via Swift |
| Introduction to Computer Graphics and the Vulkan API: Third Edition |
| Advanced High Dynamic Range Imaging (English Edition) 2nd |
| Vulkan Cookbook |
| Game Physics Cookbook |
| Learning Vulkan |
| Programming Massively Parallel Processors: A Hands-on Approach |
| Handbook of Digital Image Synthesis: Scientific Foundations of Rendering |
| Vulkanプログラミングガイド -Vulkan Programming Guide日本語版- |
| Image Content Retargeting: Maintaining Color, Tone, and Spatial Consistency |
| Augmented Reality: Principles and Practice |
| Game Engine Gems |
| Game Engine Gems 2 |
| Game Engine Gems 3 |
| Introduction To 3D Game Programming With Direct X 12 |
| Essential Mathematics for Games and Interactive Applications |
| OpenGL Superbible: Comprehensive Tutorial and Reference |
| 初めてのThree.js 第2版 ―WebGLのためのJavaScript 3Dライブラリ |
| Three.js Cookbook |
| Introduction to Computer Graphics: A Practical Learning Approach |
| GPGPU Programming for Games and Science |
| Computer Vision Metrics: Survey, Taxonomy, and Analysis of Computer Vision, Visual Neuroscience, and Visual AI |
| Multithreading for Visual Effects |
| Real-Time 3D Rendering with DirectX and HLSL: A Practical Guide to Graphics Programming |
| Interactive Computer Graphics: A Top-Down Approach with WebGL |
| OpenGL ES 3.0 Programming Guide |
| Direct3D Rendering Cookbook |
| Practical Algorithms for 3D Computer Graphics |
| Computer Graphics: From Pixels to Programmable Graphics Hardware |
| The History of Visual Magic in Computers: How Beautiful Images are Made in CAD, 3D, VR and AR |
| Learn OpenGL ES: For Mobile Game and Graphics Development |
| Computer Graphics: Principles and Practice |
| OpenGL ES 2 for Android: A Quick-Start Guide |
| WebGL Programming Guide: Interactive 3D Graphics Programming with WebGL |
| CUDA Handbook: A Comprehensive Guide to GPU Programming |
| OpenGL Development Cookbook |
| OpenGL Programming Guide: The Official Guide to Learning OpenGL, Version 4.5 with SPIR-V |
| The HDRI Handbook 2.0: High Dynamic Range Imaging for Photographers and CG Artists |
| Fundamentals of Computer Graphics |
| Introduction to 3D Game Programming with DirectX 11 |
| GPU Computing Gems －Emerald Edition 日本語版－ |
| Practical Rendering and Computation with Direct3D 11 |
| 3D Engine Design for Virtual Globes |
| ゲームプログラミングのための3Dグラフィックス数学 |
| Game Development Tools |
| Beginning DirectX 11 Game Programming |
| 3D Graphics for Game Programming |
| Computer Graphics with Open GL |
| Computer Vision: Algorithms and Applications |
| Game Physics Pearls |
| Polygon Mesh Processing |
| High Dynamic Range Imaging, Second Edition: Acquisition, Display, and Image-Based Lighting |
| iPhone 3D Programming: Developing Graphical Applications with OpenGL ES |
| Light and Skin Interactions: Simulations for Computer Graphics Applications |
| Game Programming Gems |
| Game Programming Gems 2 |
| Game Programming Gems 3 |
| Game Programming Gems 4 |
| Game Programming Gems 5 |
| Game Programming Gems 6 |
| Game Programming Gems 7 |
| Game Programming Gems 8 |
| Video Game Optimization |
| Temporal Coherence in Real-Time Rendering: Practical Approaches for Capitalizing on Temporal Coherence in the Domain of Real-Time Rendering |
| Mathematics for Computer Graphics |
| OpenGL Shading Language |
| GPU-BASED REAL-TIME SOLID VOXELIZATION FOR VOLUME GRAPHICS |
| GPU Gems 3 日本語版 |
| Color Imaging: Fundamentals and Applications |
| Data Structures and Algorithms for Game Developers |
| GAME PHYSICS ENGINE DEVELOPMENT: HOW TO BUILD A ROBUST COMMERCIAL-GRADE PHYSICS ENGINE FOR YOUR GAME |
| Real-Time Volume Graphics |
| Geometric Data Structures for Computer Graphics |
| Direct3D SHADERX: Vertex & Pixel Shader Tips and Techniques |
| Shaderx 2: Introduction & Tutorials With Directx 9 |
| Shaderx2: Shader Programming Tips & Tricks With Directx 9 |
| Shaderx 3: Advanced Rendering With DirectX And OpenGL |
| ShaderX4: Advanced Rendering Techniques |
| Shader X5: Advanced Rendering Techniques |
| Shader X6: Advanced Rendering Techniques |
| The Cg tutorial―プログラム可能なリアルタイムグラフィックス完全ガイド |
| Michael Abrash's Graphics Programming Black Book |
| Principles of Digital Image Synthesis |
| Radiosity: A Programmer's Perspective |
| Radiosity and Realistic Image Synthesis |
| Simulating Humans: Computer Graphics Animation and Control |
| Introduction to Computing with Geometry |
| Graphics Shaders: Theory and Practice, Second Edition |
| ゲームプログラミングのためのリアルタイム衝突判定 |
| Geometric Tools for Computer Graphics (The Morgan Kaufmann Series in Computer Graphics) |
| 3D Game Engine Design: A Practical Approach to Real-Time Computer Graphics (The Morgan Kaufmann Series in Interactive 3d Technology) |
| Advanced Graphics Programming Using OpenGL |
| OpenGL Insights 日本語版 (54名のエンジニアが明かす最先端グラフィックス プログラミング) |
| Level of Detail for 3D Graphics |
| Graphics Gems II (Graphics Gems - IBM Book 2) |
| Graphics Gems III (IBM Version): Ibm Version (Graphics Gems - IBM) |
| Graphics Gems (The Graphics Gems Series Book 4) (English Edition) |
| Graphics Gems V (IBM Version) (Graphics Gems - IBM Book 5) |
| Jim Blinn's Corner: Notation, Notation, Notation (Jim Blinn's Corner Series) |
| Practical Linear Algebra: A Geometry Toolbox, Third Edition |
| コンピュータ・ジオメトリ―計算幾何学:アルゴリズムと応用 |
| ゼロからのOS自作入門 |
| 自作OSで学ぶマイクロカーネルの設計と実装 |
| プログラミング作法 |
| リーダブルコード ―より良いコードを書くためのシンプルで実践的なテクニック |
| CODE COMPLETE 第2版 下 完全なプログラミングを目指して |
| 良いコード/悪いコードで学ぶ設計入門 ―保守しやすい 成長し続けるコードの書き方 |
| 3DCGの数理と応用 |
| 詳解 3次元点群処理 Pythonによる基礎アルゴリズムの実装 |
| 詳解 確率ロボティクス Pythonによる基礎アルゴリズムの実装 |