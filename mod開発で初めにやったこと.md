# 開発環境の構築
事前にこれをやればOK
## 依存関係の解決
caMonのビルドには`bin\ref\`以下に下記に挙げるすべてが必要

* IAtsPI.dll
* TR.BIDSSMemLib.rw.dll
* TR.BIDSSMemLib.structs.dll
* TR.SMemCtrler.dll
* TR.SMemIF.dll

[BIDSSMemLibの最新版](https://github.com/TetsuOtter/BIDSSMemLib/releases)とともに配布されているのでそこからコピーする

## 新規プロジェクトの作成
### プロジェクト作成
以下の通り新規作成  
追加>新しいプロジェクト>WPF Custom Control Library(.Net Core)

### 依存周りの設定
追加>プロジェクト参照  
* プロジェクトに下記を追加
  * caMon.IPages
* 参照に下記を追加
  * TR.BIDSSMemLib.structs.dll
  * TR.SMemCtrler.dll
  * TR.BIDSSMemLib.rw.dll
  * IAtsPI.dll

### 不要物の削除
- Themes
  - Generic.xaml

### ページの追加
追加>新しい項目  
ページ(WPF)
```xaml
<Page x:Class="caMon./*projectName*/./*pageName*/"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
      xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
      xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
      xmlns:local="clr-namespace:caMon./*projectName*/"
      mc:Ignorable="d" 
      Title="/*title*/">

    <Viewbox>
        <Grid Background="Black" Height="1200" Width="1920">
            <!-- add something new -->
        </Grid>
    </Viewbox>
</Page>

```

### 内容変更
※意味は全く分かっていない
- CustomControl1.cs  
rename(CustomControl1.cs -> caMonIF.cs)  
```csharp

	public class caMonIF : IPages
	{
		public Page FrontPage => new /*pageName*/(this);

		public event EventHandler BackToHome;
		public event EventHandler CloseApp;

		public caMonIF()
		{

		}

		public void Dispose()
		{
			//throw new NotImplementedException();
		}

		internal void BackToHomeDo() => BackToHome?.Invoke(null, null);
	}
```

## 終わり
後は新しく追加したpageの中の<Viewbox>内<Grid>の中に適当に投げ込んでいけばok