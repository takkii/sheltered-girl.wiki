### 仕様


- [x] アルファベット27文字すべてオプションで作る。

※（全27種類） → 現在(2020/6/3)、残り9種類 → 全27種類オプション完成。

- [x] オプションがないときに違うオプションを選択してください → 表示しない
- [x] テスト項目をもう少し詳細にしていく → ファイルごとにセットする
- [x] RubyGemsにMITライセンスでOSS活動の集大成、GitHubにsponsorから寄付ができるように設置。
- [x] benchmark.rbを削除。minitest/benchmarkで計測。ミニテストランナーで確認するように変更。
- [x] RubyGemsから削除
- [x] ミニテストランナーを設置 → 自作プログラムを一体化する(バージョンは限定的)
- [x] 短絡を設置 → 自作プログラムを一体化する(バージョンは限定的)
- [x] GitHub Actions、Ruby CI + PR時テストを走るようにした。simplecovもセット。
- [x] GitHub package、bmiプロジェクトをGemfileに追加。適宜コメント化。

#### v1.2.6

```markdown
# 依存ライブラリを分離、機能を使うときに別途インストール願います。
feedjira
httparty
minitest-reporters
nokogiri
pycall
rake
rspec
rubocop
ruby-debug-ide
ruby-prof
solargraph
test-unit
twitter
```

#### 依存ライブラリインストール

> gem install feedjira httparty minitest-reporters nokogiri pycall rake rspec rubocop ruby-debug-ide ruby-prof solargraph test-unit twitter

※ 依存するのは自作ライブラリのみにします。

#### [ 更新 ]

```markdown
・ tenji、tenji_log、romaji、katakanaを追加

# log/tenji_*.txt

・ ギリシャ文字で1～10までの順

1番目 a
2番目 b
3番目 g
4番目 d
5番目 e
6番目 z
7番目 t
8番目 c
9番目 i
10番目 k
```

_※ 仕様が変われば更新。_

### GitHub zinbeijett repo developments Start before,

_Project install Example_

```markdown
    bundle install

    bundle install --path .bundle
    (use bundle exec command need.)
```

_All Test Run_

```markdown
    bundle exec ruby mini_test_runner.rb
    ( ruby version 2.x.x need,use refinements methods. )

    bundle exec ruby unit_test_runner.rb

    rspec

    bundle exec rake
```

_GitHub: zinbeijett (latest)_

```markdown
   git clone https://github.com/takkii/zinbeijett.git

   cd zinbeijett

   gem build zinbeijett.gemspec

   gem install zinbeijett-1.1.8.1.gem
   ※ zinbeijett-○.○.○.gemはビルドされたバージョンを参照
   
   Ruby_VERSION
   rbenv インストール 3.0.0 2.7.2 動作 ○
   homebrew インストール 3.0.0 動作 ○
   
   rbenvのruby-3.0.0でpycallがgcc-10を見つけられず
   no such file directoryを示すならば、
   
   cd /usr/local/Cellar/gcc
   ln -s 10.2.0_1 10.2.0
   
   gem install pycall
   シンボリックリンクを貼ると通るようになる
```

_RubyGems: zinbeijett (Stable)_

```markdown
    gem install zinbeijett
```

_zinbeijett、engine、tenji、romaji、tenji_log or shell in project_

```markdown
    zinbeijett バージョン情報 ライセンス情報 ヘルプ情報 スタートページ

    engine 全文検索(=~) 全文検索(match) AND検索 NOT検索 OR検索 メールアドレス検索 GC表示 文字列カウント 作成者情報 

    カレンダー(今の暦) カレンダー(指定した暦) タイトル表示(RSS) サマリー表示(feedjira) タイトル表示(feedjira) 
    
    drubyレシーバ drubyライター(データ送り) バージョン情報 形態素解析 わかち書き わかち書き&ワードカウント

    つぶやきツール ログがとれるつぶやきツール 全文検索(match)の結果をログ書き出し ハッシュ値で暗号化   

    twitterへ投稿 TwitterのTL取得 サイコロを6回転がす ローマ字から点字出力　ローマ字から点字出力(ログ記録)

　　　　　　　　点字からローマ字出力　点字からカタカナ出力　ランナー（ローマ字、カタカナ）でまとめて出力

    speak zinbeiw複製(雨音からreader移植)
```

