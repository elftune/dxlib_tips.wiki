# DxLib Tips

ＤＸライブラリ (以下、DxLib) でプログラミングする際、公式マニュアルだけではわかりにくい（非公開関数を使用するケースが多い）点がしばしばある。よく忘れるのでメモ。  

***

## DxLib について
[ＤＸライブラリ置き場　ＨＯＭＥ](https://dxlib.xsrv.jp/index.html)  
DxLibのライセンスは[こちら](https://dxlib.xsrv.jp/dxlicense.html)  
- わりとサーバー移転が行われるので注意

***

## 非同期読み込みの注意点

ゲームを進行させながらバックグラウンドで絵や音を読み込む処理をするために  
DxLibには非同期処理があるが、以下のコードは失敗する（いつまでもロードが終わらない）。

```
SetUseASyncLoadFlag(TRUE);
nHandle = MV1LoadModel("Chara.mv1");
while (CheckHandleASyncLoad(nHandle) != FALSE)
{
	WaitTimer(1);
}
```

非同期処理はメインスレッド側の `ProcessMessage()` で行われるため、上のようにちょっとループで読みたい、という場合にはループ内に書いておく必要あり。「メインスレッド側の」がポイントで、スレッド内で `ProcessMessage()` を普通に呼んでも進行しないので注意。  

ちなみに、DxLibではマルチスレッドでのプログラミングは推奨されない。作者さん曰く「保証できない」とのこと。実際、特にグラフィック（画像、動画、3Dモデル) をスレッド中に読もうとすると描画スレッドでデッドロックして落ちる。  

***

## アニメーション中のシェイプの状態

アニメーション情報 (.vmd) 付きのMV1ファイルでシェイプ (PmxEditorで言うモーフ) を動かしている時、例えば現在まばたきがどのくらい (0.0～1.0) の数値かを知りたいことがある。特に口 (くち) のシェイプの場合、すでに口パクをしている時に同じカテゴリのシェイプを動かすと、非常に見苦しい表情になって破綻する。しかし、なぜかDxLibではアニメーションによるシェイプの数値を知る方法が無い。  
`MV1GetShapeRate` という関数は `MV1SetShapeRate` でセットした数値を知るための物なので、何もセットしていなければ 0.0 しか返さない。  

まばたきをしている最中にダメージをくらって ＞＜ のシェイプにしたい場合、隠し関数である `MV1SetAttachAnimUseShapeFlag` で FALSE を指定し、VMDアニメーションによる動きを止め、全てのシェイプを 0.0 にし、必要なシェイプを `MV1SetShapeRate` で動かす。注意が必要なのは、`MV1SetAttachAnimUseShapeFlag` は全てのシェイプに影響があること。目だけ独自に動かしたい、あとはアニメーション情報で動いて、ということはできない。  

(2019/02/15 追記)  
待望の関数が追加された。

```
// 指定シェイプの有効率を設定する
int MV1SetShapeRate( int MHandle, int ShapeIndex, float Rate, int Type = DX_MV1_SHAPERATE_ADD ) ;

第四の引数 Type に指定できる値は以下の二種類で、DX_MV1_SHAPERATE_ADD がこれまでのバージョンの動作と同じになる。

	// 元の値に加算
	#define DX_MV1_SHAPERATE_ADD		(0)

	// 元の値に上書き
	#define DX_MV1_SHAPERATE_OVERWRITE	(1)

// 指定シェイプの有効率を取得する( 戻り値  0.0f:0% ～ 1.0f:100% )
	float MV1GetShapeApplyRate( int MHandle, int ShapeIndex ) ;

MV1SetShapeRate で指定した値がそのまま戻り値となる MV1GetShapeRate と異なり、アニメーションのシェイプ情報なども
加味した値が戻り値となる。
第４引数に DX_MV1_SHAPERATE_OVERWRITE を指定した場合はずっとその数値のままになるので、初期状態に戻したい場合は
第４引数を DX_MV1_SHAPERATE_ADD に、第３引数 0.0f にして MV1SetShapeRate を呼ぶ。
```

***

## VRM(.vrm)をPMX(.pmx)に変換してMMDやDxLibで使う

VRoid Studio v0.5.0での説明。VRoid StudioやUnity用パッケージが頻繁にアップデートされるので仕様がころころ変わり、その結果もころころ変わる。すぐに陳腐化するとは思うが、まぁ念のため。  

VRoid StudioからVRoid.vrmでエクスポート  
↓  
UnityにUniVRMとVRMtoPMXExporterのpackageを読み込ませる  
↓  
UnityにVRoid.vrmを読み込ませる  
↓  
できたVRoid.prefabをHierarchyにDnDする  
↓  
PMXExporterにあるPMXExporter.csをDnDしたprefabにDnDする  
↓  
HierarchyでVRoidをクリックして選択状態にする  
↓  
Inspectorの下の方にPMX Exporter (script)ができている  
↓  
小さい歯車をクリックして表示される項目の一番下にExportがあるのでVRoid.pmxで書き出す  
↓  
VRoid.TexturesフォルダをVRoid.pmxのあるフォルダにコピーし、texフォルダにリネームする  
↓  
PmxEditorでVRoid.pmxを開く  
↓  
材質のうえのへんにある 3000_VRM+MToon(5)～5000_VRM+MToon(7)を選択して底ボタンをクリックして表示順位を下げる（こうしないと目の周りの半透明描画がダサい）  
↓  
ここまでで、MMDでまぁそれなりに表示できるPMXができた。しかし、DxLibで読み込んでも、足がぐにゃーんとなってまともに表示できない。  
↓  
PmxViewの方でCtrl-Aをして全ての頂点を選択  
↓  
プラグインでウェイトを全て書き出し(ウェイト.txt)  
↓  
ウェイト.txtを以下のように編集 ([ここ](https://github.com/elftune/dxlib_tips)に置いである 秀丸エディタ用マクロの Replace.MAC を使うとよいだろう)  
- J_Adj_R_LowerLegとJ_Sec_R_LowerLegを右ひざに置換  
- J_Adj_R_UpperLegを右足に置換  
- 左も同様に置換  
↓  
全てのウェイトを初期化（※しなくてもいいかもだが）  
↓  
プラグインでウェイトを上書き  
  
VRoidから出力すると一般的なPMXモデルとサイズが異なる場合が多いので、PmxEditorで調整すること。これで、DxLibでも足は正常に表示できるPMXができた。あとは以下の修正を行う。  
  
- 髪の毛などの色が違う ⇒ 書き出し時にEx Texutureとかなんかチェックを入れれば良いらしいな。  
- 陰影が無い ⇒ PmxEditorで適当なtoonXX.bmpを使用する。  
- 髪の毛がだらーんと垂れたり暴れる ⇒ 髪の剛体とJointをいったん全削除する。髪のボーン名が判別不明なので前髪1とかに置き換える。まぁ各部分の根本だけでよいだろう。で、選択ボーン ⇒ 基礎剛体/連結Jointの作成 でひたすら剛体とJointの組みあわせを作る。剛体は物理＋ボーンにしておく。できた（正確には作りかけの）Jointを 部位A --> 頭 ---> 部位A　の構成になるようにひたすら作る。これで、少しはましな挙動にはなる・・・のだが希望する動きではないのでいろいろいじろう。  
- モデルによっては腕やスカートの透明テクスチャが適切に処理されない ⇒ VRoid StudioのデフォルトモデルのうちVitaはスカートや腕の周りに透明ピクセルのあるテクスチャが使用されているが、DxLibはデフォルトでは普通に描画してしまう。このため「色は何もないが向こうが見えない」ような変な状態になる。Zバッファに描画されるため、その奥に描けないという問題が起きる。ということで該当する材質MToon(11)の2つについて、PmxEditorでエッジを無効にしてアルファを0にする。んで、描画側では `MV1SetMaterialDrawAlphaTest(nHandle, 材質番号, TRUE, DX_CMP_GREATEREQUAL, 16とか適当 )` により材質によって描き分ける。`MV1SetMaterialDrawAlphaTestAll` で全材質に設定してもまぁいいのだが、やはり負荷を下げるため必要に応じて使い分けるのがよいだろう。[bP](https://dxlib.xsrv.jp/cgi/patio/read.cgi?no=242)ではモデルごとに材質（と閾値になるアルファ値）を指定できるようにしてある。  

ちなみに DxLib Model Viewer での読み込みオプションは、  
- 法線再計算 をON  
- PMD/PMX読み込み時の物理演算のFPS を120  
にしておくこと。    

***

## DxLibのソースファイル自体を含めてビルドする

今回は3.19d正式版と2018/10/12時点のTemp版を使用した例。  
構築するフォルダを用意する。今回は　E:\DX3　を使用。開発環境はVisual Studio 2017、Windows 10 x64 Pro。  

[ここ](http://dxlib.o.oo7.jp/dxdload.html) から正式版をダウンロード (VC++用 3.19 (186MB) DxLib_VC3_19d.zip)  
ページの一番下【改造希望の方へ】の　DxLibMake3_19d.zip 4.68MB　もダウンロード。DX3フォルダに展開する。  
E:\DX3\DxLib_VC  
E:\DX3\DxLibMake  

Temp版をダウンロードする。今回は関係ないが、DxLib Model Viewerも機能が最近追加されたのでGETしておく。  
- [これ](http://dxlib.o.oo7.jp/temp/DxLibVCTest.zip)
- [これ](http://dxlib.o.oo7.jp/temp/DxLibMakeTest.zip)
- [これ](http://dxlib.o.oo7.jp/temp/DxLibModelViewerTest.zip)

DxLibVCTest.zipとDxLibMakeTest.zipもDX3フォルダの下に展開する。  
E:\DX3\DxLibMakeTest の中身全部を E:\DX3\DxLibMake に上書きする。    
E:\DX3\DxLibVCTest の中身全部を E:\DX3\DxLib_VC\プロジェクトに追加すべきファイル_VC用 に上書きする。  
DxLibVCTest と DxLibMakeTest フォルダは削除する。  

E:\DX3\DxLibMake にある DxLibMake.sln を起動（他にも.sln があるので間違えないように）  
.sln のバージョンやツールセットをアップグレードせよと表示されるので OK を押す。  

F7 を押してビルド。少し時間はかかるが成功する。  
E:\DX3\DxLibMake\Debug に DxLib_d.lib ができた。  
…が、LIBを作るのではなく実行ファイルを作るのが目的なので、ここからが本番。  

ソリューションエクスプローラーから 追加 ⇒ 新しい項目 ⇒ C++ファイル(.cpp)　でプログラム用のファイルを用意。  
ファイル名はとりま Main.cpp にする（なんでもいい）。追加ボタンを押すとまっさらなファイルができるので  

```C++:
#include "DxLib.h"

int WINAPI WinMain(HINSTANCE, HINSTANCE, LPSTR, int) {
	DxLib::ChangeWindowMode(TRUE);
	DxLib::DxLib_Init();
	DxLib::SetDrawScreen(DX_SCREEN_BACK);
	unsigned int i = 0;
	while (!DxLib::ScreenFlip() && !DxLib::ProcessMessage() && !DxLib::ClearDrawScreen()) {
		DxLib::DrawFormatString(0, 0, DxLib::GetColor(255,255,255), TEXT("カウント＝%d"), i++);
	}
	return DxLib::DxLib_End();
}
```

と適当に書く。  
ファイル ⇒ 名前を付けて保存で 上書き保存ボタンの右の ▼ をクリックし、エンコード付きで保存 ⇒ Unicode (UTF-8 シグネチャ付き) - コードページ 65001 で保存する。  
プロジェクト ⇒ DxLibMake のプロパティから、構成マネージャー ⇒ アクティブソリューションプラットフォームを、  
Win32から 新規作成 に変更し、ARM⇒x64 に変更する。（以降、x64 Debug のみで説明）  

残りのプロパティも設定する。

|項目         |値                      |
|:------------|:------------------------|
|構成の種類|スタティックライブラリ (.lib)⇒アプリケーション(.exe)|
|文字セット|マルチバイト文字セットを使用する⇒Unicode 文字セットを使用する<br>ここで適用ボタンを一回押しておく（※押さないと リンカー の項目が出ない）|
|C/C++ ⇒ プリプロセッサ|WIN32;_DEBUG;_LIB;%(PreprocessorDefinitions) ⇒ _WIN64;WIN32;_DEBUG;_WINDOWS;%(PreprocessorDefinitions)|
|リンカー ⇒ 全般 ⇒ 追加のライブラリ ディレクトリ|E:\DX3\DxLib_VC\プロジェクトに追加すべきファイル_VC用　を追加|

F7を押してビルドする。しばらく待つと、リンクエラーが1665個発生。  
ソリューションエクスプローラーで 追加 ⇒ 既存の項目　から  
E:\DX3\DxLibMake　にある DxMemImgDrawFunction0.cpp ～ DxMemImgDrawFunction3.cpp の4つと、DxUseCLib.cpp、DxUseCLibOgg.cpp、DxUseCLibPhysics.cpp の3つを追加。  

ビルドするとエラーが3つに減ったというか「ファイルがないよ」ということでコンパイルが異常終了している。これから、Vorbisなど外部ライブラリをGETすることになる。  

忘れないうちに、ソリューションエクスプローラーで 追加 ⇒ 既存の項目　から  
E:\DX3\DxLibMake\Windows　にある DxUseCLibOggD3D9.cpp、DxUseCLibOggD3D11.cpp、DxUseCLibOggWin.cpp、DxUseCStrmBaseFilter.cpp　も追加しておく。  

いったんVisual Studio は終了。ファイルをGETしていく。  

E:\DX3\DxLibMake に「DxUseCLib スタティックリンクライブラリについて.txt」というファイルがあり、そこにURL等は書いてあるので、ここでは補足的なことだけ書く。  

|ファイル                                          |バージョンとかファイル名とか|
|:------------------------------------------------|:-------------------|
|Bullet Physics|後述の理由により、Ver.2.75一択。しかし https://pybullet.org/wordpress/ を見ても 2.8系しかない。  
検索すると https://code.google.com/archive/p/bullet/downloads?page=3 にあった。bullet-2.75.zip をGET|
|libpng|1.6.35 (lpng1635.zip)|
|zlib|1.2.11 (zlib1211.zip)|
|libjpeg|9c (jpegsr9c.zip)|
|libtiff|4.09 (tiff-4.0.9.zip)|
|libopus|1.2.1 (opus-1.2.1.tar.gz)|
|opusfile|0.11 (opusfile-0.11.tar.gz)|

「DxUseCLib スタティックリンクライブラリについて.txt」は古いので、Opus Codec について書かれていないので注意。  
上記の表のラスト2つがそれ。https://opus-codec.org/downloads/ からGET。  

E:\DX3\EXT_LIB フォルダを作り、とりあえずファイルをここに置く。.tar.gz は .tar に展開。  

bullet-2.75.zip  
jpegsr9c.zip  
lpng1635.zip  
opus-1.2.1.tar  
opusfile-0.11.tar  
tiff-4.0.9.zip  
zlib1211.zip  

が集まったので、それぞれフォルダに展開する。
E:\DX3\EXT_LIB\bullet-2.75  
E:\DX3\EXT_LIB\jpeg-9c  
E:\DX3\EXT_LIB\lpng1635  
E:\DX3\EXT_LIB\opus-1.2.1  
E:\DX3\EXT_LIB\opusfile-0.11  
E:\DX3\EXT_LIB\tiff-4.0.9  
E:\DX3\EXT_LIB\zlib-1.2.11  

といったところ。  
次に、Ogg, Vorbis, Theora をGETする。  
E:\DX3 の下に Vorbis, Ogg, Theora のフォルダをそれぞれ作っておく。

SVNクライアントソフトを持っていなかったら、TortoiseSVN をインストールする。  
「DxUseCLib スタティックリンクライブラリについて.txt」の最後あたりにリポジトリが書いてあるのでそれを使う。  
まず、Vorbis フォルダを右クリックし、メニューから SVN Checkアウト を選ぶ。  
URL of repository に http://svn.xiph.org/trunk/vorbis と入力して OK を押すとファイルがDLされる。  
Ogg, Theora も同様にする。  

ダウンロードはここまで。Bullet Physics は 2.75一択 という説明をしただが、詳しくは「DxUseCLib スタティックリンクライブラリについて.txt」に書いてある。要は、Bulletのクラス名等にごっそりと D_ をつける必要があるため。  
当然手作業ではやってられないので、これを実行できるプログラムが用意されているのだが、これが 2.75専用 なのである。  

「これを実行できるプログラム」と書いたがが、なぜかソースだけであり各自でビルドしなければならない。  
Win32 コンソールアプリを作ってやればいいのだが、ある意味ここが一番難しいかもしれない。  
__pragma(warning(disable:4996))　を追加したり、一か所どっかエラーになるのを直したりする必要がある。  
各自頑張ってほしい（手抜き）。ここでは BulletChange.exe というファイル名を作成したとする。  

ビルド出来たらDOS窓から BulletChange.exe E:\DX3\EXT_LIB\bullet-2.75\src と実行し、しばらく待つと変換が完成する。  

E:\DX3\EXT_LIB\bullet-2.75\src\LinearMath　にある btScalar.h　のバックアップを取っておく。  
btScalar.h をテキストエディタで開き、`D_SIMD_FORCE_INLINE D_btScalar D_btSqrt(D_btScalar y)` 関数の数行目にある　`/* hoist out the` の後が文字化けしているので、削って　`/* hoist out the 1/2 */`　とでもしておく    
(Shift-JISでは表示できない文字が入っている。秀丸で欧文フォーマットで開くと読めるが、特に必要ないので消しておく）

E:\DX3\EXT_LIB\jpeg-9c にある jconfig.vc を jconfig.h にリネームする。  
E:\DX3\EXT_LIB\lpng1635\scripts にある pnglibconf.h.prebuilt を pnglibconf.h にリネームしてE:\DX3\EXT_LIB\lpng1635 に置く。  
E:\DX3\EXT_LIB\tiff-4.0.9\libtiff にある tiffconf.vc.h を tiffconf.h にリネームする。  
E:\DX3\EXT_LIB\jpeg-9c にある jconfig.vc を jconfig.h にリネームする。

ここから Visual Studio 2017 に戻る。  
DxLibMake.sln を開き、プロジェクト ⇒ DxLibMake のプロパティ ⇒ C/C++　追加のインクルード ディレクトリ に  

E:\DX3\EXT_LIB\opusfile-0.11\include;  
E:\DX3\EXT_LIB\opus-1.2.1\include;  
E:\DX3\EXT_LIB\bullet-2.75\src;  
E:\DX3\EXT_LIB\jpeg-9c;  
E:\DX3\EXT_LIB\lpng1635;  
E:\DX3\EXT_LIB\tiff-4.0.9\libtiff;  
E:\DX3\EXT_LIB\zlib-1.2.11;  
E:\DX3\EXT_LIB\Vorbis\include;  
E:\DX3\EXT_LIB\Vorbis\lib;  
E:\DX3\EXT_LIB\Theora\include;  
E:\DX3\EXT_LIB\Ogg\include;  

を追加する。Vorbis は2つあるので注意。  

E:\DX3\EXT_LIB\opusfile-0.11\include;E:\DX3\EXT_LIB\opus-1.2.1\include;E:\DX3\EXT_LIB\bullet-2.75\src;E:\DX3\EXT_LIB\jpeg-9c;E:\DX3\EXT_LIB\lpng1635;E:\DX3\EXT_LIB\tiff-4.0.9\libtiff;E:\DX3\EXT_LIB\zlib-1.2.11;E:\DX3\EXT_LIB\Vorbis\include;E:\DX3\EXT_LIB\Vorbis\lib;E:\DX3\EXT_LIB\Theora\include;E:\DX3\EXT_LIB\Ogg\include;%(AdditionalIncludeDirectories)

こんな感じ。  
いつも思うのだが、Visual Studio のフォルダ指定ダイアログとかテキストボックスとか、いつまでこんな狭い状態で使わせるのかね。  
とは言え、これで終了。ビルド・実行もOK（のはず）。  

***

## ストリーミングモードで音声ファイルを読み込む

```C++:
int SetCreateSoundDataType(DX_SOUNDDATATYPE_FILE); // ストリームモードで開く

int SetCreateSoundDataType(DX_SOUNDDATATYPE_MEMNOPRESS); // 通常読み込みモードに戻す
```
（デフォルトは通常読み込みモード）


***

## 読み込んだGRAPHが静止画か動画かを判別する

DxLibは静止画でも動画でも気にすることなく`LoadGraph()`で読み込むが、それが静止画なのか動画なのかを知りたいことがある。リズムゲームでよく使用されるスクリプト `BMS` の世界では、スクリプト上 `BGA.bmp` と書かれていても実際に存在するファイルは `BGA.jpg` で、でも中身は `MPEG1` だったりすることがあるため、拡張子はさっぱりアテにならん。以下の関数の戻り値で判別できる。  

```C++:
int GetLastUpdateTimeMovieToGraph(int GraphHandle);
// 動画ファイルのイメージを最後に更新した時間を得る(ミリ秒単位)

戻り値が -1 なら静止画、0(以上)なら動画
```

***

## Zバッファ深度設定は1つだけではない

DxLibはMMDモデル(*.pmx, *.pmd)を(制限はあるが)簡単に表示できる。デフォルトではZバッファの深度は16bitだが、ポリゴンやテクスチャの表示が乱れる(モアレ状になったり)ことが多く、24bitに設定する必要が多い。

```C++:
int SetZBufferBitDepth(int BitDepth);
// 画面用のＺバッファのビット深度を設定する( 16 or 24 or 32 )

int SetCreateDrawValidGraphZBufferBitDepth(int BitDepth);
// SetDrawScreen の引数として渡せる( 描画対象として使用できる )グラフィックハンドルに
// 適用するＺバッファのビット深度を設定する( BitDepth:ビット深度( 指定可能な値は 16, 24, 32 の
// 何れか( SetDrawValidGraphCreateFlag// 関数で描画対象として使用できるグラフィックハンドルを
// 作成するように設定されていないと効果ありません )
```

前者の関数はそのまんま。普通はそれだけでよいが、バックバッファとは別にオフスクリーンを `MakeScreen()` で作成し、そこに描画する場合には、後者の関数も実行しないとオフスクリーンのZバッファ深度が16bitのままになる。

***

## SetWindowSizeで思い通りのサイズ変更ができない場合

実行直後にウィンドウのサイズ（というかクライアントエリアのサイズ）を、`SetWindowSize()` によって1280x720⇒640x360にサイズ変更するだけのコードだが、これはうまくいかない。

```C++:
#include "DxLib.h"

LRESULT CALLBACK WndProc(HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam)
{
	return ::DefWindowProc(hWnd, message, wParam, lParam);
}

int APIENTRY WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow)
{
	ChangeWindowMode(TRUE);
	SetGraphMode(1280, 720, 32);
	if (DxLib_Init() < 0) return -1L;
	SetDrawScreen(DX_SCREEN_BACK);
	int nGID = LoadGraph(L"Title.jpg");
	SetHookWinProc(WndProc);

	while (!ProcessMessage()) {
		ClearDrawScreen();
		DrawGraph(0, 0, nGID, FALSE);
		ScreenFlip();
		SetWindowSize(640, 360); // サイズ変更！
	}

	DxLib::DxLib_End();
	return 0;
}
```

サイズは確かに変わるが、クライアントエリアの周辺に変な隙間ができ、ゴミも表示される。  
DxLibは `SetHookWinProc()` によりWndProcを設定できるが、WndProc中の `return` の部分に問題がある。ここは  

```C++:
LRESULT CALLBACK WndProc(HWND hWnd, UINT message, WPARAM wParam, LPARAM lParam)
{
	return 0;
}
```

でいいとのこと。作者さん曰く「DxLibでもメッセージ処理を実施しているため、0を返してください」とのこと。

***

## ループ情報付きWAVEファイルを無効にする

WAVEファイル`(*.wav)`にはループ情報を含めることができるらしい（知らんかった）。  
DxLibではOgg Vorbisも簡単に扱える（※MPEG1 Audio Layer III`(.mp3)`はx64環境でコーデックの問題によるものなのか、読み込みが非常に遅かったので個人的にはお勧めできない）が、もちろんWAVEも読み込める。  
しかし、「ループ情報付きWAVEをそのまま読み込んだ場合、その音声データは必ずループする仕様になり、1回だけ鳴らして止めることはできない。対応しようとするとライブラリの大改造が必要になる。」とのこと。

ただ、読み込む際に「ループ情報を無視するモードに切り替える」関数が追加されたため、それを実行すればOKになった。

```C++:
int SetCreateSoundIgnoreLoopAreaInfo(int IgnoreFlag);
// LoadSoundMem などで読み込むサウンドデータにループ範囲情報があっても無視するかどうかを
// 設定する( TRUE:無視する  FALSE:無視しない( デフォルト ) )
```
***

## [iOS] バグ修正

しばらく見ていなかったがiOS版の修正があった。
2019年時点でLoadGraph()はフォルダ指定できたが、LoadSoundMem()はフォルダ指定が機能しておらず、ファイル名しか通らなかった。今回確認したら修正されていた。
また、MessageUI.Frameworkの追加が必要になったこと、Temp版ではDebug/Release/実機/Simulatorの4つの構成になっていること、などの違いが見られた。

***