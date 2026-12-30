# チェッカーボード  
レイトレでTextureはないけどなんかそれっぽいものを描画したい...  
そんな際によく使われるのがチェッカーボードである.  
シンプルな計算でそれっぽい模様が出せるのが良い.  
今回は簡単にこのチェッカーボードをまとめておこうと思う.  

実装の参考にしたのは、みんな大好きWeekend Series[^1].  
そういえば遥か昔に読んで全部実装した本[^2]があった、自分のバイブル.  
そこでもチェッカーボードやってたので、ふとコードを見てみたら全く同じだった[^3].  
更に更にここまで来たらとPBRTもチェック.  
4th Editionにはないっぽいけど、3rd Editionには載っており、こちらも式は同じ[^4].  
うん、意外と実装は揃ってるもんだね.もう少しばらつきがあるもんかと思ったので意外.  

ということでやることだけど、まず最初に  

* チェッカーボードのサイズを決めるためのsize
* チェッカーボード用の2色

を定義する.  

```c++
double m_invScale;
std::shared_ptr<ITexture> m_even, m_odd;
```

これに対してやることはシンプル.  
Floorで位置$`x,y,z`$に対して、整数値を取り足し合わせる.  
これが偶数か奇数かで色を決める.これだけだ.  

```c++
	auto xInteger = static_cast<int>(Floor(m_invScale * p.x));
	auto yInteger = static_cast<int>(Floor(m_invScale * p.y));
	auto zInteger = static_cast<int>(Floor(m_invScale * p.z));

	bool isEven = (xInteger + yInteger + zInteger) % 2 == 0;
	return isEven ? m_even->GetValue(uv, p) : m_odd->GetValue(uv, p);
```

uvとpを渡してるのは今回は気にしなくていい、この2つがなんだろうと同じ色を返す処理となってる.  
さて,Floor演算をすることで中途半端な小数値がなくなるため、ぱきっとした見た目の変化になる.  
2次元で考えると分かりやすいかもしれない.  

![CheckerBoard_01](Image/CheckerBoard_01.webp)  

Floorが切り捨てなため、こんな感じでバッサリと切り捨てると、格子点を境目に色が変わるようになる.  
これが上手く分かれるのの正体だ.  

これを実装したのが以下.  

![CheckerBoard_02](Image/CheckerBoard_02.webp)  

コーネルボックスの余計なものを取り除いた状態で地面に配置してみた.  
どうだろう、それっぽくない？  

[^1]: [4.2 Solid Textures: A Checker Texture](https://raytracing.github.io/books/RayTracingTheNextWeek.html#texturemapping/solidtextures:acheckertexture)  
[^2]: [Ray Tracing from the Ground Up](https://www.oreilly.com/library/view/ray-tracing-from/9781498774703/)  
[^3]: [Checker3D](https://github.com/terraritto/RayTracing/blob/master/RayTracing/MyTracer/Texture/Checker3D.cpp)  
[^4]: [10.5.3 Solid Checkerboard](https://pbr-book.org/3ed-2018/Texture/Solid_and_Procedural_Texturing)  