[tubuyaki](https://github.com/takkii/tubuyaki) | [tubuyaki_gui](https://github.com/takkii/tubuyaki_gui) | [Twitter_tweet](https://github.com/takkii/Twitter_tweet)

```markdown
   ・ Ruby/Tkが動く環境が必要です。

   ・ UNIXであれば、
     gem install tk
     をします。tcl/tkがインストールされていれば入ります。
     
   ・ rbenvでtcl/tkを指定してビルドする方法もあります。
   
   ・ RubyGemsからTwitterを、
     gem install twitter
     などでインストールする必要があります。
```

_環境構築_

```markdown
設定例

$HOME/yml/setting.yml

上記ディレクトリになるように配置してください。
```

_setting.ymlの設定_

```markdown
consumer_key: "登録したカスタマーキー"
consumer_secret: "登録したカスタマーシークレットキー"
access_token: "登録したアクセストークン"
access_token_secret: "登録したアクセストークンシークレットキー"
```

[mecab_ruby_keitaiso](https://github.com/takkii/mecab_ruby_keitaiso)

```markdown
   ・rice、suihan、komeシェルをengineに取り込みました。
 
    ※zinbeijettのhelpオプションで使い方を確認しましょう。
 
   ・まずリンクから、mecab、mecab-ruby、nattoの環境構築をしましょう。

    ※ 環境構築ができてないと動作しません。
```

[インストールエラー対処「Qiita記事」](https://qiita.com/takkii/items/af8b76ce4b3c591d86ab)

```ruby
   zinbeijett users.

   $ gem install pycall

   $ env PYTHON_CONFIGURE_OPTS='--enable-shared' pyenv install 3.9.9

   → Python 3.9.9 already install N/ Still install Y/

   ※ わからないときはとりあえずYを選びます...
```

_百人一首、検索例_


<s>git clone https://github.com/takkii/zinbeijett.git</s>

<s>cd zinbeijett</s>

```markdown
engine -h 花の色は
```

### 点字変換

```markdown
tenji A I U E O
o-
--
--
o-
o-
--
oo
--
--
oo
o-
--
-o
o-
--
tenji KA KI KU KE KO
o-
--
-o
o-
o-
-o
oo
--
-o
oo
o-
-o
-o
o-
-o
tenji SA SI SU SE SO
o-
-o
-o
o-
oo
-o
oo
-o
-o
oo
oo
-o
-o
oo
-o
tenji TA TI TU TE TO
o-
-o
o-
o-
oo
o-
oo
-o
o-
oo
oo
o-
-o
oo
o-
tenji NA NI NU NE NO
o-
--
o-
o-
o-
o-
oo
--
o-
oo
o-
o-
-o
o-
o-
tenji HA HI HU HE HO
o-
--
oo
o-
o-
oo
oo
--
oo
oo
o-
oo
-o
o-
oo
tenji MA MI MU ME MO
o-
-o
oo
o-
oo
oo
oo
-o
oo
oo
oo
oo
-o
oo
oo
tenji RA RI RU RE RO
o-
-o
--
o-
oo
--
-o
oo
--
oo
oo
--
-o
oo
--
tenji YA YU YO
-o
--
o-
-o
--
oo
-o
-o
o-
enji WA WO N
--
--
o-
--
-o
o-
--
-o
oo

# 空白区切り解除
```

> 濁点、半濁音、拗音、拗濁音、拗半濁音、未対応です。

#### mini-test

> ruby mini_test_runner.rb

```markdown
~~~~~~~~~~~~~~~~~~~~~~~~~~ mini_test in filename list ~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ minitest file load ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

------------------------ TimeStamp -------------------------

時刻を表示 : 2021年11月13日 : 14時12分54秒 : 土曜日 : 霜月
来年の1月1日まであと : 48日です
令和3年11月13日 : R03.11.13

------------------------ TimeStamp -------------------------

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ minitest file load ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

./mini_test/mini_test_date.rb
./mini_test/mini_test_encode.rb
./mini_test/mini_test_method.rb
./mini_test/mini_test_search.rb
./mini_test/mini_test_sort.rb
./mini_test/mini_test_tenji.rb
./mini_test/mini_test_updown.rb
./mini_test/mini_test_version.rb
./mini_test/test_helper.rb

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ minitest file load ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~ mini_test in filename list ~~~~~~~~~~~~~~~~~~~~~~~~~~


Started with run options --seed 46267

MiniUnitSort
  test_date                                                       PASS (0.00s)

MiniUnitDate
  test_date                                                       PASS (0.00s)

MiniUnitEncode
  test_encode                                                     PASS (0.00s)

TenjiMakerTest
  test_ni_wa_to_ri                                                PASS (0.00s)
  test_ki_tu_ne                                                   PASS (0.00s)
  test_a_hi_ru                                                    PASS (0.00s)
  test_hi_yo_ko                                                   PASS (0.00s)
  test_ki_ri_n                                                    PASS (0.00s)
  test_A                                                          PASS (0.00s)
  test_si_ma_u_ma                                                 PASS (0.00s)

MiniUnitMethod
  test_method                                                     PASS (0.00s)

Search
  test_search                                                     PASS (0.00s)

MiniUnitUpDown
  test_updown                                                     PASS (0.00s)

VersionTest
  test_version                                                    PASS (0.00s)

Finished in 0.00523s
14 tests, 16 assertions, 0 failures, 0 errors, 0 skips
```

> すべてPASSです。テストは通っています。

### romaji + katakana (2021/11/27)

```markdown
git clone git@github.com:takkii/zinbeijett.git

cd zinbeijett

tenji_log A I U E O

ruby romaji_runner.rb
ruby katakana_runner.rb

# CLI Stop is Ctrl+C.
```

> romaji log/tenji_a.txt

```markdown

A

```

> romaji log/tenji_b.txt

```markdown

I

```

> romaji log/tenji_g.txt

```markdown

U

```

> romaji log/tenji_d.txt

```markdown

E

```

> romaji log/tenji_e.txt

```markdown

O

```



※ 50音で引数は最大10まで、逆変換はローマ字とカタカナに対応しました。あと、ランナーを追加しました。

_※ WSL2、Linuxカーネル、MacOSなどUNIX環境を想定しています。Windows環境MSYS2などは空白が返ります。_

![百人一首](https://github.com/takkii/zinbeijett/blob/main/img/hyaku.png)

![百人一首](https://github.com/takkii/zinbeijett/blob/main/img/hyaku2.png)

_UML図 (zinbeijett)_

![zinbeijett_uml](https://github.com/takkii/zinbeijett/blob/main/out/zinbeijett/zinbeijett.png)

#### GitHub Package push (例)

> gem push --key github --host https://rubygems.pkg.github.com/takkii zinbeijett-1.2.5.gem