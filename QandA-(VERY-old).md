**注: このFAQは2005年時点で旧Wikiに掲載されたものとなり、内容が非常に古く、現状にそぐわない場合があります。**

# FAQより
## Q001 このFAQは他の言語に訳されていますか？
A.   はい。このページの下にフランス語、イタリア語、日本語等
いくつかの翻訳へのリンクがあります。


## Q002 Sylpheedって何？
A.   Sylpheedは電子メールとNetNewsのクライアントです。
GTK+で開発されており、X Window System上で動作します。
以下の事を目指しています。
* 素早い操作
* 洗練されたインタフェース
* 直感的な操作と簡単な設定
* 豊富な機能


## Q003 どこから入手できますか。
A.   <a href="https://sylpheed.sraoss.jp/" rel="nofollow">https://sylpheed.sraoss.jp/</a> から入手できます。
ソースコードをtarballにしたものがあり、リンクを辿ると
RPMパッケージ(RedHat/Mandrake Linux)やdebパッケージ
(Debian/GNU Linux)、SolarisやFreeBSD用があります。

## Q004 誰がSylpheedをつくったの？
A.   山本博之氏(hiro-y at kcn.ne.jp)です。


## Q005 Sylpheedの意味は?
A.   [Official]
「Sylpheed」という名前は、某ゲームやマンガとは関係なく、
空気の精という意味の、「sylph」という単語の派生語のよう
なもの。風のように軽快な動作、空気のように自然な操作感
にしたい、という意味を込めてある。
(<a href="http://www.ascii.co.jp/linux/news/today/article/article440096-000.html)" rel="nofollow">http://www.ascii.co.jp/linux/news/today/article/article440096-000.html)</a>

[Unofficial]
Sylpheed はミススペルであり、正式な綴りが Sylphid である事を
知った時は、もう有名になっていて修正が間に合わなかった。


## Q006 Sylpheedをコンパイルするためには何が必要？
A.   LinuxやFreeBSD, Solarisのような、POSIX互換のUNIX又は
UNIX互換環境で動作します。
開発版(1.9.x)はGTK+ 2.4.0以降、安定版(1.0.x)はGTK+ 1.2.4以降で動作します。
Cコンパイラはgccが必要です。
Sun Cコンパイラでは動作しない事が確認されています。
追加機能を利用する場合、以下のものが必要です。
* Imlib or gdk-pixbuf (内蔵イメージビュアー) (1.0.xのみ)
* libcompface (X-Faceの利用)
* GPGME (GnuPGの利用)


## Q007 どうやってSylpheedを設定するの？
A.   はじめてSylpheedを利用すると、まずメールをどこに保存す
るか訊かれます。指定しない場合は標準の ~/Mail になります。
有効なディレクトリであればどのような場所でも指定できます。


## Q008 アカウントの設定方法は?
A.   Sylpheedを起動して、メニューから&quot;設定&quot;をクリックします。
その中の&quot;新規アカウントの作成&quot;を選び、必要な項目に記入
してください。


## Q009 Sylpheedのメールはどのように保存されますか？
A.   メールはMHやEMHの利用する、MH形式で保存されます。
Maildir方式とmbox方式にはまだ対応していません。
mbox形式のファイルをインポートしてSylpheedで利用する事は
できます。(Q038を参照)


## Q010 Sylpheedではいくつのアカウントを利用できますか。
A.   無制限です。限界はコンピュータに依存します。


## Q013 Sylpheedはメールの振り分けができますか？
A.   はい。メニューの設定 -&gt; 全般の設定 -&gt; 振り分けで設定できます。


## Q014 SylpheedはIMAP mailを扱えますか？
A.   <del>IMAP4はまだ作成中の機能ですが。IMAPメールを読んだり、フォルダを作成する事はできます。IMAPが完全に動作するまでの最善の方法は、fetchmailを利用してISPのIMAPサーバにアクセスする事です。</del>

A.   はい。通常のローカルフォルダと同様にメールの読み書きが行えます。

## Q015 SylpheedはUNIXのローカルメールボックスを利用できますか？
A.   はい。受信操作でローカルメールボックスを取得するように設定することができます。
設定メニューから「全般の設定」を選択し、「受信」タブをクリックし、「ローカルスプールから取り込む」をチェックし、「スプールのパス」を適切に設定してください。
スプールのパスはOSに依存しますが、/var/mail/USERIDあるいは/var/spool/mail/USERIDであることが多いでしょう。


## Q016 SylpheedはIPv6を扱えますか？
A.   はい。IPv6に完全に対応しています。


## Q017 メールやニュースサーバのために、特別のアドレスやポートを設定できますか？
A.   アカウント毎に各サーバに対してポートやアドレスを指定可能です。


## Q018 どのようにすれば私の言語で表示できますか？
A.   言語に合わせて、LANG, LC_CTYPE, LC_MESSAGES のような、
環境変数の設定が必要です。普通はLANGかLC_ALLを利用します。


## Q019 SylpheedはGPGのような暗号化をサポートしていますか？
A.   はい。GPGを用いてPGP/MIMEに対応しています。署名、暗号化、署名の検証、復号化を行うことができます。


## Q020 SylpheedはどのようにしてMIMEタイプをチェックしますか？
A.   Sylpheedはmime.typesファイルの定義に従ってMIMEタイプのチェックを行います。


## Q021 SylpheedはHTML形式のメールを書けますか？
A.   否。この話題について議論を行いましたが、HTMLメールは求められていないという結論でした。
もし、本当にHTMLが必要ならばWebpageを電子メールに添付できます。<del>また、いくつかのパッチはより良いHTML処理を提供します。これらのパッチはSylpheedのパッチページ(このページの下部を参照)より入手できます。</del>


## Q022 Sylpheedはアドレス帳より名前の補完を行えますか?
A.   はい、&quot;don&quot;から始まる名前を捜す場合、&quot;don&quot;と(引用符無しで)
タイプし、TABキーを押します。&quot;don&quot;がアドレス帳の中に1つだけ
の場合、正しい名前が示されます。Donald Duck, Don Johnsonのよ
うに複数存在する場合は名前を選択ためにドロップダウンリストが
現われます。&quot;don.giovanni@maffia.org&quot;のおうな&quot;&quot;don&quot;から始ま
る電子メールアドレスも表示されます。


## Q023 素晴らしい、しかしTABキーを押すとエラーメッセージが出ます。
A.   名前補完の機能を利用する場合、名前がアドレス帳の中にある
必要があります。名前が無い場合、Sylpheedは補完できません。


## Q024 標準のフォントは好きではないので変更できませんか？
A.   メニューの設定 -&gt; 全般の設定 の &quot;表示&quot; タブより変更できます。


## Q025 メールのカラムが多すぎる!!
A.   メニューの 設定 -&gt; 全般の設定 の中の &quot;表示&quot; タブの中にある
&quot;サマリの表示項目を設定&quot; を押してください。出てくる画面が、
表示あるいは省略できる全てのオプションです。


## Q026 標準以外のエディタでメールを書けますか？
A.   メニューの 設定 -&gt; 全般の項目 の中にある &quot;その他&quot;タブで
設定できます。もし、viやemacsのようなコマンドラインエディ
タを利用したい場合、シェルを -e オプションつきて起動して
下さい。
<pre> 例: rxvt -e vi %s</pre>


## Q027 Sylpheedはスレッド形式の表示オプションがありますか？
A.   はい。サマリメニューから&quot;スレッド表示&quot;を選ぶか、Ctrl+Tで
スレッド表示をオンオフできます。


## Q028 メールを保存するために複数のサブフォルダを作成できますか？
A.   もちろん、問題無い。


## Q029 Sylpheedは何故速いの?
A.   常に処理速度を意識しながら設計・実装を行っているからです。しかし、私はこれでもまだまだ遅いと思っています。


## <del>Q030 どこで最新のパッチを入手できるの？</del>
A.   <del>The Sylpheed Patch homepage: <a href="http://www.teledix.net/sylpheed/" rel="nofollow">http://www.teledix.net/sylpheed/</a> </del>


## Q031 Sylpheedのパッチやバグ報告、意見を送りたいんだけど。
A.   他の人と交流するためにSylpheedメーリングリストに加入しましょう。
<a href="http://sylpheed.sraoss.jp/" rel="nofollow">http://sylpheed.sraoss.jp/</a> より加入できます。
日本語と英語のメーリングリストがあるので、好きな方を選んでください。IRCの #Sylpheed チャンネル<del>(日本語)</del>でもOKです。<del>もし、パッチをつくっていて、世界に公開したいのならば、Sylpheed Patch homepageの管理者sylpheed@thewildbeast.co.ukに(英語で)連絡してください。</del>


## Q032 何故Sylpheedは私のメールを送信しない？
A.   送信のためには、最低一つのアカウントを作成する必要があります。
(LANでローカルなメールボックスのみ利用する場合は暗黙の了解)


## Q033 インタフェース部分の文字のサイズを変更するには?
A.   ~/.gtkrc か ~/.gtkrc.mine(~/.gtkrcで読み込まれる)で、GTK+のフォントを設定すれば良い(1.0.xの場合)。

例:

```
     style "default"
     {
       font =
       "-adobe-helvetica-medium-r-normal--12-*-*-*-*-*-iso8859-1"
     }
     widget_class "*"        style "default"
```


A.   ~/.gtkrc-2.0でフォントを設定する。

例:
<pre>     gtk-font-name = "Kochi Gothic 12"</pre>

Windowsの場合は、%userprofile%\application Data\sylpheed\gtkrcを作成して、以下のように記述する。

```
    style "font" {
    font_name = "MS UI Gothic 14"
    }
    
    class "*"; style "font"
```



## Q034 私は ISO-8859-1 を指定したのだけど、メールを送った際に、Content-TypeヘッダがUS-ASCIIになってしまった。
A.   ISO-8859-1 の文字(&gt;= 0x80)が本文に使われていない場合、Sylpheedは自動的に文字コードをUS-ASCIIとしてヘッダに設定します。


## <del>Q035 どうして自動改行は働いていないように見えるの?</del>


## Q036 どこでこのSylpheed FAQの最新版を得られますか?
A.   <a href="http://nlpagan.net/sylpheedfaq.htm" rel="nofollow">http://nlpagan.net/sylpheedfaq.htm</a> で英語版のFAQがメンテナンスされています。そして他の言語のFAQのリンクもあります。


## Q037 Sylpheedは送信控えにメールを保存するが、これを止める事ができるか?
A.   メニューの 設定-&gt;全般の設定-&gt;送信 にある&quot;送信したメッセージを送信控に保存する&quot;のチェックボックスを外してください。


## Q038 mbox形式のメールをSylpheedのMHメールフォルダにインポートできますか？
A.   はい、メールを入れたいフォルダを作成あるいは選択してファイルメニューより&quot;mboxファイルをインポート&quot;を選択してください。


## Q039 procmailを使って、私のMH形式のメールをソートする事ができますか?
A.   可能です。詳細はprocmailのマニュアルを見てください。


## Q040 パッチをダウンロードした後、どうやって利用したら良いのですか?
A.   パッチをsylpheedのディレクトリにコピーします。
パッチを適用します:
<pre> % patch -p0 &lt; some.patch</pre>
gzipで圧縮されている場合は:
<pre> % gzip -dc some.patch.gz | patch -p0</pre>
./autogen.sh を実行してから、(/usr/localにインストール
したくないなら) ./config.cache ファイルを消去します.
./configure を適切なオプションで実行し、makeします。
(説明はSylpheed patches pageにあります)


## Q041 Sylpheedでのキー設定(hot-keys)を変えるのはどうすればいいの?
A.   その方法は非常に単純です。例えば Ctrl-Y で送信待機中のメールを
送信するように設定したい場合、メニューの&quot;メッセージ&quot;をクリック
して、マウスを &quot;送信待機中のメッセージを送信&quot; にあわせて下さい。
そして、Ctrl-Y を押すと、それがメニューに表示されます。既に
Ctrl-Y に何か機能が割当てられていた場合、それは無くなります。
もし、このキー設定を取り除きたい場合は同じようにマウスをあわせ、
&quot;delete&quot; キーを押してください。該当するキー設定が解除されます。
ただしUNIX版sylpheed-2.0からは、デフォルトではこの操作が不可能になっています。
必要な前準備についての詳細はREADME.jaを参照して下さい。


## Q042 マウス無しにウィンドウを閉じられますか?
A.   もちろんですとも!! 全部ではありませんが、ESCapeを押すこ
とにより、アドレス帳やメールのソース(メッセージ-&gt;ソース
を表示)、ヘッダのウィンドウ等を閉じられます。ちょっと試
してみればすぐに見付かるでしょう。


## <del>Q043 Sylpheedをバージョンアップした時、注意する点はありますか?</del>

## Sylpheed FAQの他言語へのリンクです:

* <a href="http://nlpagan.net/sylpheedfaq.htm" rel="nofollow">SYLPHEED FAQ in English(Original FAQ)</a> courtesy of Paul
* <a href="http://www.enseirb.fr/%7Edinh/sylpheed/sylpheed-FAQ-fr.html" rel="nofollow">SYLPHEED FAQ in French</a> courtesy of DINH V. Hoa
* <a href="http://silver.lacmhacarh.gr.jp/sylpheed/sylpheedfaq-ja.htm" rel="nofollow">SYLPHEED FAQ in Japanese</a> courtesy of WAKAI &quot;SilverRain&quot; Kazunao
* <a href="http://beatles.cselt.it/%7Emau/sylpheed/sylpheedfaq.html" rel="nofollow">SYLPHEED FAQ in Italian</a> courtesy of Maurizio Codogno
* <a href="http://www.synconet.de/privhome/rs/sylpheed_faq.html" rel="nofollow">SYLPHEED FAQ in German (HTML-Version)</a>
or <a href="http://www.synconet.de/privhome/rs/sylpheed_faq.txt" rel="nofollow">the german text-only</a> version, both courtesy of Ralf Schiffers.

A Greek FAQ is underway...
<a href="http://sylpheed.sraoss.jp/" rel="nofollow">To the sylpheed website</a>

