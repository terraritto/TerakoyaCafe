# メモまとめ
* CG  
    * Basics
        - ブレゼンハムのアルゴリズム: [link](CG/Basics/Bresenham.md) 
            [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/BresenhamSample.h) 
            [Movie](https://youtu.be/mRRQs_vFNXk)

        - DDA: [link](CG/Basics/DDA.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/DDASample.h)  

        - Cohen-Sutherlandのアルゴリズム: [link](CG/Basics/CohenSutherland.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/CohenSutherlandSample.h) 
        [Movie](https://youtu.be/g4Ix0TcBJ-Q)

        - Cyrus-Beckのアルゴリズム: [link](CG/Basics/CyrusBeck.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/CyrusBeckSample.h) 
        [Movie](https://youtu.be/DpWlDtt9D2s)

        - 三角形の塗りつぶし: [link](CG/Basics/Rasterization_01.md)
        [Movie](https://youtu.be/uHUEoTq2w10)  
            - Triangle: [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/TriangleEdgeFunctionSample.h)  
            - 多角形: [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/PentagonEdgeFunctionSample.h)  

        - 塗りつぶし最適化: [link](CG/Basics/Rasterization_02.md) 
        [Movie](https://youtu.be/k8z1MI6KRX8?si=39G3iBMNGk362ud_) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/TriangleEdgeFunctionSample.h)

        - 3D座標変換: [link](CG/Basics/Trans.md) 
        [movie](https://youtu.be/Ut00Yn21Ohk)
            - 実際の実装: [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/VertexProcess.h)  
            - 基底の可視化: [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/BasisSample.h)
            - NDCのグラフ: [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/NDCPlot.h)

        - 法線カリング: [link](CG/Basics/BackFaceCulling.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/HiddenSurfaceRemovalNormal.h) 
        [Movie](https://youtu.be/ubP8RBPaGCg) 

        - ZSort法: [link](CG/Basics/ZSort.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/Renderer/App/RemovalFace/RemovalFaceZSort.cpp) 
        [Movie](https://youtu.be/XhdNgjRiu3k)

        - Depth Buffer法: [link](CG/Basics/DepthBuffer.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/Renderer/App/RemovalFace/RemovalFaceDepthBuffer.cpp) 
        [Movie](https://youtu.be/syPKq6gL8wQ)

        - Gourand Shading: [link](CG/Basics/GourandShading.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/Renderer/App/Shading/GourandShadingApp.cpp) 
        [Movie](https://youtu.be/3nEc-kAhi64)

        - Phong Shading: [link](CG/Basics/PhongShading.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/Renderer/App/Shading/PhongShadingApp.cpp) 
        [Movie](https://youtu.be/uW9xnKbCRAk)
        
        - パースペクティブコレクト: [link](CG/Basics/PerspectiveCorrect.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/tree/main/Renderer/App/UVTest/002) 
        [Movie](https://youtu.be/wFNU9X65dd8)

        - ガウシアンスプラッティング: [link](CG/Basics/GaussianSplatting.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/Renderer/App/GS/GSVertexApp.cpp) 
        [movie](https://youtu.be/GjpH0YqK9Fs)

    * フィルタ
        - べイヤーフィルタ: [link](CG/Filter/BayarFilter.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CV/BayarFilter.h) 
        [Movie](https://youtu.be/JyxDIZewrMI)

        - バイラテラルフィルタ: [link](CG/Filter/BilateralFilter.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CV/BilateralFilter.h) 
        [movie](https://youtu.be/WwVQfapRkXw)

        - GuidedFilter: [link](CG/Filter/GuidedFilter.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CV/GuidedFilter.h)

        - Fast Guided Filter: [link](CG/Filter/FastGuidedFilter.md) 
        [Impl]()

        - Kuwaharaフィルタ: [link](CG/Filter/KuwaharaFilter.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CV/KuwaharaFilter.h) 
        [movie](https://youtu.be/po2Lr4QWV3E)

        - 平均値フィルタ: [link](CG/Filter/MeanFilter.md) 
        [Impl](https://github.com/terraritto/DXLab/blob/main/Shader/PostProcess/CommonBlurPS.hlsl) 
        [movie](https://youtu.be/zm-NbJyQamg)

        - 1パスガウシアンフィルタ: [link](CG/Filter/OnePassGaussianFilter.md) 
        [Impl](https://github.com/terraritto/DXLab/blob/main/Shader/PostProcess/CommonBlurPS.hlsl) 
        [movie](https://youtu.be/zm-NbJyQamg)

        - SNNフィルタ: [link](CG/Filter/SNNFilter.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CV/SNNFilter.h) 
        [movie](https://youtu.be/39c-2kxq8YE)

        - ソーベルフィルタ: [link](CG/Filter/SobelFilter.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CV/SobelFilter.h) 
        [movie](https://youtu.be/rXzaPR2FDGY)
    
        - LoGフィルタ: [link](CG/Filter/LoGFilter.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CV/LoGFilter.h)

        - DoGフィルタ: [link](CG/Filter/DoGFilter.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CV/DoGFilter.h)

        - XDoGフィルタ: [link](CG/Filter/XDoGFilter.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CV/XDoGFilter.h)

        - Edge Tanget Flow:[link](CG/Filter/EdgeTangentFlow.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CV/ETF.h)

        - FDoG: [link](CG/Filter/FDoG.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CV/FDoG.h)

        - FXDoG: [link](CG/Filter/FXDoG.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CV/XFDoG.h)

    *  フラクタル
        - カントール集合1D: [link](CG/Fractal/Contor1D.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/Cantor1D.h) 

        - カントール集合2D: [link](CG/Fractal/Contor2D.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/Cantor2D.h) 
        
        - カントール集合3D: [link](CG/Fractal/Contor3D.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/Cantor3D.h) 

        - コッホ曲線: [link](CG/Fractal/KochCurve.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/KochCurve.h) 
        [movie](https://youtu.be/yY6GhZ8SMX4)

        - コッホ雪片: [link](CG/Fractal/KochSnowfrake.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/KochSnowflake.h) 
        [movie](https://youtu.be/yY6GhZ8SMX4)

        - シェルピンスキーのギャスケット: [link](CG/Fractal/SierpinskiGasket.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/Sierpinski.h)

        - メンガーのスポンジ: [link](CG/Fractal/MengerSponge.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/Menger.h)

        - マンデルブロ集合: [link](CG/Fractal/Mandelbrot.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/Mandelbrot.h)

        - ジュリア集合: [link](CG/Fractal/Julia.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/Julia.h)

        - バーニング・シップ: [link](CG/Fractal/BurningShip.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/BurningShip.h)

        - バーンズリーのシダ: [link](CG/Fractal/BernsleyFern.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/BernsleyFern.h)

        - ペアノ曲線: [link](CG/Fractal/PeanoCurve.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/PeanoCurve.h)

        - ヒルベルト曲線: [link](CG/Fractal/HilbertCurve.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/HilbertCurve.h)

        - 高木曲線: [link](CG/Fractal/TakagiCurve.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/TakagiCurve.h)

        - リアプノフ・フラクタル: [link](CG/Fractal/Lyapunov.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Fractal/lyapunov.h)
    
    * レイトレ交差判定
        - Plane: [link](CG/Intersection/Plane.md) 
        [Impl](https://github.com/terraritto/DXLab/blob/main/Shader/DXR/Intersection/chsPlane.hlsl) 
        [movie](https://youtu.be/lA3_zsVZJ-M)

        - Sphere: [link](CG/Intersection/Sphere.md) 
        [Impl](https://github.com/terraritto/DXLab/blob/main/Shader/DXR/Intersection/chsSphere.hlsl)
        [movie](https://youtu.be/5d0wgHcvQfA)

        - Quad: [link](CG/Intersection/Quad.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/QuadTrace.h) 
        [movie](https://youtu.be/aMzaBILTPk4)

        - Disk: [link](CG/Intersection/Disk.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/DiskTrace.h) 
        [movie](https://youtu.be/deryOZpNaec)

    * Procedural
        - チェッカーボード: [link](./CG/Procedural/CheckerBoard.md)
        [Impl](https://github.com/terraritto/RayTracerForSiv3D/blob/main/Render/Simple/RendererChecker.cpp)

    * 色
        - Brutonのアルゴリズム: [link](CG/Color/BrutonWavelength.md) 
        [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/Graph/BrutonWaveLength.h)

        - 三色説と分光感度グラフ: [link](CG/Color/SmithPokorny.md) 
        [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/Graph/SmithPokornyGraph.h)

        - 反対色説から段階説へ: [link](CG/Color/ColorOpponent.md) 
        [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/Graph/PrimaryColorToOpponentColor.h)

        - 分光視感効率について: [link](CG/Color/LuminousEfficiency.md) 
        [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/Graph/LuminousEffectivity.h)

        - 明所視と暗所視について: [link](CG/Color/PhotopicScotopic.md) 
        [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/Graph/PhotopicScotopic.h)

        - CIE1931のRGB値を描画してみる: [link](CG/Color/CIE1931RGB.md) 
        [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/CIE1931/CIE1931RGBGraph.h)

        - RGB空間について: [link](CG/Color/RGBColorSystem.md) 
        [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/CIE1931/RGBColorSystem.h)

        - XYZ表色系と色度図: [link](CG/Color/XYZColorSpace.md) 
            - Graph: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/CIE1931/CIE1931XYZGraph.h)
            - ColorSystem: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/CIE1931/XYZColorSystem.h)

        - CIE1964 XYZについて: [link](CG/Color/CIE1964XYZ.md) 
            - Graph: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/CIE1964/CIE1964XYZGraph.h)
            - ColorSystem: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/CIE1964/CIE1964ColorSystem.h)

        - CIE2006 LMSについて: [link](CG/Color/CIE2006LMS.md) 
        [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/CIE2006/CIE2006LMS.h)

        - CIE2015 XYZについて: [link](CG/Color/CIE2015XYZ.md) 
        [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/CIE2015/CIE2015XYZ.h)

        - 黒体への道 その1: シュテファン＝ボルツマンの法則: [link](CG/Color/StefanBoltzmann.md) 
        [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/BlackBody/StefanBoltzmannGraph.h)
        - 黒体への道 その2: キルヒホッフの法則(放射): [link](CG/Color/KirchhoffLaw.md)  
        - 黒体への道 その3: そしてプランクの法則へ: [link](CG/Color/RadianceLaw.md) 
        [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/BlackBody/RadiationLawGraph.h) 
        - 黒体への道 その4: 黒体軌跡で色を見る: [link](CG/Color/PlanckianLocus.md) 
            - 黒体軌跡: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/BlackBody/PlanckianLocus.h) 
            - 色温度表示: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/BlackBody/TemperatureColor.h)

        - UCS色度図準備編 ～MacAdam楕円の可視化と補間～: [link](CG/Color/MacAdam.md) 
        [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/UCS/MacAdamPlot.h)
        - UCS色度図 ~CIE1960とCIE1976によるUV空間~: [link](CG/Color/UCS1960_1976.md) 
            - UCS1960: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/UCS/CIE1960UCS.h)
            - UCS1976: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/UCS/CIE1976UCS.h)
        
        - CIE1931を近似する論文を読んだ: [link](CG/Color/Jcgt2013CMF.md) 
        [movie](https://youtu.be/gthENYHeKQc) 
            - Single Lobe CIE1931: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/JCGT/2013/CIE1931SingleLobe.h)
            - Single Lobe CIE1964: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/JCGT/2013/CIE1964SingleLobe.h)
            - Multi Lobe CIE1931: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/JCGT/2013/CIE1964SingleLobe.h)
        
        - CIE1931を近似する論文を読んだ Part.2: [link](CG/Color/Jcgt2025.md)
            - 欠点その1: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/JCGT/2025/WymanDisadvantage_01.h)
            - 欠点その2: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/JCGT/2025/WymanDisadvantage_02.h)
            - CIE1931 4Bell近似: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/JCGT/2025/CIE1931_4Bell.h)
            - CIE1931 5Bell近似: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/JCGT/2025/CIE1931_5Bell.h)
            - CIE2006のBell近似: [Impl](https://github.com/terraritto/ColorForSiv3D/blob/main/JCGT/2025/CIE2006_Bell.h)

    * Toon
        - MatCap: [link](CG/Toon/MatCap.md) 
        [Impl](https://github.com/terraritto/CGImplForDX12/tree/main/LitSphere)

        - RampTexture: [link](CG/Toon/RampTexture.md) 
        [Impl](https://github.com/terraritto/CGImplForDX12/tree/main/RampTexture)

        - XToon: [link](CG/Toon/XToon.md) 
        [Impl](https://github.com/terraritto/CGImplForDX12/tree/main/XToon)

        - StyleBlit: [link](CG/Toon/StyleBlit.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/tree/main/CG/StyleBlit)

    * Paper
        - Lumoを実装してみる: [link](CG/Paper/Lumo.md) 
        [Impl](https://github.com/terraritto/RecalculateNormalNPR/tree/main/Lumo)

        - Stylized depiction of images based on depth perceptionの実装をやってみた: [link](CG/Paper/StylizedDepiction.md) 
            - GradientReshaping: [Impl](https://github.com/terraritto/RecalculateNormalNPR/blob/main/StylizedDepiction/GradientReshapingFunction.h)
            - HalfTone: [Impl](https://github.com/terraritto/RecalculateNormalNPR/blob/main/StylizedDepiction/SDHalftoning.h)
            - MultiTone: [Impl](https://github.com/terraritto/RecalculateNormalNPR/blob/main/StylizedDepiction/SDMultiToning.h)
            - DynamicLine: [Impl](https://github.com/terraritto/RecalculateNormalNPR/blob/main/StylizedDepiction/SDDynamicLine.h)
            - NormalReconstruct: [Impl](https://github.com/terraritto/RecalculateNormalNPR/blob/main/StylizedDepiction/SDNormalReconstruct.h)

    * Mesh Shader Series
        - 001 ポリゴン表示: [link](CG/MeshShaderSeries/001_Intro.md) 
        [Impl](https://github.com/terraritto/MeshShaderPractice/tree/main/Sample_001) 
        [movie](https://youtu.be/fhdpNOXFf3I)

        - 002 モデル描画準備: [link](CG/MeshShaderSeries/002_DrawMesh.md)   

        - 003 Meshletによる描画 API編: [link](CG/MeshShaderSeries/003_SimpleMeshlet.md) [movie](https://youtu.be/9i3mjXuW_NU)  
            DirectX Mesh/MeshOptimizer利用の実装: [Impl](https://github.com/terraritto/MeshShaderPractice/blob/main/Base/Graphics/Resource/ResourceModel.cpp)  

        - 004 Meshletによる描画 Greedy編: [link](CG/MeshShaderSeries/004_MeshletGreedy.md) 
        [Impl](https://github.com/terraritto/MeshShaderPractice/blob/main/Base/Graphics/Resource/ResourceModel.cpp) 
        [movie](https://youtu.be/b8cRv2MZgI0)

        - 005 Mesh ShaderでMeshletによる描画 Bounding Sphere編: [link](CG/MeshShaderSeries/005_MeshletBoundingSphere.md) 
        [Impl](https://github.com/terraritto/MeshShaderPractice/blob/main/Base/Graphics/Resource/ResourceModel.cpp) 

        - 006 Instancingで沢山出してみよう！ ～ ASを添えて ～: [link](CG/MeshShaderSeries/006_Instancing.md) 
        [Impl](https://github.com/terraritto/MeshShaderPractice/tree/main/Sample_003)
        - 006 Appendix 01 ImGuiの初期化の書き方が変わってた件: [link](CG/MeshShaderSeries/Appendix_006_01_Imgui.md)  
        - 006 Appendix 02 PIPELINE_STATISTICSについて: [link](CG/MeshShaderSeries/Appendix_006_02_Statistics.md)  
        
        - 007 Mesh Shaderによるカリング ～ Meshlet編1 FrustumCulling ～: [link](CG/MeshShaderSeries/007_MeshletCulling.md) 
        [Impl](https://github.com/terraritto/MeshShaderPractice/tree/main/Sample_004)

        - 008 Mesh Shaderによるカリング ～ Meshlet編2 Normal Cone Culling ～: [link](CG/MeshShaderSeries/008_CullingNormalCone.md) 
        [Impl](https://github.com/terraritto/MeshShaderPractice/tree/main/Sample_005)

        - 009 Mesh Shaderによるカリング ～ Meshlet編3 Contribution Culling ～:
        [link](CG/MeshShaderSeries/009_ContributionCulling.md) 
        [Impl](https://github.com/terraritto/MeshShaderPractice/tree/main/Sample_006)

        - 010 Mesh Shaderによるカリング ～ ポリゴン編1 背面カリングとゼロ面積カリング ～: [link](CG/MeshShaderSeries/010_BackFaceZeroAreaCull.md) 
        [Impl](https://github.com/terraritto/MeshShaderPractice/tree/main/Sample_008)  

        - 011 Mesh Shaderによるカリング ～ ポリゴン編2 フラスタムカリング ～: [link](CG/MeshShaderSeries/011_MSFrustumCulling.md) 
        [Impl](https://github.com/terraritto/MeshShaderPractice/tree/main/Sample_009)

* CV
    * Interpolation
        - NearestNeighbor法: [link](CV/Interpolate/NearestNeighbor.md) 
        [Impl](https://github.com/terraritto/ImageInterpolateForSiv3D/blob/main/NearestNeighbor.h)
        - バイリニア補間: [link](CV/Interpolate/BilinearInterpolation.md) 
        [Impl](https://github.com/terraritto/ImageInterpolateForSiv3D/blob/main/Bilinear.h)
        - バイキュービック補間: [link](CV/Interpolate/BiCubicInterpolation.md)
            - Sincとの比較: [Impl](https://github.com/terraritto/ImageInterpolateForSiv3D/blob/main/SincComparison.h) 
            - 実際の補間: [Impl](https://github.com/terraritto/ImageInterpolateForSiv3D/blob/main/BiCubic.h)
        - Lanczos補間: [link](CV/Interpolate/LanczosInterpolation.md)
            - Lanczos窓: [link](https://github.com/terraritto/ImageInterpolateForSiv3D/blob/main/LanczosWindow.h)
            - 実際の補間: [link](https://github.com/terraritto/ImageInterpolateForSiv3D/blob/main/Lanczos.h)

* Math
    * Pi
        - ウォリスの公式: [link](Math/Pi/WallisProduct.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/Numerical/WallisSample.h)

        - グレゴリー級数とシャープの方法: [link](Math/Pi/GregorySharp.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/Numerical/GregorySharpSample.h)  

    * 数値積分
        - 台形則: [link](Math/NumInt/TrapezoidalRule.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/Numerical/Integral/TrapezoidalRule.h)
        - 中点則: [link](Math/NumInt/MidPointRule.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/Numerical/Integral/MidPointRule.h)
        - シンプソン則: [link](Math/NumInt/SimpsonRule.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/Numerical/Integral/SimpsonsRule.h)

    * 素数
        - エラトステネスの篩: [link](Math/Prime/EratosthenesSieve.md) 
        [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/Numerical/Prime/EratosthenesSieve.h)

    * 認証
        - Luhnアルゴリズム: [link](Math/Certification/Luhn.md) 
        [Impl](https://github.com/terraritto/CertificationTest/blob/main/Luhn.h)

* PseudoRand
    - 線形合同法: [link](PseudoRand/LCG.md)  
        - RANDU: [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Pseudo/RANDUSample.h)
        - MINSTD: [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Pseudo/LehmerRandomSample.h)
        - LCG: [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/CG/Pseudo/LCGSample.h)

* Algorithm
    * Shuffle
        - フィッシャー–イェーツのシャッフル: [link](Algorithm/Shuffle/FisherYates.md) 
        [Impl](https://github.com/terraritto/ShuffleAlgo/blob/main/FisherYates.h)

        - サットロのアルゴリズム: [link](Algorithm/Shuffle/Sattolo.md) 
        [Impl](https://github.com/terraritto/ShuffleAlgo/blob/main/Sattolo.h)

    * Sort
        - バブルソート: [link](Algorithm/Sort/BubbleSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/BubbleSort.h)
        - コムソート: [link](Algorithm/Sort/CombSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/CombSort.h)
        - ノームソート: [link](Algorithm/Sort/GnomSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/GnomeSort.h)
        - 挿入ソート: [link](Algorithm/Sort/InsertionSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/InsertionSort.h)
        - 選択ソート: [link](Algorithm/Sort/SelectionSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/SelectionSort.h)
        - シェーカーソート: [link](Algorithm/Sort/ShakerSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/ShakerSort.h)
        - 二分木ソート: [link](Algorithm/Sort/BinaryTreeSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/BinaryTreeSort.h)
        - ヒープソート: [link](Algorithm/Sort/HeapSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/HeapSort.h)
        - 図書館ソート: [link](Algorithm/Sort/LibrarySort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/LibrarySort.h)
        - マージソート: [link](Algorithm/Sort/MergeSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/MergeSort.h)
        - シェルソート: [link](Algorithm/Sort/ShellSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/ShellSort.h)
        - イントロソート: [link](Algorithm/Sort/IntroSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/IntroSort.h)
        - パティエンスソート: [link](Algorithm/Sort/PatienceSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/PatienceSort.h)
        - ストランドソート: [link](Algorithm/Sort/StrandSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/StrandSort.h)
        - クイックソート: [link](Algorithm/Sort/QuickSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/QuickSort.h)
        - 奇偶転置ソート: [link](Algorithm/Sort/OddEvenSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/OddEvenSort.h)
        - 鳩の巣ソート: [link](Algorithm/Sort/PigeonholeSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/PigeonholeSort.h)
        - シェアソート: [link](Algorithm/Sort/ShearSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/ShearSort.h)
        - バケットソート: [link](Algorithm/Sort/BucketSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/BucketSort.h)
        - 分布数え上げソート: [link](Algorithm/Sort/DistCountSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/DistributionCountingSort.h)
        - 基数ソート: [link](Algorithm/Sort/RadixSort.md) 
        [Impl](https://github.com/terraritto/SortForSiv3D/blob/main/RadixSort.h)

* ODS
    * 2章
        - Array: [link](ODS/Ex02/001_Array.md) 
        [Impl](https://github.com/terraritto/DataStructurePractice/blob/main/Ex_02/TArray.h) 

        - ArrayStack: [link](ODS/Ex02/002_ArrayStack.md) 
        [Impl](https://github.com/terraritto/DataStructurePractice/blob/main/Ex_02/ArrayStack.h) 

        - FastArrayStack: [link](ODS/Ex02/003_FastArrayStack.md) 
        [Impl](https://github.com/terraritto/DataStructurePractice/blob/main/Ex_02/FastArrayStack.h) 

        - ArrayQueue: [link](ODS/Ex02/004_ArrayQueue.md) 
        [Impl](https://github.com/terraritto/DataStructurePractice/blob/main/Ex_02/ArrayQueue.h) 

        - ArrayDeque: [link](ODS/Ex02/005_ArrayDeque.md) 
        [Impl](https://github.com/terraritto/DataStructurePractice/blob/main/Ex_02/ArrayDeque.h) 

        - DualArrayDeque: [link](ODS/Ex02/006_DualArrayDeque.md) 
        [Impl](https://github.com/terraritto/DataStructurePractice/blob/main/Ex_02/DualArrayDeque.h) 

        - RootishArrayStack: [link](ODS/Ex02/007_RootishArrayStack.md) 
        [Impl](https://github.com/terraritto/DataStructurePractice/blob/main/Ex_02/RootishArrayStack.h) 

    * 3章
        - SLList: [link](ODS/Ex03/001_SLList.md) 
        [Impl](https://github.com/terraritto/DataStructurePractice/blob/main/Ex_03/SLList.h)

        - DLList: [link](ODS/Ex03/002_DLList.md) 
        [Impl](https://github.com/terraritto/DataStructurePractice/blob/main/Ex_03/DLList.h)

        - BDeque: [link](ODS/Ex03/003_BDeque.md) 
        [Impl](https://github.com/terraritto/DataStructurePractice/blob/main/Ex_03/BDeque.h) 

        - SEList: [link](ODS/Ex03/004_SEList.md) 
        [Impl](https://github.com/terraritto/DataStructurePractice/blob/main/Ex_03/SEList.h) 

        - XORList: [link](ODS/Ex03/005_XorList.md) 
        [Impl](https://github.com/terraritto/DataStructurePractice/blob/main/Ex_03/XORList.h)

* Sutton Reinforcement Learning
    * 2章
        - Bundit Greedy: [link](RL/Sutton/Ex02/BunditGreedy.md) 
        [impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_02/BanditGreedy.h) 
        [movie](https://youtu.be/NuEzgazAwPY)

        - Bundit Epsilon Greedy: [link](RL/Sutton/Ex02/BunditEpsilonGreedy.md) 
        [impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_02/BunditEpsilonGreedy.h) 
        [movie](https://youtu.be/KZ6SZULXBxM)

        - Optimistic Initial: [link](RL/Sutton/Ex02/OptimisticInitial.md) 
        [impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_02/OptimisticInitial.h) 
        [movie](https://youtu.be/toW90NjTVsQ)

        - UCB: [link](RL/Sutton/Ex02/UCB.md) 
        [impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_02/UCB.h) 
        [movie](https://youtu.be/unzkWQ8fZo8)

        - Gradient Baseline: [link](RL/Sutton/Ex02/GradientBaseline.md) 
        [impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_02/GradientBaseline.h) 
        [movie](https://youtu.be/BvYcs_WCL9c)
    
    * 3章
        - Bellman Equation: [link](RL/Sutton/Ex03/BellmanEquation.md) 
        [impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_03/GridWorld.h) 
        [movie](https://youtu.be/5HTBPTLxkCQ)

        - Bellman Optimality Equation: [link](RL/Sutton/Ex03/BellmanOptimalityEquation.md) 
        [Impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_03/GridWorldNext.h) 
        [movie](https://youtu.be/FvRFekLwlz4)   

    * 4章
        - Policy Evaluation: [link](RL/Sutton/Ex04/PolicyEvaluation.md) 
        [Impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_04/04_01_GridWorld.h) 

        - Jacks Car Rental Problem: [link](RL/Sutton/Ex04/JacksCarRentalProblem.md) 
        [Impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_04/04_02_JacksCarRental.h) 

        - Gamblers Problem: [link](RL/Sutton/Ex04/GamblerProblem.md) 
        [Impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_04/04_03_GamblersProblem.h)

    * 5章
        - first-visit MC: [link](RL/Sutton/Ex05/FirstVisitMC.md) 
        [Impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_05/05_01_MCOnPolicy.h)

        - モンテカルロES: [link](RL/Sutton/Ex05/MCES.md) 
        [Impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_05/05_02_MCES.h)

        - 方策オフ型学習: [link](RL/Sutton/Ex05/OffPolicy.md) 
        [Impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_05/05_03_MCOffPolicy.h)

        - 無限の分散: [link](RL/Sutton/Ex05/InfinityVariance.md) 
        [Impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_05/05_04_InfiniteVariance.h)
    
    * 6章
        - TD学習とランダムウォーク: [link](RL/Sutton/Ex06/RandomWalk.md) 
        [Impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_06/RandomWalkState.h)

        - TD学習とランダムウォークのバッチ更新: [link](RL/Sutton/Ex06/RandomWalkBatch.md) 
        [Impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_06/RandomWalkBatch.h)

        - SARSA法と風の吹くグリッドワールド: [link](RL/Sutton/Ex06/SARSA.md)
        [Impl](https://github.com/terraritto/SuttonRLForSiv3D/blob/main/Exp_06/WindyGridWorldSARSA.h)

* DLFS
    * 2章
        - AND Gate: [link](DLFS/02/AndGate.md) 
        [Impl](https://github.com/terraritto/DLFS/blob/main/Ex_02/AndGate.cpp)

        - NAND Gate: [link](DLFS/02/NandGate.md) 
        [Impl](https://github.com/terraritto/DLFS/blob/main/Ex_02/NandGate.cpp)

        - OR Gate: [link](DLFS/02/OrGate.md) 
        [Impl](https://github.com/terraritto/DLFS/blob/main/Ex_02/OrGate.cpp)

        - XOR Gate: [link](DLFS/02/XorGate.md) 
        [Impl](https://github.com/terraritto/DLFS/blob/main/Ex_02/XorGate.cpp)

    * 3章
        - Step関数: [link](DLFS/03/StepFunction.md) 
        [Impl](https://github.com/terraritto/DLFS/blob/main/Ex_03/StepFunction.cpp)

        - Sigmoid関数: [link](DLFS/03/SigmoidFunction.md) 
        [Impl](https://github.com/terraritto/DLFS/blob/main/Ex_03/Sigmoid.cpp)

        - ReLU関数: [link](DLFS/03/ReLUFunction.md) 
        [Impl](https://github.com/terraritto/DLFS/blob/main/Ex_03/ReLU.cpp)

        - MNISTを試しに描画する: [link](DLFS/03/DrawMNIST.md) 
        [Impl](https://github.com/terraritto/DLFS/blob/main/Ex_03/TestMNIST.cpp)

        - 学習済みのデータを読み込んでMNISTを推論してみる: [link](DLFS/03/CalcMNIST.md) 
            - 実装: [Impl](https://github.com/terraritto/DLFS/blob/main/Ex_03/NeuralMNIST.cpp)
            - Python変換コード: [Impl](https://github.com/terraritto/DLFS/blob/main/Ex_03/convert.py)

        - BatchでまとめてMNISTを推論する: [link](DLFS/03/BatchMNIST.md) 
        [Impl](https://github.com/terraritto/DLFS/blob/main/Ex_03/NeuralMNISTBatch.cpp)

* Electronics
    * FPGA
        - Tang Nano 9K Lチカ: [link](Electronics/FPGA/TangNano_LBlink.md) 
        [Impl](https://github.com/terraritto/TangNano9kPractice/tree/main/Led_Blink/)

        - TangNano9kでシンプルなCPUを作ってみる その1: Lチカ: [link](Electronics/FPGA/TangNano_SimpleCpu_01.md) 
        [Impl](https://github.com/terraritto/TangNano9kPractice/tree/main/SimpleCpu/01_LBlink/src)

        - TangNano9kでシンプルなCPUを作ってみる その2: 1bit CPU: [link](Electronics/FPGA/TangNano_SimpleCpu_02.md) 
        [Impl](https://github.com/terraritto/TangNano9kPractice/tree/main/SimpleCpu/02_1BitCpu/src)

        - TangNano9kでシンプルなCPUを作ってみる その3: TD4: [link](Electronics/FPGA/TangNano_SimpleCpu_03.md) 
        [Impl](https://github.com/terraritto/TangNano9kPractice/tree/main/SimpleCpu/03_TD4)

        - TangNano9kでシンプルなCPUを作ってみる その4: 使いやすいように拡張: [link](Electronics/FPGA/TangNano_SimpleCpu_04.md) 
        [Impl](https://github.com/terraritto/TangNano9kPractice/tree/main/SimpleCpu/04_Edit)

* TIPS
    - 同名ファイルの出力におけるObj衝突の解消: [link](TIPS/Obj_dump.md)
    
    - DefaultTextureを作るためのツール: [link](TIPS/DefaultTexture.md) 
    [Impl](https://github.com/terraritto/Siv3DImplementZoo/blob/main/Zoo/DefaultTextureCreator.h)

    - 魔法少女ノ魔女裁判 Switch2のフェードを再現してみる: [link](TIPS/MagicalTrialFade.md) 
    [Impl](https://github.com/terraritto/Siv3DImplementZoo/tree/main/Zoo/MagicalTrial)

* リンクだけ
    - OS Series: [Impl](https://github.com/terraritto/OSProject)
    - PRML: [Impl](https://github.com/terraritto/Siv3DImplementZoo/tree/main/PRML)
    - GameProgrammingC++ Series: [Impl](https://github.com/terraritto/Siv3DImplementZoo/tree/main/GameProgrammingC%2B%2B)