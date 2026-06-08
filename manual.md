### 環境構築

※ プロジェクトのイラストは、にゃそこん弐です。

> gem install grouse

依存ライブラリを解消することで、rubygems/[sheltered-girl](https://rubygems.org/gems/sheltered-girl)はインストール完了です✅️

_現在バージョン: V4.0.8.2_

#### 仕様 & 実装完了

- [x] アルファベット27文字すべてオプションで作る。
- [x] 全27種類 → 現在(2020/6/3)、残り9種類 → 全27種類オプション完成。
- [x] オプションがないときに違うオプションを選択してください → 表示しないに変更。
- [x] テスト項目をもう少し詳細にしていく → ファイルごとに設定した。
- [x] benchmark.rbを削除。minitest/benchmarkで計測。ミニテストランナーで確認するように変更。
- [x] ミニテストランナーを内包 → 自作プログラムを一体化する。
- [x] 短絡を設置 → 自作プログラムを一体化する。
- [x] 内包版、ミニテストランナーのMini/MiniW | Full/FullWの仕様を策定しました。
- [x] 内包版、短絡の仕様を策定しバージョン情報をミニテストランナーに表示しました。
- [x] 内包版、GitHub package/bmiを取り込みました。
- [x] 内包版、GitHub package/himekuriを取り込み、zella.js/zella.tsを削除しました。
- [x] zinbeijett → sheltered-girl、プロジェクト名が変わりました。
- [x] 内包版、GitHub package/zinbeiのうちzinbeiwのみ取り込みました。
- [x] RubyGemsに再登録(2025/09/09)、sheltered-girlのみ更新していく。
- [x] GitHub/nyasocom_frame, app-maker(private repo)を取り込みました。
- [x] zinbeiw、NumberGameの内部構造を調整し正確な挙動にしました。
- [x] zinbeiw、NumberGameの繰り返す回数制限を20回にしました。
- [x] zinbeiw、WordCount機能が動作していないため削除しました。
- [x] zinbeiwを削除、speakに機能を統合しました。
- [x] warning: already initialized constantの警告文表示を回避しました。
- [x] 短絡に実験的機能tanraku_matchを追加しました。
- [x] speak、Windows環境では動きません。短絡ライブラリで止めてあります。(v4.0.5)
- [x] rubygems/[grouse](https://rubygems.org/gems/grouse)、依存ライブラリを追加しました。(v4.0.6)
- [x] rubygems/grouseに合わせて、sheltered-girlも作り変えheatコマンドに新機能を追加しました。(v4.0.7)
- [x] sheltered-girl、bmi/encoding_styleが重複していたので調整しました。(v4.0.7.1)
- [x] heatコマンド、出力結果を調整しました。(v4.0.7.2)
- [x] sheltered-girlコマンド、リファクタリングしました。(v4.0.7.3)
- [x] bmiコマンド破損。(v4.0.7.4) yanked
- [x] 既存dateライブラリ上書きのため。(v4.0.7.5) yanked
- [x] aqua -rを日付表示機能にしました。bmi機能を元に戻しました。(v4.0.7.6)
- [x] 機能の割り当てを解除しました。-bコマンドに新規機能を開発したら割り当てます。(v4.0.7.7)
- [x] himekuri2、-bコマンドに移植し環境別に割り当てました。(v4.0.7.8)
- [x] 依存ライブラリ、bunlderのバージョンを2.6.x → 4.0.xに更新しました。(v4.0.7.9)
- [x] リファクタリング、riceのWindows不要化、UNIX環境でrice手動インストールとビルド必要あり。(v4.0.7.10)
- [x] リファクタリング、himekuri2ライブラリのrequire PATHを変更と複製ファイルの削除。(v4.0.7.11)
- [x] sheltered-girl、-p/postコマンドを追加、JSONデータをポストします。(v4.0.8)
- [x] リファクタリング、sheltered-girlの-p/postコマンドを調整しました。(v4.0.8.1)
- [x] リファクタリング、heatコマンドのpurplehaze対応とhyokaproject追加。(v4.0.8.2)
- [x] リファクタリングを行いました。(v4.0.8.3)

#### heatコマンドの説明

```ruby
# カスタムフレームワーク情報
heats

# カスタムフレームワークバージョン情報
heats -v

# nyasocom_ossプロジェクトをひな形として生成
heats oss

# nyasocom2プロジェクトをひな形として生成
heats two

# purplehazeプロジェクトをひな形として生成
heats purple

# hyokaprojectプロジェクトをひな形として生成
heats hyoka

# nyasocom_sun_appプロジェクトをひな形として生成
heats app

# nyasocom_ossをプロジェクト名を指定してひな形として生成
heats new 割り当てるプロジェクト名
heats new example

# nyasocom2をプロジェクト名を指定してひな形として生成
heats cook 割り当てるプロジェクト名
heats cook example

# purplehazeをプロジェクト名を指定してひな形として生成
heats create 割り当てるプロジェクト名
heats create example

# nyasocom_pgをプロジェクト名を指定してひな形として生成
heats db postgresql
heats db --pg

# github projectをプロジェクト名を指定してひな形として生成
heat make nyasocom takkii nyasocom_oss
> heats コマンド名 作成するプロジェクト名 GitHubユーザ名 GitHubから複製するプロジェクト名

# github projectをプロジェクト名とブランチ名を指定してひな形として生成
heats branch nyasocom takkii nyasocom_oss main
> heat コマンド名 作成するプロジェクト名 GitHubユーザ名 GitHubから複製するプロジェクト名 指定ブランチ名

# カスタムフレームワークヘルプを出力
heats -h
```

#### 依存ライブラリ一覧

```ruby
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
rinku
sanitize
rice
```

※ ライブラリが見つからないエラー時などに閲覧願います。

#### 依存ライブラリインストール

```ruby
gem install feedjira httparty minitest-reporters nokogiri \
pycall rake rspec rubocop ruby-debug-ide ruby-prof \
solargraph test-unit twitter rinku sanitize rice
```

※ 実行時エラーになっている依存ライブラリをみて、個別にインストールします。

#### himekuri2ビルド

- UNIX限定

> gem install rice

```markdown
# フォルダ移動
cd lib/himekuri2

# 生成
ruby extconf.rb
make

# クリア
make distclean
```

_※ 参照先: [Rice](https://ruby-rice.github.io/3.x/) 3.x_

#### 実行時フォルダ内更新

```ruby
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

#### All Test Run

```ruby
bundle exec ruby ./runner/mini.rb
bundle exec ruby ./runner/full.rb
rspec
bundle exec rake
```

#### 機能一覧

```ruby
sheltered-girl バージョン情報 ライセンス情報 ヘルプ情報 スタートページ JSONデータをポスト

aqua 全文検索(=~) 全文検索(match) AND検索 NOT検索 OR検索 メールアドレス検索 GC表示 文字列カウント 作成者情報 

カレンダー(今の暦) カレンダー(指定した暦) タイトル表示(RSS) サマリー表示(feedjira) タイトル表示(feedjira) 
    
drubyレシーバ drubyライター(データ送り) バージョン情報 形態素解析 わかち書き わかち書き&ワードカウント

つぶやきツール ログがとれるつぶやきツール 全文検索(match)の結果をログ書き出し ハッシュ値で暗号化   

twitterへ投稿 TwitterのTL取得 サイコロを6回転がす ローマ字から点字出力　ローマ字から点字出力(ログ記録)

点字からローマ字出力　点字からカタカナ出力　ランナー（ローマ字、カタカナ）でまとめて出力

speak 入力待ちCLI 修正版zinbeiwを移植 全機能を統合

bmi測定　bmiのライセンス表示(2種類あり、1種類は疑似catコマンド) koyomi 日本時間で表示 来年まであと何日　日めくり数え番号　和暦
```

#### .envの入れ子

```dotenv
# 記入先
consumer_key = ''
consumer_secret = ''
access_token = ''
access_token_secret = ''

# 設定内容
consumer_key = "登録したカスタマーキー"
consumer_secret = "登録したカスタマーシークレットキー"
access_token = "登録したアクセストークン"
access_token_secret = "登録したアクセストークンシークレットキー"
```

```ruby
# あるかも知れないメッセージ
gem install pycall

env PYTHON_CONFIGURE_OPTS='--enable-shared' pyenv install 3.13.13

Python 3.13.13 already install N/ Still install Y/

※ わからないときはとりあえずYを選びます...
```

_百人一首、検索例_

```ruby
aqua -h 花の色は
```

### 点字変換

```ruby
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
tenji WA WO N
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

#### bmi

```ruby
# 例
bmi 101.5 1.75
```

> OverWeight(Lv.2) : 33.1

#### bmi-license -l | license LICENSE.txt

※ 実行前、sheltered-girlプロジェクト直下に移動

```ruby
----------------------- READING LIST -----------------------

The MIT License

Copyright © 2025 Takayuki Kamiyama
Copyright © 2026 Team 'Red Eyes, Black Dragon.'

Permission is hereby granted, free of charge,
to any person obtaining a copy of this software and
associated documentation files (the [Software]),
to deal in the Software without restriction,
including without limitation the rights to use, copy, modify,
merge, publish, distribute, sublicense,
and/or sell copies of the Software,
and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and
this permission notice shall be included
in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED [AS IS],
WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE
OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

----------------------- READING LIST -----------------------
```

#### bmi-license -r | read

```ruby
------------------------- LICENSE --------------------------


Latest license terms are as follows,

The MIT License

Copyright (c) 2024 - 2026 Takayuki Kamiyama

    - 日本語訳 -

    本ソフトウェアおよび関連する文書のファイル
    （以下「ソフトウェア」）の複製を取得した全ての人物に対し、
    以下の条件に従うことを前提に、ソフトウェアを無制限に扱うことを無償で許可します。
    これには、ソフトウェアの複製を使用、複製、改変、結合、公開、頒布、再許諾、
    および/または販売する権利、
    およびソフトウェアを提供する人物に同様の行為を許可する権利が含まれますが、
    これらに限定されません。

    上記の著作権表示および本許諾表示を、
    ソフトウェアの全ての複製または実質的な部分に記載するものとします。

    ソフトウェアは「現状有姿」で提供され、商品性、特定目的への適合性、
    および権利の非侵害性に関する保証を含むがこれらに限定されず、
    明示的であるか黙示的であるかを問わず、いかなる種類の保証も行われません。
    著作者または著作権者は、契約、不法行為、またはその他の行為であるかを問わず、
    ソフトウェアまたはソフトウェアの使用もしくは
    その他に取り扱いに起因または関連して生じるいかなる請求、
    損害賠償、その他の責任について、一切の責任を負いません。

    - English version -

    Permission is hereby granted, free of charge,
    to any person obtaining a copy of this software and
    associated documentation files (the [Software]),
    to deal in the Software without restriction,
    including without limitation the rights to use, copy, modify,
    merge, publish, distribute, sublicense,
    and/or sell copies of the Software,
    and to permit persons to whom the Software is furnished to do so,
    subject to the following conditions:

    The above copyright notice and
    this permission notice shall be included
    in all copies or substantial portions of the Software.

    THE SOFTWARE IS PROVIDED [AS IS],
    WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
    INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
    IN NO EVENT SHALL THE AUTHORS OR
    COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
    DAMAGES OR OTHER LIABILITY,
    WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
    ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE
    OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


------------------------- LICENSE --------------------------
```

#### bmi

```ruby
---------------------------STATUS---------------------------

BMI_VERSION : 1.0.3.2-2026.06.08

Copyright (c) 2024 - 2026 Takayuki Kamiyama

---------------------------STATUS---------------------------
```

※ GitHub package版bmiから移植しました。

#### koyomi

```ruby
時刻を表示 : 2025年09月06日 : 07時09分28秒 : 土曜日
来年の1月1日まであと: 116 日です
令和7年9月6日 : R07.09.06
日めくり数え番号 : 0.2.5-2025.09.06
令和7年9月 : 長月
```

#### koyomi -h

```ruby
----------------------------HELP----------------------------

koyomi

時刻を表示 : 2025年09月06日 : 07時15分29秒 : 土曜日
来年の1月1日まであと: 116 日です
令和7年9月6日 : R07.09.06
日めくり数え番号 : 0.2.5-2025.09.06
令和7年9月 : 長月

koyomi -r

時刻を表示 : 2025年09月06日 : 07時15分29秒 : 土曜日

koyomi -k

来年の1月1日まであと: 116 日です

koyomi -c

令和7年9月6日 : R07.09.06

koyomi -v

日めくり数え番号 : 0.2.5-2025.09.06

koyomi -w

令和7年9月 : 長月

koyomi -z

2025年9月6日 : 土曜日

koyomi -z 2024 4 11

2024年4月11日 : 木曜日

koyomi -t

2025/9/6 : Saturday

koyomi -p

2025/9/6 : Saturday

----------------------------HELP----------------------------
```

※ GitHub package版himekuriから移植しました。

#### minitest

> ruby ./runner/mini.rb

```ruby
Run options: --seed 61721

# Running:

........................bench_equal_algorithm_constant   0.000057        0.000029        0.000040    0.000032        0.000030
.bench_kind_algorithm_constant   0.000038        0.000038        0.000033        0.000035   0.000038
.bench_instance_algorithm_constant       0.000038        0.000026        0.000039        0.000029    0.000026
.............

Finished in 0.094395s, 413.1566 runs/s, 1652.6264 assertions/s.
39 runs, 156 assertions, 0 failures, 0 errors, 0 skips
```

> ruby ./runner/full.rb

```ruby
~~~~~~~~~~~~~~~~~~~~~~~~~~ mini_test in filename list ~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ minitest file load ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

C:/Users/username/GitLab/zinbeijett/mini_test/mini_test_date.rb
C:/Users/username/GitLab/zinbeijett/mini_test/mini_test_encode.rb
C:/Users/username/GitLab/zinbeijett/mini_test/mini_test_method.rb
C:/Users/username/GitLab/zinbeijett/mini_test/mini_test_search.rb
C:/Users/username/GitLab/zinbeijett/mini_test/mini_test_sort.rb
C:/Users/username/GitLab/zinbeijett/mini_test/mini_test_updown.rb
C:/Users/username/GitLab/zinbeijett/mini_test/mini_test_version.rb
C:/Users/username/GitLab/zinbeijett/mini_test/test_helper.rb

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ minitest file load ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~ mini_test in filename list ~~~~~~~~~~~~~~~~~~~~~~~~~~



~~~~~~~~~~~~~~~~~~~~~~~~~~ mini_test in filename list ~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ minitest file load ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

C:/Users/username/GitLab/zinbeijett/mini_unit/mini_unit_benchmark.rb
C:/Users/username/GitLab/zinbeijett/mini_unit/mini_unit_date.rb
C:/Users/username/GitLab/zinbeijett/mini_unit/mini_unit_encode.rb
C:/Users/username/GitLab/zinbeijett/mini_unit/mini_unit_matcher.rb
C:/Users/username/GitLab/zinbeijett/mini_unit/mini_unit_method.rb
C:/Users/username/GitLab/zinbeijett/mini_unit/mini_unit_sort.rb
C:/Users/username/GitLab/zinbeijett/mini_unit/mini_unit_version.rb

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ minitest file load ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~ mini_test in filename list ~~~~~~~~~~~~~~~~~~~~~~~~~~


Run options: --seed 34876

# Running:

....................................bench_equal_algorithm_constant       0.000036        0.000029    0.000030        0.000028        0.000030
.bench_kind_algorithm_constant   0.000054        0.000028        0.000025        0.000025   0.000028
.bench_instance_algorithm_constant       0.000038        0.000027        0.000025        0.000027    0.000026
.

Finished in 0.081147s, 480.6099 runs/s, 1922.4394 assertions/s.
39 runs, 156 assertions, 0 failures, 0 errors, 0 skips
```

> すべてPASSです。テストは通っています。

### romaji + katakana

```ruby
git clone git@github.com:takkii/zinbeijett.git

cd zinbeijett

tenji_log A I U E O

ruby ./runner/romaji.rb
ruby ./runner/katakana.rb

# CLI Stop is Ctrl+C.
```

> romaji log/tenji_a.txt

```ruby

A

```

> romaji log/tenji_b.txt

```ruby

I

```

> romaji log/tenji_g.txt

```ruby

U

```

> romaji log/tenji_d.txt

```ruby

E

```

> romaji log/tenji_e.txt

```ruby

O

```

※ 50音で引数は最大10まで、逆変換はローマ字とカタカナに対応しました。あと、ランナーを追加しました。

#### JSONデータをポストする機能

```markdown
# コマンドプロンプトを想定
cd ~/newworld/json
curl -X POST -H "Content-Type: application/json" -d @data.json http://localhost:1337/datas
```

```markdown
# sheltered-girl -p/post ポストするJSONデータ ポスト先URL
sheltered-girl -p ~/newworld/json/data.json http://localhost:1337/datas
```

_※ sheltered-girl/curlコマンド、結果は同じです。ポストする対象は節度や法令を守ってください。_

> sheltered-girlは無保証です。MITライセンスを守ってください。