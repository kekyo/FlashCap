# FlashCap

![FlashCap](Images/FlashCap.100.png)

FlashCap - シンプルで依存性のない、ビデオフレームキャプチャライブラリ

[![Project Status: Active – The project has reached a stable, usable state and is being actively developed.](https://www.repostatus.org/badges/latest/active.svg)](https://www.repostatus.org/#active)

## NuGet

| Package  | NuGet                                                                                                                |
|:---------|:---------------------------------------------------------------------------------------------------------------------|
| FlashCap | [![NuGet FlashCap](https://img.shields.io/nuget/v/FlashCap.svg?style=flat)](https://www.nuget.org/packages/FlashCap) |
| FSharp.FlashCap | [![NuGet FSharp.FlashCap](https://img.shields.io/nuget/v/FSharp.FlashCap.svg?style=flat)](https://www.nuget.org/packages/FSharp.FlashCap) |


----

[English language is here](https://github.com/kekyo/FlashCap)

## これは何?

.NETでビデオフレームキャプチャ機能を実装する必要がありますか？
.NETでのビデオフレームキャプチャライブラリに困っていますか？

このライブラリは、ビデオフレームのキャプチャ機能のみに特化した画像取り込みライブラリです（フレームグラバーと呼ばれることもあります）。
シンプルなAPIで使いやすく、簡素なアーキテクチャで、ネイティブライブラリを含んでいません。
また、公式以外の他のライブラリに依存することもありません。
[NuGetの依存ページを参照して下さい](https://www.nuget.org/packages/FlashCap)


----

## 簡単なコード例

`FlashCap` NuGetパッケージをインストールします。

* `FSharp.FlashCap`パッケージを使用すれば、F#向けに最適化されたAPIセットを使う事が出来ます。

最初に、対象デバイスと映像の特性を列挙します:

```csharp
using FlashCap;

// キャプチャデバイスを列挙します
var devices = new CaptureDevices();

foreach (var descriptor in devices.EnumerateDescriptors())
{
    // "Logicool Webcam C930e: DirectShow device, Characteristics=34"
    // "Default: VideoForWindows default, Characteristics=1"
    Console.WriteLine(descriptor);

    foreach (var characteristics in descriptor.Characteristics)
    {
        // "1920x1080 [JPEG, 30.000fps]"
        // "640x480 [YUYV, 60.000fps]"
        Console.WriteLine(characteristics);
    }
}
```

次に、キャプチャーを実行します:

```csharp
// 映像特性を指定して、デバイスを開きます:
var descriptor0 = devices.EnumerateDescriptors().ElementAt(0);

using var device = await descriptor0.OpenAsync(
    descriptor0.Characteristics[0],
    async bufferScope =>
    {
        // 引数に渡されるピクセルバッファにキャプチャされている:

        // イメージデータを取得 (恐らくDIB/JPEG/PNGフォーマットのバイナリ):
        byte[] image = bufferScope.Buffer.ExtractImage();

        // 後はお好きに...
        var ms = new MemoryStream(image);
        var bitmap = Bitmap.FromStream(ms);

        // ...
    });

// 処理を開始:
await device.StartAsync();

// ...

// 処理を停止:
await device.StopAsync();
```

Reactive Extensionを使う事も出来ます:

```csharp
// 映像特性を指定して、Observableを取得します:
var descriptor0 = devices.EnumerateDescriptors().ElementAt(0);

using var deviceObservable = await descriptor0.AsObservableAsync(
    descriptor0.Characteristics[0]);

// デバイスをサブスクライブします
deviceObservable.Subscribe(bufferScope =>
{
    // 引数に渡されるピクセルバッファにキャプチャされている:

    // イメージデータを取得 (恐らくDIB/JPEG/PNGフォーマットのバイナリ):
    byte[] image = bufferScope.Buffer.ExtractImage();

    // 後はお好きに...
    var ms = new MemoryStream(image);
    var bitmap = Bitmap.FromStream(ms);

    // ...
});

// 処理を開始:
await deviceObservable.StartAsync();
```

見ての通り、FlashCapはGUI要素に一切依存していません。
例えば、FlashCapをコンソールアプリケーションに応用したりする事が可能です。

解説記事はこちら（英語）: ["Easy to implement video image capture with FlashCap" (dev.to)](https://dev.to/kozy_kekyo/easy-to-implement-video-image-capture-with-flashcap-o5a)


----

## 動作環境


対応する.NETプラットフォームは以下の通りです（ほぼ全てです！）:

* .NET 5 or upper (`net10.0` and etc)
* .NET Core 3.1, 3.0, 2.2, 2.1, 2.0 (`netcoreapp3.1` and etc)
* .NET Standard 2.1, 2.0, 1.3 (`netstandard2.1` and etc)
* .NET Framework 4.8, 4.6.1, 4.5, 4.0, 3.5 (`net48` and etc)

キャプチャデバイスが使用できるプラットフォーム:

* Windows (DirectShowデバイス, x64/x86)
* Windows (Video for Windowsデバイス, x64/x86)
* Windows 7以降 (Media Foundation API, x64)
* Linux (V4L2デバイス, x86_64/i686/aarch64/armv7l/mips)
* Linux (PipeWireデバイス, x86_64で検証)
* OSX (AVFoundationデバイス, x86_64/arm64)

## テスト済みデバイス

サンプルコードを動作させて確認(0.11.0)。

確認したキャプチャユニット/カメラ:

* Elgato CamLink 4K (Windows/Linux)
* BlackMagic Design ATEM Mini Pro (Windows/Linux)
* Logitech WebCam C930e (Windows/Linux)
* eMeet HD Webcam C970L (Windows/Linux)
* Microsoft LifeCam Cinema HD720 (Windows/Linux)
* Unnamed cheap USB capture module (Windows/Linux)
* Spirer RP28WD305 (Linux)
* Magewell Pro Capture, Eco Capture, USB Capture Series (Windows)

確認したコンピューター:

* Generic PC Core i9-9960X (x64, Windows)
* Generic PC Core i9-11900K (x64, Linux)
* Microsoft Surface Go Gen1 内蔵カメラ (x64, Windows)
* VAIO Z VJZ131A11N 内蔵カメラ (x64, Windows)
* clockworks DevTerm A06 (aarch64, Linux)
* Raspberry Pi 400 (armv7l/aarch64, Linux)
* Seeed reTerminal (armv7l, Linux, mono is unstable)
* Teclast X89 E7ED Tablet PC 内蔵カメラ (x86, Windows)
* NVIDIA Jetson TX2 評価ボード (aarch64, Linux)
* Acer Aspire One ZA3 inside camera (i686, Linux)
* Imagination Creator Ci20 (mipsel, Linux)
* Radxa ROCK5B (aarch64, Linux)

確認した、動作しない環境:

* Surface2 (arm32, Windows RT 8.1 JB'd)
  * デバイスが見つかりませんでした。VFWとDirectShowの両方に対応していない可能性があります。
* Loongson-LS3A5000-7A2000-1w-EVB-V1.21 (loongarch64, Linux)
  * 過去に移植が行われましたが壊れています (#158を参照)

----

## 完全なサンプルコード

完全なサンプルコードはこちらです:

* [Avalonia11アプリケーション](samples/FlashCap.Avalonia/)
* [WPFアプリケーション](samples/FlashCap.Wpf)
* [Windowsフォームアプリケーション](samples/FlashCap.WindowsForms/)
* [コンソールアプリケーション](samples/FlashCap.OneShot/)

Avaloniaのサンプルコードは、単一のコードで、WindowsとLinuxの両方で動作します。ユーザーモードプロセスでリアルタイムにキャプチャを行い、（MJPEGから）ビットマップをデコードし、ウィンドウにレンダリングします。AvaloniaはSkiaを使ったレンダラー [SkiaImageView](https://github.com/kekyo/SkiaImageView) を使用しています。かなり高速です。

![FlashCap.Avalonia](Images/FlashCap.Avalonia_Windows.png)

![FlashCap.Avalonia](Images/FlashCap.Avalonia_Linux.png)

### 一枚だけ撮りたい

イメージを一枚だけ撮りたい場合に、非常に簡単なメソッドがあります:

```csharp
// 映像特性を指定して、イメージを一枚だけ撮ります:
var descriptor0 = devices.EnumerateDescriptors().ElementAt(0);

byte[] imageData = await descriptor0.TakeOneShotAsync(
    descriptor0.Characteristics[0]);

// ファイルに保存します
await File.WriteAllBytesAsync("oneshot", imageData);
```

完全な実装は、[サンプルコード](samples/FlashCap.OneShot/)を参照して下さい。

### 対応できないフォーマットの除外

映像特性には、そのカメラがサポートしているフォーマットの一覧が入っています。
FlashCapは全てのフォーマットに対応しているわけではないため、デバイスをオープンする前に、正しいフォーマットを選択する必要があります。
対応していないフォーマットは、 `PixelFormats.Unknown` で示されるため、これを除外します:

```csharp
// 映像特性を指定して、デバイスを開きます:
var descriptor0 = devices.EnumerateDescriptors().ElementAt(0);

// 対応していないフォーマットを除外する:
var characteristics = descriptor0.Characteristics.
    Where(c => c.PixelFormat != PixelFormats.Unknown).
    ToArray();
```

FlashCapは、デバイスが返す全てのフォーマットを列挙します。
従って、 `PixelFormats.Unknown` である `VideoCharacteristics` の情報を確認する事で、デバイスがどのようなフォーマットに対応しているのかを分析することが出来ます。

注意: `Characteristics` から列挙されないエントリは、手動で `VideoCharacteristics` を構築しても拒否される事があります。
`VideoCharacteristics` にはデバイスを一位に特定する値も含まれており、これを指定しないと正しく判定されない可能性があるからです。
最も安全なのは、 `Characteristics` から得られたエントリから、あなたが必要としている特性のインスタンスを特定して、それをそのまま使用することです。

### カメラデバイスのプロパティページを表示する

カメラデバイスのプロパティページを表示する事が出来ます。

![PropertyPage](Images/PropertyPage.png)

```csharp
using var device = await descriptor.OpenAsync(
    characteristics,
    async bufferScope =>
    {
        // ...
    });

// カメラデバイスがプロパティページをサポートしていれば
if (device.HasPropertyPage)
{
    // Avaloniaのウインドウから親ハンドルを取得
    if (window.TryGetPlatformHandle()?.Handle is { } handle)
    {
        // カメラデバイスのプロパティページを表示する
        await device.ShowPropertyPageAsync(handle);
    }
}
```

現在のところ、プロパティページを表示出来るのは、対象がDirectShowデバイスの場合のみです。

完全な実装は、[Avaloniaサンプルコード](samples/FlashCap.Avalonia/)や、[WPFサンプルコード](samples/FlashCap.Wpf/)を参照して下さい。

### カメラコントロール

明るさ、ズーム、露出などの設定を読み書きできます。
DirectShow、Media Foundation、V4L2、PipeWireに対応しており、操作できる項目と値の範囲はカメラによって異なります。
`GetControlsAsync()`で対応項目を取得してから操作してください。
対応項目がない場合は空の配列を返します。
一覧に含まれる項目は、選択したバックエンドを通じてカメラが公開している制御です。
`SupportsAuto`で自動・手動の切り替えに対応しているかを判断できます。
`Minimum`と`Maximum`が等しい項目は固定値です。

```csharp
var device = await descriptor.OpenAsync(characteristics, bufferScope =>
{
    // 映像を処理します。
});
try
{
    foreach (var control in await device.GetControlsAsync())
    {
        var value = await device.GetControlValueAsync(control.Type);
        Console.WriteLine($"{control}: {value}");

        if (control.Type == CaptureDeviceControlTypes.Exposure && control.SupportsAuto)
        {
            await device.SetControlValueAsync(control.Type, 0, isAuto: true);
        }
    }
}
finally
{
    await device.DisposeAsync();
}
```

設定を変更できるのは、撮影開始前、撮影中、停止後です。
PipeWireで撮影前の制御一覧が空だった場合は、撮影開始後に再取得してください。
Media Foundationでは、`DisposeAsync()`を呼び出すまでカメラへの接続を保持します。
非対応項目や取得できなかった値の読み出し結果は`null`です。
非対応項目への設定や、カメラが拒否した設定は`false`を返します。
これらの戻り値だけでは、カメラの非対応、バックエンドの非対応、通信失敗を区別できません。
設定の戻り値は、ドライバーが要求を受理したかどうかを示します。反映された値は`GetControlValueAsync()`で再取得して確認してください。

PipeWireでは、書き込み権限がない場合や設定が拒否された場合も`false`を返し、撮影を継続します。
書き込み後に値を読み直し、変更を確認できなかった場合も`false`になります。
Camera Portal経由でも制御できますが、映像を取得できることと設定を変更できることは別です。
設定の変更には、対象カメラへの[書き込みとメソッド実行の権限](https://docs.pipewire.org/structpw__node__methods.html)が必要です。

原則として、デバイスのネイティブ単位で設定します。
PipeWireが小数型で公開する項目は、値と範囲を1000倍した整数で扱います。たとえばネイティブ値の`0.5`は`500`です。
露出はDirectShowとMedia Foundationでは秒数の底2対数、V4L2では100 µs単位です。
PipeWireの露出の単位はカメラを公開する仕組みに従い、V4L2カメラでは100 µs単位を使います。
次の項目も、対応するカメラでは設定できます。

| 項目 | 意味 | DirectShow / Media Foundation | V4L2 |
|:---|:---|:---|:---|
| `PowerLineFrequency` | フリッカー抑制。0は無効、1は50 Hz、2は60 Hz、3は自動 | 対応 | 対応 |
| `AutoExposurePriority` | 自動露出時のフレームレート。0は固定、1は低下を許可 | 対応 | 対応 |
| `Roll` | カメラの撮影軸を中心とする回転 | 対応 | 非対応 |
| `Iris` | 絞り | 対応 | 対応 |
| `ColorEnable` | 0は白黒、1はカラー | 対応 | 対応する両モードがある場合のみ |

表の「対応」はバックエンドの対応状況です。実際に使える項目と範囲は`GetControlsAsync()`で確認してください。
PipeWire経由のV4L2カメラも、表のV4L2欄と同じ項目に対応します。
`AutoExposurePriority`を1にしても自動露出には切り替わりません。
V4L2では、露出と絞りの自動設定が連動する場合があります。変更後は両方の値を再取得してください。
これは[V4L2の露出モード](https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/ext-ctrls-camera.html)を共有するためです。
V4L2の`ColorEnable`は[カラー効果](https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/control.html)の「効果なし」と「白黒」を切り替えます。
別の効果が設定されている場合、現在値は`null`を返します。

## LinuxでV4L2とPipeWireを使う

V4L2はLinuxのカメラデバイスを直接扱うAPIです。PipeWireは映像や音声をアプリ間で受け渡すサービスで、デスクトップのカメラ許可を仲介するCamera Portal経由でも利用できます。

両方の方式でカメラを列挙するには、`CaptureDevices`の非同期列挙APIを使ってください。

```csharp
using FlashCap;
using System;
using System.Threading;

var devices = new CaptureDevices();

// 同期列挙ではなく、非同期列挙を行う
await foreach (var descriptor in devices.EnumerateDescriptorsAsync(default))
{
    Console.WriteLine($"{descriptor.DeviceType}: {descriptor.Name}");
}
```

> 注意: PipeWireデバイスの列挙は、1.14.0で追加された非同期列挙APIを使用する必要があります。

一覧を配列で受け取る場合は`await devices.GetDescriptorsAsync(cancellationToken)`を使えます。
同じカメラを両方の方式で利用できる場合は、V4L2とPipeWireの別項目になります。
`DeviceType`で区別し、選んだ項目を通常どおり`OpenAsync()`で開いてください。
接続経路の指定は不要です。Avaloniaサンプルも、この方式で両方を表示します。

同期APIの`EnumerateDescriptors()`によるLinuxの列挙対象は、従来どおりV4L2のみです。
`FlashCap.Devices.PipeWireDevices`を直接使う場合、同期列挙は常に`NotSupportedException`になります。
他のバックエンドは同期・非同期の両方に対応し、非同期列挙でも各項目を同期的に返します。

PipeWireの利用には、`IAsyncEnumerable<T>`に対応したビルドが必要です。
`net461`、`net48`、`netstandard2.0`、`netcoreapp2.0`〜`netcoreapp2.2`では`Microsoft.Bcl.AsyncInterfaces`を使用します。
`net35`、`net40`、`net45`、`netstandard1.3`では、PipeWireを使用できません。

### PipeWireの画像フォーマット

CPUから読み取れる`RGB24`、`RGB32`、`ARGB32`、`YUYV`、`UYVY`、`NV12`、`JPEG`に対応します。DMA-BUF専用のフォーマットは列挙しません。

受信バッファの行間隔やプレーン配置はフレームごとに確認します。
FlashCapの`PixelFormats`が表す配置と一致する場合、追加の詰め替えは不要です。
一致しない場合だけ、画素値を変えずに詰め替えます。
`TranscodeFormats.DoNotTranscode`でも、このレイアウト調整は行います。画像を取り出す際のコピーまで省略する保証ではありません。

### 環境要件と列挙結果

通常の環境では、Linux V4L2が使用できます。PipeWireが構成されていれば、PipeWire経由でのデバイスアクセスが可能かも知れません。
但し、Flatpakなどの制限された環境で使用する場合、適切な権限の許可や、Camera Portalへの接続を可能にする必要があります。

| 方式 | 必要な環境 |
|---|---|
| V4L2 | 対応するカーネルドライバーと、対象の`/dev/video*`を開ける権限 |
| PipeWireへの直接接続 | カメラを公開するPipeWireサービスとセッションマネージャー、接続ソケットへのアクセス、アプリ側の`libpipewire-0.3.so.0` |
| Camera Portal経由 | 上記のPipeWireサービスに加え、Cameraインターフェイスを提供する`xdg-desktop-portal`と対応バックエンド、セッションD-Busへの接続、カメラ利用の許可。アプリ側には`libpipewire-0.3.so.0`、`libgio-2.0.so.0`、`libglib-2.0.so.0`、`libgobject-2.0.so.0` |

権限不足、必要なライブラリやサービスの不在、許可ダイアログでの拒否・取消しは、列挙APIのエラーにはなりません。
利用できない方式を除外し、他の方式で取得した結果を返します。

### 制限された環境で使用する

制限された環境でCamera Portalを使う場合は、大きな権限要求は不要です。
ポータル接続と、アプリに対するカメラ利用許可を使います。

以下は、Flatpakにおける構成方法の情報です。

> Flatpakにおける仕様は、[Flatpakの権限ガイド](https://docs.flatpak.org/en/latest/sandbox-permissions.html)と[Camera Portal API](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.Camera.html)を参照してください。

次の`finish-args`で、X11を使うAvaloniaサンプルのポータル経由キャプチャを確認しています。
ここでの`dri`は描画用デバイスの権限です。

```json
"finish-args": ["--socket=x11", "--share=ipc", "--device=dri"]
```

V4L2も利用する場合は`--device=all`を追加します。
PipeWireへの直接接続も許可する構成では、さらに`--filesystem=xdg-run/pipewire-0`を追加します。
既定名以外のソケットを使う場合は、その接続設定と公開先を揃えてください。以下は両方を公開する例です。

```json
"finish-args": [
  "--socket=x11", "--share=ipc", "--device=all",
  "--filesystem=xdg-run/pipewire-0"
]
```

この構成はFlatpak 1.14.6、Freedesktopランタイム25.08、.NET 10、C930eで確認しました。ランタイム25.08には上記のPipeWire・GLib/GIOライブラリが含まれています。

初回の許可ダイアログには、デスクトップ側の条件もあります。GNOME 46の条件は、登録済みアプリのIDと前面ウィンドウのアプリIDが一致することです。[GNOMEの判定処理](https://github.com/GNOME/gnome-shell/blob/46.0/js/ui/accessDialog.js#L152-L160)を参照してください。アプリをデスクトップに登録し、前面に表示してから列挙を開始してください。この条件を満たさず許可を得られなかった場合も、その経路ではカメラが列挙されません。


----

## 実装ガイドライン

以降では、FlashCapを使って、大容量の画像データを処理するための様々な手法を解説します。これは応用例なので、必ず読む必要はありませんが、実装のヒントにはなると思います。

## データコピーの削減

動画を処理するには、大量のデータを扱う必要があります。FlashCapでは、動画の1枚1枚を「フレーム」と呼びます。そして、そのフレームが、1秒当たり60や30回という速さでやって来ます。

ここで重要になるのが、各フレームのデータを、いかにコピーする事なく処理できるか、という事です。現在のFlashCapは、最低1回のコピーが発生します。しかし、使用方法によっては、2回や3回、あるいはそれ以上のコピーが発生してしまう可能性があります。

`OpenAsync`メソッドを呼び出す際のコールバックは、`PixelBufferScope`の引数を渡してきます。この引数に、1回コピーされたフレームのデータが格納されています。ここで、「最も安全」なメソッドである、`CopyImage()` メソッドを呼び出してみます:

```csharp
using var device = await descriptor0.OpenAsync(
  descriptor0.Characteristics[0],
  async bufferScope =>  // <-- `PixelBufferScope` (この時点で1回コピー済み)
  {
    // ここで2回目のコピーが発生する
    byte[] image = bufferScope.Buffer.CopyImage();

    // 結果的に、ここで3回目のコピーが発生する
    var ms = new MemoryStream(image);
    var bitmap = Bitmap.FromStream(ms);

    // ...
  });
```

すると、少なくとも合計2回のコピーが発生することになります。更に、得られた画像データ（`image`）を、`Bitmap.FromStream()`でデコードする事で、結果的に3回のコピーが発生したことになります。

では、最初のコード例である、`ExtractImage()`を使った場合はどうでしょうか:

```csharp
using var device = await descriptor0.OpenAsync(
  descriptor0.Characteristics[0],
  async bufferScope =>  // <-- `PixelBufferScope` (この時点で1回コピー済み)
  {
    // ここで2回目のコピーが発生する（かも知れない）
    byte[] image = bufferScope.Buffer.ExtractImage();

    // Streamに変換する
    var ms = new MemoryStream(image);
    // デコードする。結果的に、ここで2回目、又は3回目のコピーが発生する
    var bitmap = Bitmap.FromStream(ms);

    // ...
  });
```

「コピーが発生する（かも知れない）」と言うのは、状況によっては、コピーが発生しない場合がある、という事です。そうであれば、`CopyImage()` を使わずに、`ExtractImage()`だけを使えば良い、と考えるかも知れません。しかし、`ExtractImage()`の場合は、得られたデータの有効期限が短い、と言う問題があります。

以下のようなコードを考えます:

```csharp
// コールバックのスコープ外に画像データを保存
byte[]? image = null;

using var device = await descriptor0.OpenAsync(
  descriptor0.Characteristics[0],
  bufferScope =>  // <-- `PixelBufferScope` (この時点で1回コピー済み)
  {
    // スコープ外に保存（2回目のコピー）
    image = bufferScope.Buffer.CopyImage();
    //image = bufferScope.ExtractImage();  // 危険!!!
  });

// スコープ外で使う
var ms = new MemoryStream(image);
// デコードする（3回目のコピー）
var bitmap = Bitmap.FromStream(ms);
```

このように、`CopyImage()`でコピーしていれば、コールバックのスコープ外でも安全に参照する事が出来ます。しかし、`ExtractImage()`を使った場合は、スコープ外で参照すると、画像データが破損している可能性があるため、注意が必要です。

同様に、`ReferImage()`メソッドを使うと、基本的にコピーが発生しません。（トランスコードが発生する場合を除きます。後述。）この場合も、スコープ外での参照は行えません。また、画像データはバイト配列ではなく、
`ArraySegment<byte>` で参照する事になります。

この型は、配列の部分参照を示しているため、そのまま使用する事が出来ません。例えば、`Stream`として使用したい場合は、以下のようにします:

```csharp
using var device = await descriptor0.OpenAsync(
  descriptor0.Characteristics[0],
  async bufferScope =>  // <-- `PixelBufferScope` (この時点で1回コピー済み)
  {
    // ここでは基本的にコピーが発生しない
    ArraySegment<byte> image =
      bufferScope.Buffer.ReferImage();

    // Streamに変換する
    var ms = new MemoryStream(
      image.Array, image.Offset, image.Count);
    // デコードする（2回目のコピー）
    var bitmap = Bitmap.LoadFrom(ms);

    // ...
  });
```

`MemoryStream`を使う場合は、このコード例と同様の拡張メソッド `AsStream()` が定義されているので、こちらを使用しても良いでしょう。また、SkiaSharpを使う場合は、`SKBitmap.Decode()`を使って、直接`ArraySegment<byte>`を渡す事が出来ます。

ここまでで説明した、画像データを取得する方法の一覧を示します:

| メソッド              | 速度        | スコープ外 | イメージの型               |
|:-----------------|:----------|:--------|:---------------------|
| `CopyImage()`    | 遅い        | 安全 | `byte[]`             |
| `ExtractImage()` | 場合によっては遅い | 使用不可 | `byte[]`             |
| `ReferImage()`   | 高速        | 使用不可 | `ArraySegment<byte>` |

`ReferImage()`を使用すれば、最低2回のコピーで実現することが分かりました。では、1回まで短縮するにはどうすれば良いでしょうか？

1回のコピーだけで実現するには、画像データのデコードを諦める必要があります。もしかしたら、画像データをハードウェアで処理できる環境であれば、画像データを直接、ハードウェアに渡すことで、2回目のコピーをオフロードできるかも知れません。

ここでは分かりやすい例として、以下のように、画像データを直接ファイルに保存する操作を考えます。この場合、デコードも行わないので、コピーは1回という事になります。（その代わり、I/O操作は途方もなく遅いのですが...）

```csharp
using var device = await descriptor0.OpenAsync(
  descriptor0.Characteristics[0],
  async bufferScope =>  // <-- `PixelBufferScope` (この時点で1回コピー済み)
  {
    // ここでは基本的にコピーが発生しない
    ArraySegment<byte> image = bufferScope.Buffer.ReferImage();

    // 画像データを直接ファイルに出力する
    using var fs = File.Create(
      descriptor0.Characteristics[0].PixelFormat switch
      {
        PixelFormats.JPEG => "output.jpg",
        PixelFormats.PNG => "output.png",
        _ => "output.bmp",
      });
    await fs.WriteAsync(image.Array, image.Offset, image.Count);
    await fs.FlushAsync();
  });
```

## トランスコードについて

デバイスから得られた「生の画像データ」は、私たちが扱いやすい、JPEGやRGB DIBビットマップではない場合があります。一般的に、動画形式の画像データは、MPEGのような連続ストリームではない場合、"MJPEG" (Motion JPEG)や"YUV"と呼ばれる形式です。

"MJPEG"は、中身が完全にJPEGと同じであるため、FlashCapはそのまま画像データとして返します。対して、"YUV"形式の場合は、データヘッダ形式はDIBビットマップと同じですが、中身は完全に別物です。従って、これをそのまま "output.bmp" のようなファイルで保存しても、多くの画像デコーダはこれを処理できません。

そこで、FlashCapは、"YUV"形式の画像データの場合は、自動的にRGB DIB形式に変換します。この処理の事を「トランスコード」と呼んでいます。先ほど、`ReferImage()`は「基本的にコピーが発生しない」と説明しましたが、"YUV"形式の場合は、トランスコードが発生するため、一種のコピーが行われます。（FlashCapはトランスコードをマルチスレッドで処理しますが、それでも画像データが大きい場合は、性能に影響します。）

もし、画像データが"YUV"形式であっても、そのままで問題ないのであれば、トランスコードを無効化することで、コピー処理を完全に1回のみにする事が出来ます:

```csharp
// トランスコードを無効にしてデバイスを開く:
using var device = await descriptor0.OpenAsync(
  descriptor0.Characteristics[0],
  TranscodeFormats.DoNotTranscode,   // トランスコードさせない
  async buferScope =>
  {
      // ...
  });

// ...
```

`TranscodeFormats` 列挙値には以下の選択肢があります:

| `TranscodeFormats` | 内容 |
|:----|:----|
| `Auto` | 必要であればトランスコードを行い、変換マトリックスを自動的に選択します。解像度に応じて、`BT601`, `BT709`, `BT2020` が選択されます。 |
| `DoNotTranscode` | トランスコードを全く行いません。JPEG又はPNG以外のフォーマットは、生データのままDIBビットマップに格納されます。 |
| `BT601` | 必要であれば、BT.601変換マトリックスを使用してトランスコードを行います。これはHDまでの解像度で標準的に使用されます。 |
| `BT709` | 必要であれば、BT.709変換マトリックスを使用してトランスコードを行います。これはFullHDまでの解像度で標準的に使用されます。 |
| `BT2020` | 必要であれば、BT.2020変換マトリックスを使用してトランスコードを行います。これは4K等のFullHDを超える解像度で標準的に使用されます。 |

上記のほかに、 `BT601FullRange`, `BT709FullRange`, `BT2020FullRange`, が存在します。
これらは、輝度信号の想定範囲を8ビット全体に広げますが、一般的ではありません。
`Auto` を選択した場合は、これらの `FullRange` を使用しません。

## コールバックハンドラと呼び出し契機

これまで説明してきたコールバックハンドラは、呼び出される契機が「フレームが得られた時」としていましたが、この契機をいくつかのパターンから選択する事が出来ます。この選択は、`isScattering`と`maxQueuingFrames`の引数で指定可能で、`OpenAsync`のオーバーロード引数で指定します:

```csharp
// ハンドラの呼び出し契機を指定する:
using var device = await descriptor0.OpenAsync(
  descriptor0.Characteristics[0],
  TranscodeFormats.Auto,
  true,   // 呼び出し契機の指定 (true: Scattering)
  10,     // 最大滞留フレーム数
  async buferScope =>
  {
      // ...
  });

// ...
```

以下に、パターンの種類を示します:

| `isScattering` | `maxQueuingFrames` | 概要 |
|:----|:----|:----|
| false | 1 | 引数省略時（デフォルト）の呼び出し契機。ハンドラが制御を返さない限り、後続のフレームを全て破棄する。一般的な使用方法に最適。 |
| false | n | ハンドラが制御を返さない場合でも、後続のフレームはキューに蓄えられる。コンピューターの性能が十分であれば、最大滞留フレーム数までは失わない。 |
| true | n | ハンドラは、マルチスレッドワーカーによって、並列処理される。対応するフレームの順序が保障されないが、CPUがマルチコアに対応していれば、処理を高速化出来る。 |

デフォルトの呼び出し契機は、多くの場合にとって適切です。例えば、画像をUIでプレビュー状況で、滞留フレーム数に過大な値を指定した場合、ハンドラの処理が遅いと、キューに古い画像データが保持されてしまい、現在のポーズとプレビューがどんどん乖離してしまいます。また、いつかプロセスがメモリ不足で強制終了する事になります。

同様に、`isScattering == true` を使いこなすのは、より難しくなります。あなたが書いたハンドラは、マルチスレッドで同時に呼び出されて、処理されます。従って、少なくともハンドラはスレッドセーフとなるように実装する必要があります。また、マルチスレッドで呼び出されるという事は、処理するバッファは、必ずしも順序が維持されない可能性があるという事です。例えば、UIにプレビューを表示する場合、動画が一瞬過去に戻ったり、ぎこちなく感じるはずです。

`isScattering == true` でフレームの順序が分からなくなる事に対処するため、`PixelBuffer`クラスには、`Timestamp`プロパティと`FrameIndex`プロパティが定義されています。これらのプロパティを参照すれば、フレーム順序の判定を行う事が出来ます。

## Reactive extensionの問題

ところで、`OpenAsync()`のハンドラ引数に、`PixelBufferArrivedDelegate`と`PixelBufferArrivedTaskDelegate`の両方のオーバーロードが存在する事に気が付いていますか？ これは、同期バージョンと非同期バージョンのハンドラ実装にそれぞれ対応していて、どちらでも正しくハンドラ処理の完了を認識するためです。

しかし、`AsObservableAsync()`の場合、ハンドラ実装に該当するのは、Reactive Extensionの`OnNext()`メソッドであり、これは同期バージョンしか存在しません。つまり、Reactive Extensionを使う場合は、オブザーバーの実装に非同期処理は使えません。`async void OnNext(...)`とマークする事で実装は可能ですが、ピクセルバッファの有効期限が、最初の`await`の直前までであることに十分注意して下さい。コンパイラはこの問題を検出できません。

最も安全な方法として、出来るだけ早く、ピクセルバッファから画像データを取り出す（コピーしてしまう）事でしょう。これは、射影演算子を使って簡単に実現できます:

```csharp
deviceObservable.
    // すぐに射影する
    Select(bufferScope =>
        Bitmap.FromStream(bufferScope.Buffer.ReferImage().AsStream())).
    // 後はお好きに...
    // ...
```

## バッファプーリングのカスタマイズ (Advanced topic)

FlashCapは、再利用されるバッファのための、バッファプーリングインターフェイスを持っています。
これは、`BufferPool` 基底クラスで、このクラスを継承して実装します。

既定の実装は `DefaultBufferPool` クラスで、自動的に使用されます。
このクラスは単純な実装ですが、弱参照を使用して、使われなくなったバッファをGCが回収可能にしています。

バッファプーリングを独自の実装で置き換えたい場合は、以下の2個の抽象メソッドを実装します:

```csharp
// バッファプーリングの基底クラス
public abstract class BufferPool
{
  protected BufferPool()
  { /* ... */ }

  // バッファを取得する
  public abstract byte[] Rent(int minimumSize);

  // バッファを解放する
  public abstract void Return(byte[] buffer);
}
```

* `Rent()`メソッドは、引数で指定されたサイズ以上のバッファを返す必要があります。
* `Return()`メソッドは、引数で指定されたバッファがもう使われないため、プーリングで引き取るようにします。

.NETにはGCがあるため、最も単純な（かつ、プーリングを行わない）実装は、以下のようになります:

```csharp
public sealed class FakeBufferPool : BufferPool
{
    public override byte[] Rent(int minimumSize) =>
        // 常に生成
        new byte[minimumSize];

    public override void Return(byte[] buffer)
    {
        // (`buffer` 参照を放置して、GCが回収するに任せる)
    }
}
```

例えば、.NET Core世代の `System.Buffers` には `ArrayPool` クラスがあることをご存じの方も居るでしょう。
`BufferPool`を拡張することで、このような既存のバッファプーリング実装や、独自の実装を使用することが出来ます。

このようにして独自のクラスを実装した場合は、`CaptureDevices`のコンストラクタに渡して、FlashCapに使用させます:

```csharp
// バッファプーリングインスタンスを生成して使用
var bufferPool = new FakeBufferPool();

var devices = new CaptureDevices(bufferPool);

// ...
```

この`CaptureDevices`のインスタンスから列挙された全てのデバイスで、共通のバッファプーリングとして使用されます。

## Native AOT (Advanced topic)

`net8.0`以降では、COMコールバックにソース生成COM相互運用を使用するため、このバックエンドはNative AOTに対応します。それ以前のTFMでは、ランタイムの組み込みCOM相互運用を使用して、コールバックをCOM Callable Wrapper (CCW)として公開します。

DirectShowは引き続きランタイム生成COM相互運用に依存し、Native AOTには対応しません。そのため、Native AOTアプリケーションでは、DirectShowも含む既定の`CaptureDevices`列挙ではなく、`MediaFoundationDevices`を直接使用して下さい。

## フレームプロセッサをマスターする (Advanced topic)

地下ダンジョンへようこそ。FlashCapのフレームプロセッサは、磨けば光る宝石です。しかし、余程のことが無い限り、フレームプロセッサを理解する必要はありません。この解説は、やむを得ずフレームプロセッサを扱う場合の参考にして下さい。また、FlashCapが[デフォルトで内蔵するフレームプロセッサの実装](https://github.com/kekyo/FlashCap/tree/main/FlashCap/FrameProcessors)も参考になるでしょう。

前節で解説した、コールバックハンドラの呼び出し契機は、内部的にはフレームプロセッサを切り替える事によって実現されています。つまり、フレームをどのように取り扱うのかや、その振る舞いを抽象化したものです。

フレームプロセッサは、非常に単純な基底クラスを継承して実装します:

```csharp
// (細かい定義は省きます)
public abstract class FrameProcessor
{
  // 必要なら実装する
  public virtual Task DisposeAsync()
  { /* ... */ }

  // ピクセルバッファを取得する
  protected PixelBuffer GetPixelBuffer()
  { /* ... */ }

  // ピクセルバッファを返却する
  public void ReleasePixelBuffer(PixelBuffer buffer)
  { /* ... */ }

  // デバイスを使用してキャプチャを実行する
  protected void Capture(
    CaptureDevice captureDevice,
    IntPtr pData, int size,
    long timestampMicroseconds, long frameIndex,
    PixelBuffer buffer)
  { /* ... */ }

  // フレームが到達した際に呼び出される
  public abstract void OnFrameArrived(
    CaptureDevice captureDevice,
    IntPtr pData, int size, long timestampMicroseconds, long frameIndex);
}
```

少なくとも実装する必要があるのは、`OnFrameArrived()`メソッドです。これは、文字通りフレームが到達した時に呼び出されます。シグネチャを見れば分かる通り、生のポインタと画像データのサイズ、タイムスタンプ、そしてフレーム番号が渡されます。

戻り値が`void`である事にも注意して下さい。このメソッドは非同期処理に出来ません。`async void`で修飾したとしても、引数で渡される情報が維持できません。

このメソッドの、典型的な実装例を示します:

```csharp
public sealed class CoolFrameProcessor : FrameProcessor
{
  private readonly Action<PixelBuffer> action;

  // キャプチャしたら実行するデリゲートを保持する
  public CoolFrameProcessor(Action<PixelBuffer> action) =>
    this.action = action;

  // フレームが到達した際に呼び出される
  public override void OnFrameArrived(
    CaptureDevice captureDevice,
    IntPtr pData, int size, long timestampMicroseconds, long frameIndex)
  {
    // ピクセルバッファを取得する
    var buffer = base.GetPixelBuffer();

    // キャプチャを実行する
    // ピクセルバッファに画像データが格納される (最初のコピーが発生)
    base.Capture(
      captureDevice,
      pData, size,
      timestampMicroseconds, frameIndex,
      buffer);

    // デリゲートを呼び出す
    this.action(buffer);

    // ピクセルバッファを返却する（任意。割り当てられたバッファを再利用します）
    base.ReleasePixelBuffer(buffer);
  }
}
```

このメソッドが、フレーム到達時に毎回呼び出されることを思い出してください。つまり、この実装例は、フレーム到達毎にピクセルバッファを生成し、キャプチャし、そしてデリゲートを呼び出します。

ではこれを使ってみます:

```csharp
var devices = new CaptureDevices();
var descriptor0 = devices.EnumerateDevices().ElementAt(0);

// フレームプロセッサを指定してオープンする
using var device = await descriptor0.OpenWitFrameProcessorAsync(
  descriptor0.Characteristics[0],
  TranscodeFormats.Auto,
  new CoolFrameProcessor(buffer =>   // カスタムのフレームプロセッサを使う
  {
    // キャプチャされたピクセルバッファが渡される
    var image = buffer.ReferImage();

    // デコードする
    var bitmap = Bitmap.FromStream(image.AsStream());

    // ...
  });

await device.StartAsync();

// ...
```

あなたの最初のフレームプロセッサを動かす準備が出来ました。そして、実際に動かさなくても、特徴と問題に気が付いていると思います:

* デリゲートは、フレーム到達時に最短で呼び出される。（呼び出されるところまでは最速である。）
* デリゲートの処理が完了するまで、`OnFrameArrived()`がブロックされる。
* デリゲートは、同期処理を想定している。そのため、デコード処理に時間がかかり、スレッドをブロックすると、容易にフレームドロップが発生する。
* もしここで、ブロックを回避するために`async void`を使用すると、デリゲートの完了を待てないので、ピクセルバッファへのアクセスは危険にさらされる。

このような理由で、FlashCapでは、ある程度安全に操作できる、標準のフレームプロセッサ群を使用するようになっています。では、カスタムフレームプロセッサを実装する利点がどこにあるのでしょうか？

それは、きわめて高度に最適化された、フレームと画像データの処理を実装できることです。例えば、ピクセルバッファは効率よく作られていますが、必ず使用しなければならないわけではありません。（`Capture()`メソッドの呼び出しは任意です。）引数によって、生の画像データへのポインタとサイズが与えられているため、画像データに直接アクセスすることは可能です。そこで、あなた独自の画像データ処理を実装すれば、最速の処理を実現する事が出来ます。


----

## 制限

* Video for Windowsでは、プログラムで「ソースデバイス」を選択することはできません。VFWの論理構成は:
  1. VFWデバイスドライバ(常に1つのドライバのみ、最新のWindowsではデフォルトのWDMデバイス): `ICaptureDevices.EnumerateDevices()` がこのデバイスを列挙します。
  2. ソースデバイス（本当のカメラデバイス）に対応する各ドライバ。しかし、プログラマブルに選択することはできません。
     複数のカメラデバイスが検出された場合、自動的に選択ダイアログが表示されます。


----

## 自分でビルドする

FlashCapは、ビルド環境をクリーンに保っています。
基本的に、Visual Studio 2022の.NET開発環境がインストールされていればビルド出来ると思います。
（WPF, Windows Formsのオプションは追加してください。これらはサンプルコードのビルドに必要です）

1. このリポジトリをクローンします。
2. `FlashCap.sln`をビルドします。
   * `dotnet build` でビルドします。
   * または、`FlashCap.sln`をVisual Studio 2022で開き、ビルドします。

注意: FlashCap自体は、.NET SDKを持つLinux環境でもビルドできるはずですが、サンプルコードにWindowsに依存する実装があるため、
開発環境にWindowsを想定しています。

プルリクエストを歓迎します! 開発は`develop`ブランチ上で行って、リリース時に`main`ブランチにマージしています。
そのため、プルリクエストを作る場合は、`develop`ブランチからあなたのトピックブランチを切って下さい。

### V4L2を未対応のプラットフォームに移植する

V4L2はLinuxのイメージキャプチャ標準APIです。
FlashCapはV4L2に対応していて、これによりLinuxの様々なプラットフォームで動作します。以下に対応プラットフォームを挙げます:

* i686, x86_64
* aarch64, armv7l
* mipsel
* loongarch64 (broken)

ここに挙げた対応プラットフォームは、単に私やコントリビューターが動作確認出来た、つまり現実のハードウェアを持ち合わせていて、
FlashCapを使って実際にカメラのキャプチャに成功したものです。

それでは、他のプラットフォーム、例えばmips64,riscv32/64,sparc64で動作するか言えば、動作しません。
理由は、以下の通りです:

* 私が動作確認できない: 実際のハードウェアやSBC (Single Board Computer) コンポーネントを持ち合わせていないので、物理的な確認が出来ない。
* .NETランタイム、又はmonoが移植されていない。またはstableな移植が存在しない。

.NETランタイムの問題については、時間が解決する可能性はあります。
そこで、もしFlashCapを未対応のLinuxプラットフォームに移植するつもりがあるのであれば、
概要を示すので参考にしてください。

* `FlashCap.V4L2Generator` は、V4L2への移植に必要な相互運用ソースコードを自動生成するためのジェネレータです。
  このプロジェクトは、[Clang](https://clang.llvm.org/) が出力するJSON ASTファイルを使用して、
  V4L2のヘッダファイルから、正しいABI構造を厳密に適用したC#の相互運用定義ソースコードを生成します。
* 従って、まずターゲットとするLinuxのABIに対応したClangが必要になります。
  この理由により、安定的なABIが定まっていない環境に移植することはできません。
  * Clangのバージョンは、13,11,10を検証しています。これ以外のバージョンでもビルドできる場合があります。
    検証したところ、JSON ASTの出力方法に違いがある場合があるようです。
* 同様に、`FlashCap.V4L2Generator` を動作させるために、ターゲットとするLinuxで動作するmono又は.NETランタイムが必要です。
  * ターゲットLinuxがDebian系の移植であれば、これらは `apt` パッケージなどから入手可能かもしれません。
    `sudo apt install build-essential clang-13 mono-devel` などでインストール出来れば、可能性が高まります。
  * Linuxの安定的なビルド環境を準備するために、qemuを使用した仮想マシンの構築を強く推奨します。
    この目的のために、 `qemu-vm-builder/` ディレクトリに、環境構築用の自動化スクリプトを配置しています。
    スクリプトを参照して、あなたのターゲットとなるビルド環境を構築できるように、スクリプトを追加してください。
    スクリプトが追加されれば、我々もFlashCapの更新時に相互運用ソースコードのビルドが可能になります。
  * FlashCapの公式のビルド環境は、Debianの公式インストーラーを用いています。
    Debianのサイトから、 `netinst` ISOイメージをダウンロードして、必要な仮想マシンを生成しています。
  * Debianを使わない場合や、Debianのバージョンが一致しない場合は、生成される相互運用ソースコードに手動で修正を行う必要があるかもしれません。
* [#100](https://github.com/kekyo/FlashCap/issues/100) の取り組みも参考になると思います。

最初に、 `FlashCap.V4L2Generator` をビルドする必要があります。
ターゲットのLinux環境で.NET SDKが使用できない場合は、monoの `mcs` を使ってコードをコンパイルする `build-mono.sh` を使用して下さい。

その後、大まかな手順は、 `dumper.sh` というスクリプトに示されているので、
内容をターゲットの環境に合わせて書き換えて下さい。

`FlashCap.V4L2Generator` が生成したソースコードは、 `FlashCap.Core/Internal/V4L2/` に配置されます。
これを使用するには、 `NativeMethods_V4L2.cs` のタイプイニシャライザの `switch` 文に、
新しいプラットフォームの分岐を加えて下さい。

```csharp
switch (buf.machine)
{
    case "x86_64":
    case "amd64":
    case "i686":
    case "i586":
    case "i486":
    case "i386":
        Interop = IntPtr.Size == 8 ?
            new NativeMethods_V4L2_Interop_x86_64() :
            new NativeMethods_V4L2_Interop_i686();
        break;
    case "aarch64":
    case "armv9l":
    case "armv8l":
    case "armv7l":
    case "armv6l":
        Interop = IntPtr.Size == 8 ?
            new NativeMethods_V4L2_Interop_aarch64() :
            new NativeMethods_V4L2_Interop_armv7l();
        break;
    case "mips":
    case "mipsel":
        Interop = new NativeMethods_V4L2_Interop_mips();
        break;
    case "loongarch64":
        Interop = new NativeMethods_V4L2_Interop_loongarch64();
        break;

    // (ここに新しい移植を加えます...)

    default:
        throw new InvalidOperationException(
            $"FlashCap: Architecture '{buf.machine}' is not supported.");
}
```

あとは、神に祈ります :)
Avaloniaのサンプルコードを使用して確認すると良いでしょう。
Avaloniaが動作しない環境の場合は、OneShotサンプルコードで試した後、
これを拡張して連続したビットマップを保存して確認する方法もあります。

これで成功したら、PRを歓迎します。

このプロセスで生成されたコードは、他のプラットフォームとほぼ同一のコードと言えるため、
私が直接ハードウェアで検証出来ていませんが、恐らくPRを受け入れることが出来るでしょう。
以下の情報も提供してください（ドキュメントに記載されます）:

* ターゲットの物理マシン製品名
* キャプチャユニットやカメラの製品名
* これらの接続方法（例えばUSB接続・PCIe接続・内臓カメラなど）
* 一般的な小売り業者から入手出来ない場合は、具体的な入手先
* どうしても解消できなかった制約がある場合の説明（例えば特定の映像特性が動かないなど）

TIPS: なぜV4L2Generatorが必要になるかというと、.NET相互運用機能で想定されている各種デフォルトは、
Windows環境に最適化されていて、ターゲットのABIと互換性がないからです。


----

## 貢献

FlashCapへの大きな貢献をして頂いた方のリストです。ありがとうございます。

* Yoh Deadfall ([@YohDeadfall](https://github.com/YohDeadfall)) : Mac OSX AVFoundation APIへの移植
* Felipe Ferreira Quintella ([@ffquintella](https://github.com/ffquintella)) : Mac OSX AVFoundation APIへの移植
* Ole Ross ([@OleRoss](https://github.com/OleRoss)) : Windows Media Foundation APIへの移植
* Roman Ondráček ([@Roman3349](https://github.com/Roman3349)) : デバイス制御APIの追加

## License

Apache-v2.


----

## 履歴

* 1.14.0:
  * LinuxでPipeWireを使ったカメラ撮影に対応しました。PipeWireに直接接続できるほか、制限された環境でのアプリでもCamera Portal経由でカメラの利用許可を得て撮影できます。 [#190](https://github.com/kekyo/FlashCap/issues/190) [#191](https://github.com/kekyo/FlashCap/pull/191)
  * `IAsyncEnumerable<T>`を使えるターゲットに、デバイスを非同期に列挙する`EnumerateDescriptorsAsync()`と`GetDescriptorsAsync()`を追加しました。LinuxでPipeWireのカメラを列挙するには、この非同期APIを使います。V4L2のカメラも一覧に含まれます。
  * Linuxでカメラの列挙時に必要な権限やライブラリが不足していても、ほかの方式で利用できるカメラを取得できるようになりました。
  * PipeWireでの撮影中も、明るさや露出など、カメラが対応する設定を読み書きできます。Avaloniaサンプルでもこれらの設定を変更できます。
  * 同じカメラへの操作が重なると、非同期ロックを待ったまま処理が完了しないことがある問題を修正しました。
* 1.13.0:
  * デバイス制御APIを追加 [#185](https://github.com/kekyo/FlashCap/pull/185)
  * V4L2デバイス（アナログビデオキャプチャ）のフォーマットが正しく取得できない場合がある問題を修正 [#187](https://github.com/kekyo/FlashCap/pull/187)
  * V4L2デバイス喪失時にスレッドが高負荷となる問題を修正 [#188](https://github.com/kekyo/FlashCap/pull/188)
  * DirectShowデバイス特性の列挙が正しく行われない場合があったのを修正 [#189](https://github.com/kekyo/FlashCap/pull/189)
  * AOTビルドで発生するIL2026の問題を修正 [#183](https://github.com/kekyo/FlashCap/issues/183)
* 1.12.0:
  * Windowsにおいて、Media Foundation APIに対応しました [#180](https://github.com/kekyo/FlashCap/pull/180) .
  * .NET 10.0アセンブリを追加。
* 1.11.0:
  * Mac OSXのAVFoundation APIに対応しました [#45](https://github.com/kekyo/FlashCap/issues/45) 。
    移植ステータスにはまだ残件があるため、引き続き、協力を募集します。
  * .NET 9.0アセンブリを追加。
* 1.10.0:
  * NV12フォーマットのトランスコードに対応しました。 [#132](https://github.com/kekyo/FlashCap/issues/132)
  * バッファプーリングに対応しました。 [#135](https://github.com/kekyo/FlashCap/issues/135) [#138](https://github.com/kekyo/FlashCap/issues/138)
  * 非同期ロックが待機する場合に、キャンセル要求がリークする事があるのを修正しました。 [#142](https://github.com/kekyo/FlashCap/issues/142)
  * V4L2で、x86_64やaarch64のような64/32ユーザーランド混在環境で、使用すべき相互運用ライブラリを誤って選択する事がある問題を修正しました。 [#43](https://github.com/kekyo/FlashCap/issues/43)
  * V4L2で、`StartAsync()`と`StopAsync()`を繰り返すと、フレームが発生しないくなる事がある問題を修正しました。 [#124](https://github.com/kekyo/FlashCap/issues/124)
  * V4L2で、デバイスや特性が列挙されない場合がある問題を修正しました。 [#126](https://github.com/kekyo/FlashCap/issues/126) [#127](https://github.com/kekyo/FlashCap/issues/127)
  * (もしかしたら、loongarch64はデグレードしているかもしれません。PRを歓迎します。参考: [#144](https://github.com/kekyo/FlashCap/pull/144))
* 1.9.0:
  * loongarch64 Linuxに対応しました [#100](https://github.com/kekyo/FlashCap/issues/100)
* 1.8.0:
  * .NET 8.0 SDKに対応しました。
  * トランスコードの変換マトリックス係数が一部誤っていたのを修正 [#107](https://github.com/kekyo/FlashCap/issues/107)
* 1.7.0:
  * DirectShowデバイスでプロパティページを表示出来るようになりました [#112](https://github.com/kekyo/FlashCap/issues/112)
  * `TranscodeFormats` 列挙型を使用して、BT.601, BT.709, BT.2020変換を指定できるようにしました [#107](https://github.com/kekyo/FlashCap/issues/107)
  * BlackMagic社固有のYUYVフォーマットに対応しました [#105](https://github.com/kekyo/FlashCap/issues/105)
  * いくつかのメソッド/関数は `Obsolete` としてマークされています。警告に従って変更してください。
  * .NET 8.0 RC2に対応しました。
* 1.6.0:
  * V4L2で一部のフォーマットが列挙されない問題を修正しました。
  * 未対応のフォーマットを暗黙に除外しないで、`PixelFormats.Unknown` として可視化されるようにしました。
  * 依存するF#パッケージを5.0.0にダウングレードしました。
* 1.5.0:
  * 簡単にイメージを一枚だけ撮影する、 `TakeOneShotAsync()` メソッドを追加し、対応するサンプルプロジェクトを追加しました。
  * Avaloniaサンプルコードで、FPSと撮影したイメージの情報をリアルタイムに表示するようにしました。
* 1.4.0:
  * 非同期メソッドにおいて、`CancellationToken`を指定できるようにしました。
  * `Start`と`Stop`を非同期処理に対応させました。
  * 暗黙に非同期操作が要求される箇所 (Async-Over-Sync) を修正しました。
  * V4L2において、キャプチャデバイスを再度開くと`ArgumentException`が発生する不具合を修正しました [#9](https://github.com/kekyo/FlashCap/issues/9)
  * Avaloniaサンプルコードで、デバイスと特性の切り替えが出来るようにしました。
* 1.3.0:
  * F#向けのAPIを公開する `FSharp.FlashCap` パッケージを追加。
* 1.2.0:
  * `AsObservableAsync()`で、Reactive Extensionに対応しました。
* 1.1.0:
  * ピクセルバッファプーリングの実装をFrameProcessorの基底クラスに移動しました。
  * CaptureDeviceでIDisposableが実装されていないのを修正。
* 1.0.0:
  * Reached 1.0.0 🎉
  * V4L2のmiplel環境をサポート。
  * 予定していた全ての環境でテストを行いました。
  * WPFのサンプルプロジェクトを追加しました。
  * サンプルプロジェクトでgraceful shutdownを反映させました。
* 0.15.0:
  * V4L2関係のブリッジコードの書き換えを完了し、i686でのV4L2の動作を修正した。
  * 完全非同期動作にしたため、net20のサポートを廃止。
  * `OpenAsync`に`maxQueuingFrames`を指定できるように変更しました。
* 0.14.0:
  * 内部フレームプロセッサで、フレーム到達ハンドラがDispose処理中に暗黙のデッドロックを起こした場合の問題を回避するようにしました。
* 0.12.0:
  * Openメソッドにトランスコードフラグを指定するオーバーロードを追加。
  * 内部フレームプロセッサの安全なシャットダウンを実装しました。
  * トランスコーディングにプロセッサカウントを適用。
  * タイムスタンプの計算コストを削減し、リソースの少ない環境にも対応。
  * `FrameIndex`プロパティを追加。
* 0.11.0:
  * `PixelBufferScope` を追加し、ピクセルバッファを早期に解放することが出来るようにした。
  * `IsDiscrete` を追加し、デバイスによって定義された画像特性かどうかを判別出来るようにした。
  * 様々なデバイスとコンピューターで動作検証を行い、不具合を修正。
* 0.10.0:
  * フレームプロセッサを実装し、より使いやすく、拡張性のあるフレーム/ピクセル取得方法を実装できるようにしました。
  * イベントベースのインターフェイスを削除し、コールバックのインターフェイスを追加しました。
  * net35/net40 プラットフォームでサポートする非同期メソッドを追加しました (公式の非同期パッケージが必要です)。
  * net461 以上のプラットフォームでサポートする ValueTask非同期メソッドを追加しました (公式の非同期パッケージが必要です)。
  * 同期と非同期のメソッドを完全に分離しました。
  * インターフェース型を削除しました。
  * mono-linux環境でランダムに例外が発生するのを修正。
  * (1.0.0までもうすぐです)
* 0.9.0:
  * Linux V4L2に対応しました 🎉
* 0.8.0:
  * フレームレート計算を改善しました。
  * より簡単に画像を撮影できるメソッド `CaptureOneShot` を追加しました。
  * ビデオ特性のインターフェイスを変更しました(フレームレートとピクセルフォーマット関連。V4L2の実装を反映)。
* 0.7.0:
  * DirectShowで無効なビデオフレームを送信するビデオデバイスをかわす機能を改善しました。
  * 32bit環境でRtlCopyMemoryのエントリポイントが見つからない問題を修正しました。
  * LimitedExecutorクラスを追加しました。
* 0.6.0:
  * DirectShowデバイスをサポート 🎉
  * STAスレッドを分離して使用するVFWの安定性を向上させました。
* 0.5.0:
  * netstandard1.3を再有効化しました。
  * より便利なメソッドとインタフェースを追加しました。
  * VFWで無効なビデオフレームを送信するビデオデバイスをかわす機能を改善しました。
  * メディアタイプ構造へのアクセスの不具合を修正しました。
* 0.4.0:
  * DirectShow APIを使用した実装 (ただし、まだ作業中なので、このバージョンは無効です)
  * バッファの取り扱いを改善しました。
  * フレーム到着イベントでのアロケーションを廃止。
  * 到着した画像が jpeg/mjpeg の場合、トランスコードされたデータが不正になるのを修正。
  * VFWホストウィンドウが本当にデスクトップ領域外にある場合、フレーム到着イベントを呼び出さないように修正しました。
* 0.3.0:
  * 共通のデバイス列挙を実装。
  * サポートデバイスの特性列挙を追加。
  * DirectShowとV2L2の為に、インターフェイスメンバーのブラッシュアップ。
* 0.2.0:
  * YUV変換式をMSの技術論文に準拠させました。
  * PixelBufferをスレッドセーフにしました。
* 0.1.10:
  * 平行変換時のスキャッターの高さを増加させました。
  * height modがない場合の変換オーバーランを修正しました。
* 0.1.0:
  * 初期リリース。
