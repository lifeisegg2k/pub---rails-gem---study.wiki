# Ruby、Pythonの、ノード（Node）開発環境の構築
[元文](https://www.44bits.io/ko/post/direnv_for_managing_directory_environment)
## はじめ
コンピュータを使用している環境は大きくグラフィカルユーザーインターフェイス(GUI、Graphical User Interface)とコマンドラインインターフェイス(CLI、Command Line Interface)に分けます。プログラマやシステム管理者は、GUIに劣らずCLI環境を頻繁に使用します。シェルは、コマンドラインから対話的にコマンドを実行できるように支援するプログラムでCLIと同義といっていいほどの地位を持っています。

一般的にシェルを使用している場合は、ユーザーごとに環境が構築されます。バッシュシェルを使用している場合、ログインした時点で`~/.bashrc`、`~/.bash_profile`、`~/.profile`のようなファイルを読み込んで、ユーザーの環境を構築します。シェルをたまに使用する場合には、これらの設定ファイルを利用して必要な環境を構築するために困難がありません。しかし、シェルを使用して、システム管理をはじめ、多数のプロジェクトを管理する場合は、この設定ファイルが複雑になる問題があります。また、このように作成したほとんどの設定は、特定のディレクトリまたはプロジェクトでのみ意味があります。

`direnv`は、まさにこのような問題を解決するためのツールです。`direnv`は、ユーザーが現在位置するディレクトリの`.envrc`ファイルを追加で読み込み、そのディレクトリでのみ必要な設定をロードします。また、ディレクトリから抜け出すとき（可能であれば）が設定をアンロードします。したがって`~/.profile`などのファイルにすべての設定を追い込む代わりのディレクトリごとに必要な設定を定義することが可能になります。

この記事では、`direnv`の使い方とプログラミング言語と組み合わせて使用​​する方法について紹介します。

## direnv開始する
direnvを使用するには、最初にインストールをして、シェルに応じて適宜設定する必要があります。

## インストールと設定
Mac OSを使用する場合、自作アプリを使って簡単にインストールすることができます。
```shell
$ brew install direnv
```
direnvは、主要なLinuxディストリビューションのパッケージでも登録されています。（他のパッケージには、[公式リポジトリの情報を参照](https://github.com/direnv/direnv#from-system-packages)してください）

```shell
## Ubuntu, Debian
$ apt-get install direnv

## Fedora
$ dnf install direnv
```

パッケージマネージャを使用するのは難しい面の[リリースページ](https://github.com/direnv/direnv/releases)からバイナリをダウンロードして使用するか、直接[direnvプロジェクトをコンパイル](https://github.com/direnv/direnv#compile-from-source)して使用することも可能です。

version コマンドに正常にインストールされ確認できます。
```shell
$ direnv version
2.14.0
```
次に、自分が使用しているシェルに該当する内容をシェルの設定ファイルに追加します。direnvは正式にBASH、ZSH、FISH、TCSH、Elvishをサポートします。
```shell
## BASH -> ~/.bashrcの中に下の内容追加
eval "$(direnv hook bash)"

## ZSH -> ~/.zshrcの中に下の内容追加
eval "$(direnv hook zsh)"

## FISH -> ~/.config/fish/config.fishの中に下の内容追加
eval (direnv hook fish)

## TCSH -> ~/.cshrcの中に下の内容追加
eval `direnv hook tcsh`

## Elvish -> 下の内容を実行
$ direnv hook elvish > ~/.elvish/lib/direnv.elv
## ~/.elvish/rc.elvの中に下の内容追加
use direnv
```
設定の追加後、シェルを再実行するとdirenvを使用することができます。

さらに、シェルの設定ファイルにEDITOR環境変数を定義しておくと便利です。direnv edit .コマンドは、この環境変数に指定されたエディタを実行します。
```shell
export EDITOR=vim
```

## direnvの基本的な使い方
すぐにdirenvを使ってみましょう。direnvはシェル全体に適用される設定に加えて、現在のディレクトリの特定の設定を追加することができるように支援するツールです。したがってdirenvを使用するディレクトリを一つ用意します。

```shell
$ mkdir direnv
$ cd direnv
```

direnvを介して、特定のディレクトリに適用される設定は、.envrcファイルにシェルスクリプトで作成します。このファイルを一時的に生成します。

```shell
$ touch .envrc
```

.envrc ファイルが作成されるとdirenvがこれに気付き警告メッセージを出力します。

```shell
direnv: error .envrc is blocked. Run `direnv allow` to approve its content.
```

direnvは、_特定のディレクトリの特定のコンテンツ_の .envrcファイルに対して明示的に使用を許可していない場合は、このファイルを読み込みません。これは意図せず、不要なシェルスクリプトが実行されることを防止するためです。したがって.envrc、ファイルを追加または変更する場合は、明示的に使用を許可しなければならこのファイルを読み込みます。

allowコマンドで、現在のディレクトリの.envrcファイルの使用を許可することができます。
```shell
$ direnv allow
direnv: loading .envrc
```

.envrcがすぐにロードされていることがわかります。しかし、このファイルには、何もありません。次の内容を.envrcに追加します。

```shell
$ echo 'echo "Hello, direnv"' > .envrc
```
再び許可されていないファイルと警告メッセージが出力されます。
```shell
direnv: error .envrc is blocked. Run `direnv allow` to approve its content.
```
変更された内容を許可します。
```shell
$ direnv allow
direnv: loading .envrc
Hello, direnv
```
.envrcに追加した内容が正常に実行されていることを確認することができます。

親ディレクトリに移動します。
```shell
$ cd ..
direnv: unloading
```
.envrcの内容がアンロードされました。現在.envrcでは、固有のコンテンツがないため、特別な意味はありません。再びdirenvディレクトリに移動して.envrcの内容が適用されることを確認してみます。
```shell
$ cd direnv
direnv: loading .envrc
Hello, direnv
```
direnvディレクトリに移動したら、再.envrcに作成した内容が実行されていることを確認することができます。

deny コマンドを使用すると、許可された内容を明示的に禁止することも可能です。
```shell
$ direnv deny
direnv: error .envrc is blocked. Run `direnv allow` to approve its content
```
direnvでallowした情報は~/.config/direnv/allow/管理されます。このディレクトリのファイルは、.envrcパスと内容を組み合わせてsha256sum作成されます。

## .envrcに環境変数を追加する
シェルでは、環境変数を介して作業環境やアプリケーションシルヘル時に使用する設定を伝達する方法を頻繁に使用します。direnvの最も基本的な活用法は、ディレクトリ（プロジェクト）ごとに環境変数を定義することです。

.envrc ファイルに環境変数を定義する内容を追加します。
```shell
$ echo 'export HELLO=world' > .envrc
```
allowコマンドで.envrcの許可してくれます。
```shell
$ direnv allow
direnv: loading .envrc
direnv: export +HELLO
```
direnvは.envrcを読み込んで追加した環境変数の一覧を表示します。printenvは、現在の環境で定義された環境変数を確認するコマンドです。printenvとgrepに新たに追加されたHELLO環境変数を参照します。
```shell
$ printenv | grep HELLO
HELLO=world
```
通常の環境変数が追加されたことを確認することができます。親ディレクトリに移動してみましょう。
```shell
$ cd ..
direnv: unloading
$ printenv | grep HELLO
<出力なし>
```
.envrcファイルがアンロードされ、これ以上のHELLO環境変数は、見つけることができません。再びdirenvディレクトリに移動して、環境変数を確認してください。
```shell
$ cd direnv
direnv: loading .envrc
direnv: export +HELLO

$ printenv | grep HELLO
HELLO=world
```
また、環境変数が追加されたことを確認することができます。

> ## direnv exec
> direnvは、特定のディレクトリに移動しなくても、そのディレクトリの環境を使用できる `exec [DIR] [COMMAND]`コマンドを提供しています。
> ```shell
> $ direnv exec ./direnv printenv | grep HELLO
> direnv: loading direnv/.envrc
> HELLO=world
> ```
> direnvディレクトリに移動していなかったが、HELLO環境変数が定義されていることを確認することができます。

ディレクトリごとに環境変数を追加する機能はシンプルですが、非常に強力です。

例えば、2つのプロジェクトを同時に作業していると仮定してみましょう。両方のプロジェクトは、[アマゾンウェブサービス(Amazon Web Service)](https://aws.amazon.com/)を使用するが、別のAWSアカウントの他のリージョンと接続されています。プロジェクトAは、Xアカウントのソウルリージョンを使用します。プロジェクトBはYアカウントの東京リージョンを使用します。AWSコマンドラインインターフェイス(AWS CLI)は、プロファイルに複数のアカウントをサポートしています。しかし、これを使用している場合、すべてのコマンドにどのプロファイルを使用するかを`--profile`オプションで指定する必要があります。direnvを使用している場合、AWS CLIの`credentials`ファイルを使用する代わりに、各ディレクトリに環境変数として認証情報を指定するための戦略を使用することができます。

プロジェクトAのディレクトリには、次のように.envrcファイルを作成します。
```shell
export AWS_ACCESS_KEY_ID=ACCOUNT_X_ACCESS_KEY
export AWS_SECRET_ACCESS_KEY=ACCOUNT_X_SECRET_KEY
export AWS_DEFAULT_REGION=ap-northeast-2
```
今Aディレクトリに移動してAWS CLIを使用している場合は、自動的にこの認証情報を使用します。

プロジェクトBの場合も同様です。プロジェクトBのディレクトリの下に、次のように.envrcファイルを作成します。
```shell
export AWS_ACCESS_KEY_ID=ACCOUNT_Y_ACCESS_KEY
export AWS_SECRET_ACCESS_KEY=ACCOUNT_Y_SECRET_KEY
export AWS_DEFAULT_REGION=ap-northeast-1
```
プロジェクトBのディレクトリでは、この認証情報を使用します。

AWS CLIのプロファイルが定義されている場合は、直接認証情報を記録する代わりに、プロファイルを環境変数で指定することも可能です。

プロジェクトAの.envrcを次のように記述します。
```shell
export AWS_PROFILE=ACCOUNT_X
```
プロジェクトBの.envrcを次のように記述します。
```shell
export AWS_PROFILE=ACCOUNT_Y
```
このようにdirenvを使用すると、ディレクトリ（プロジェクト）の設定管理がはるかに容易になります。

## Gitを使用している場合は.gitignoreに追加
direnvは、プロジェクト単位で使用している場合があります。プロジェクト単位の環境設定や機密データが含まれることがありますので、基本的には.envrcファイルはリポジトリに含まれていないことをお勧めします。Gitを使用する場合は.envrc、ファイルを.gitignoreファイルに追加します。また、direnvで慣習的に使用される.direnvディレクトリも追加できます。
```shell
.envrc
.direnv
```
この内容をプロジェクトごとに毎回.gitignoreに追加することもできますが、プロジェクトに応じて不足していることがありますので、システム全体に適用される.gitignoreファイルの作成をお勧めします。
```shell
$ touch ~/.gitignore_global
$ git config --global core.excludesfile ~/.gitignore_global
$ echo '.envrc' > ~/.gitignore_global
$ echo '.direnv' > ~/.gitignore_global
```
現在、すべてのGitリポジトリからの基本的.envrcと.diernvは無視されます。

# direnv活用：プログラミング言語のバージョン管理
前はdirenvの環境変数を追加するなど、基本的な使い方について説明しました。direnvは、環境変数を追加する機能に加えて、シェルスクリプトに基づいているので、いくらでも拡張して使用することができます。この中でも、頻繁に使用されている手法の一つは、プログラミング言語のバージョン管理です。多数のプロジェクトを使用する場合などのプログラミング言語でも、複数のバージョンを同時に使用します。これらの問題を解決するために、各言語ごとにrbenv、pyenv、NVM、asdfなど各言語のバージョンを管理するツールが存在します。direnvを使用すると、ディレクトリをベースに、よりきれいにプログラミング言語のバージョン管理が可能になります。ここRuby、PythonのPython、Node.js環境を構築する方法を紹介します。

## Ruby
Rubyの場合direnvと[ruby-install](https://github.com/postmodern/ruby-install)の組み合わせで、特別なロジックなしで簡単にバージョン管理を行うことができます。こここの方法を紹介します。direnvで他にも[rbenvとRVMとの組み合わせにも対応](https://github.com/direnv/direnv/wiki/Ruby)しています。

### ruby-installでRubyのバージョン管理
ruby-installは、さまざまなバージョンのRubyのインストールを支援するツールとしてのMac OSとLinuxをサポートします。Mac OSを使用する場合、自作アプリを使ってインストールすることができます。
```shell
$ brew install ruby-install
```
`--version`オプションでインストールされた確認します。
```shell
$ ruby-install --version
ruby-install: 0.6.1
```
`--latest`にRuby各ディストリビューションの最新バージョンを確認することができます。
```shell
ruby-install --latest
>>> Downloading latest ruby versions ...
>>> Downloading latest jruby versions ...
>>> Downloading latest rbx versions ...
>>> Downloading latest maglev versions ...
>>> Downloading latest mruby versions ...
Stable ruby versions:
  ruby:
    2.2.10
    2.3.7
    2.4.4
    2.5.1
  jruby:
    1.7.27
    9.2.0.0
  rbx:
    3.107
  maglev:
    1.0.0
  mruby:
    1.4.1
```
ここruby 2.5.1をインストールしてみましょう。ruby-installはRubyのソースコードを直接構築するため、インストールにはかなり長い時間がかかります。
```shell
$ ruby-install ruby 2.5.1
>>> Installing ruby 2.5.1 into /Users/username/.rubies/ruby-2.5.1 ...
>>> Installing dependencies for ruby 2.5.1 ...
...
>>> Successfully installed ruby 2.5.1 into /Users/username/.rubies/ruby-2.5.1
```
インストールを開始するメッセージから推測することができるよう~/.rubies/ruby-<VERSION>に、Rubyがインストールされます。Ruby2.5.1がインストールされていることを確認します。インストールディレクトリの下のbinディレクトリの下にrubyを実行します。
```shell
$ ~/.rubies/ruby-2.5.1/bin/ruby --version
ruby 2.5.1p57 (2018-03-29 revision 63029) [x86_64-darwin17]
```

### direnvにRubyのプロジェクトのバージョン管理
Rubyプロジェクトディレクトリに移動して（ない場合は一つ生成します😅）.envrcに次の内容を追加します。
```shell
local ruby_dir=$HOME/.rubies/ruby-2.5.1
load_prefix $ruby_dir
layout ruby
```
ruby_dirはRubyがインストールしたディレクトリのパスです。load_prefixとlayout_rubyはdirenvの標準ライブラリで提供される関数です。load_prefix関数は、パラメータとして指定されたパスの下のディレクトリをPATH、CPATH、LIBRARY_PATHなどの環境変数に登録する役割をします。layout_rubyはRubyのジェム（ライブラリ）をプロジェクト単位で管理できるように設定します。

この内容を許可し、`$PATH`を出力します。
```shell
$ echo $PATH
<CURRENT_DIR>/.direnv/bin:<CURRENT_DIR>/.direnv/ruby/bin:<HOME_DIR>/.rubies/ruby-2.5.1/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin
```
基本的に使用する`$PATH`以外に、3つのディレクトリが追加されたことを確認することができます。

- <HOME_DIR>/.rubies/ruby-2.5.1/bin
    > load_prefixによって追加されたRubyの実行ファイルへのパスです。
- <CURRENT_DIR>/.direnv/bin
    > BUNDLE_BIN ディレクトリとして使用されます。
- <CURRENT_DIR>/.direnv/ruby/bin
    > GEM_HOME ディレクトリとして使用されます。

最初は`$PATH`に設定のみされているだけで、次の二つのディレクトリは存在しません。下の二つのディレクトリは、GemやBundlerを使用するときに自動的に作成されます。ここではGemを一つ設置しましょう。
```shell
$ gem install kramdown
```
このジェムは、現在のディレクトリの.direnv下にインストールされます。treeコマンドでの構造を確認します。
```shell
$ tree .direnv -L 3
.direnv
└── ruby
    ├── bin
    │   └── kramdown
    ├── build_info
    ├── cache
    │   └── kramdown-1.17.0.gem
    ├── doc
    │   └── kramdown-1.17.0
    ├── extensions
    ├── gems
    │   └── kramdown-1.17.0
    └── specifications
        └── kramdown-1.17.0.gemspec
```
特に注目すべき点は、.direnv/ruby/bin以下のジェムの実行ファイルがインストールされることです。先`$PATH`にこのディレクトリが追加されたことを確認することができました。whichでkramdownを見つけてみると、このディレクトリが出てきます。
```shell
$ which kramdown
<CURRENT_DIR>/.direnv/ruby/bin/kramdown

$ kramdown --version
1.17.0
```

### direnvとBundler設定
Rubyで多く使用されて依存性管理の[Bundler](https://bundler.io/)もRubyジェムに配布されます。direnvでディレクトリにプロジェクトの環境を構築すれば、bundle実行ファイルが存在しません。Mac OSの場合、基本的に、システムにRubyがインストールされています。この状態でwhichのbundleを探してみると、システムにインストールされてbundleのパスを返します。
```shell
$ which bundle
/usr/local/bin/bundle
```
一度立ち寄っては`$GEM_HOME`と`$BUNDLE_BIN`環境変数を参照するので、このbundleをそのまま使用しても、現在のディレクトリの.direnv下に、通常ジェムをインストールします。しかし、これは、システム環境にインストールされて一度立ち寄っを使用するため、意図しない問題を発生させることができます。

したがって、明示的に一度立ち寄ってをインストールすることをお勧めします。
```shell
$ gem install bundler
Successfully installed bundler-1.16.3

$ which bundle
<CURRENT_DIR>/.direnv/ruby/bin/bundle
```
bundleのパスが現在のディレクトリの下に変わったことを確認することができます。これは、現在`$PATH`上.direnv/ruby/binの優先順位が/usr/local/binより高いからです。

今回は一度立ち寄っを使用してパッケージをインストールしてみましょう。次のようにGemfile作成します。
```shell
source "https://rubygems.org"

gem "sass"
```
bundleを実行してsassジェムをインストールします。
```shell
$ bundle
Fetching gem metadata from https://rubygems.org/............
...
Fetching sass 3.5.7
Installing sass 3.5.7
Bundle complete! 1 Gemfile dependency, 6 gems now installed.
Use `bundle info [gemname]` to see where a bundled gem is installed.

$ bundle info sass
  * sass (3.5.7)
  ...
      Path: <CURRENT_DIR>/.direnv/ruby/gems/sass-3.5.7
```

先にジェムを使ってインストールした場合と同様に、.direnv/ruby/gems/下にジェムがインストールされます。ジェムとしてインストールする場合.direnv/ruby/bin、ディレクトリのみパッケージの実行ファイルが追加されます一度立ち寄ってインストールする場合`$BUNDLE_BIN`に該当する.direnv/binにも同じファイルが追加コピーされます。`$BUNDLE_BIN`は`$GEM_HOME`より優先順位が高くなります。
```shell
$ which sass
<CURRENT_DIR>/.direnv/bin/sass
```
`$BUNDLE_BIN`パスが出力されることを確認することができます。direnvと一度立ち寄っを使用すると、もう一つの利点があります。複数のプロジェクト間でのRubyパッケージを共有している場合は、現在のプロジェクトに固定されたジェムの実行ファイルを使用するための`bundle exec`コマンドを使用します。しかし、direnvを使用している場合、上記のように`$BUNDLE_BIN`が`$PATH`の最も前に登録されていて`bundle exec`使用していなくても、これを使用したのと同じ効果を見ることができます。概念はるかに単純です。

### use_ruby 関数をdirenvグローバル設定ファイルに登録する
direnvでは、各ディレクトリに作成する.envrc以外に、グローバル設定ファイルである~/.direnvrcがサポートします。

先にRubyのプロジェクトの設定のために三行の.envrcを作成しました。
```shell
local ruby_dir=$HOME/.rubies/ruby-2.5.1
load_prefix $ruby_dir
layout ruby
```
この内容を~/.direnvrc関数として定義して.envrcは、この関数を使用することが可能です。~/.direnvrcに以下の内容を追加します。
```shell
use_ruby() {
  local ruby_dir=$HOME/.rubies/ruby-$1
  load_prefix $ruby_dir
  layout ruby
}
```
今.envrcは次のように記述します。
```shell
use ruby 2.5.1
```
use_ruby関数は、direnv環境でuse rubyのように使用することができます。そして引数にはRubyのバージョンを渡します。この内容を許可してRubyのパスを確認します。
```shell
$ direnv allow
$ which ruby
~/.rubies/ruby-2.5.1/bin/ruby
```
Ruby 2.5.1バージョンを見つけることを確認することができます。これまでの作業から推測することができるが、他のバージョンのRubyを使用しても同じです。たとえばruby-install ruby 2.4.4にRuby2.4.4バージョンをインストールしたと仮定してみましょう。特定のプロジェクトのディレクトリで2.4.4バージョンのRubyを使用したい場合は以下のように.envrcファイルを作成します。
```shell
use ruby 2.4.4
```
このディロク電池でRubyを検索します。
```shell
$ which ruby
~/.rubies/ruby-2.4.4/bin/ruby
```
設定したとおりRuby2.4.4バージョンを使用しています。

## Python
Pythonのとdirenvを組み合わせて使用する場合[pyenv](https://github.com/pyenv/pyenv)と[virtualenv](https://github.com/pypa/virtualenv)を使用します。pyenvは、Pythonのバージョン管理用に使用してvirtualenvは、プロジェクトの環境を管理する目的で使用します。

Mac OSの場合自作アプリを使ってpyenvをインストールすることができます。ここpyenvをインストールして、Python 3の最新バージョンをインストールします。pyenvは、Pythonをソースから直接ビルドするため、インストールに時間がかかります。
```shell
$ brew install pyenv
$ pyenv install 3.7.0
...
Installed Python-3.7.0 to /Users/nacyot/.pyenv/versions/3.7.0
```
pyenvは`~/.pyenv`下にバージョンごとに、Pythonをインストールします。pyenvプログラム自体がPythonのバージョン管理の役割を果たします。direnvと一緒に使用する場合は、単にPythonのバージョンをインストールするためにのみ使用します。

このバージョンのdirenvは内部的にvirtualenvを使って、特定のディレクトリのPythonのプロジェクトをセットアップします。したがって、使用するPythonのバージョンのpipでvirtualenvを事前にインストールしておく必要があります。
```shell
$ ~/.pyenv/versions/3.7.0/bin/pip install virtualenv
Successfully installed virtualenv-16.0.0
```
次に、Pythonのプロジェクトをセットアップできるように、ファイルに`use_python`関数を定義します。
```shell
use_python() {
  local python_root=$HOME/.pyenv/versions/$1
  load_prefix "$python_root"
  layout_python "$python_root/bin/python"
}
```
Pythonのプロジェクトディレクトリの下に.envrcファイルを作成し、以下の内容を追加します。
```shell
use python 3.7.0
```
この内容を許可ます。初めてuse pythonのロードとdirenvが自動的に現在のディレクトリのvirutalenv環境を構築できます。
```shell
$ direnv allow
direnv: loading .envrc
direnv: using python 3.7.0
Running virtualenv with interpreter ~/.pyenv/versions/3.7.0/bin/python
Using base prefix '~/.pyenv/versions/3.7.0'
~/.pyenv/versions/3.7.0/lib/python3.7/site-packages/virtualenv.py:1041: DeprecationWarning: the imp module is deprecated in
 favour of importlib; see the module's documentation for alternative uses
  import imp
New python executable in <CURRENT_DIR>/.direnv/python-3.7.0/bin/python
Installing setuptools, pip, wheel...direnv: ([direnv export zsh]) is taking a while to execute. Use CTRL-C to give up.
done.
direnv: export +CPATH +LD_LIBRARY_PATH +LIBRARY_PATH +MANPATH +PKG_CONFIG_PATH +VIRTUAL_ENV ~PATH
```

virtualenvは通常[virutalenvwrapper](https://github.com/bernardofire/virtualenvwrapper)と共に使用され、この場合、すべてのPythonの仮想環境（virtualenv）が'~/.virtualenvs'下から管理されます。一方、direnvを使用している場合は、プロジェクトディレクトリの.direnv下に、仮想環境が作成されます。

treeを使用して、.direnvディレクトリの構造を確認します。
```shell
$tree .direnv -L 2
.direnv
└── python-3.7.0
    ├── bin
    ├── include
    ├── lib
    └── pip-selfcheck.json
```
pythonやpipをwhichに探してみると、このディレクトリの下にある実行ファイルを使用することを確認することができます。
```shell
$ which python
<CURRENT_DIR>/.direnv/python-3.7.0/bin/python

$ which pip
<CURRENT_DIR>/.direnv/python-3.7.0/bin/pip
```
このディレクトリからpipのPythonのパッケージをインストールすると、同様に.direnv/python-3.7.0/lib/python3.7/site-packages/下にインストールされます。

## Node.js
Node.jsでは、バージョン管理ツールを[NVM](https://github.com/creationix/nvm)を多く使用しています。NVMの場合、シェルスクリプトに基づいて作成されていて使用するには、シェルの追加の設定が必要です。direnvを使用している場合は、バージョン管理機能を直接使用する必要がないので、単純にNode.jsの特定のバージョンをインストールする用途であれば、[nodebrew](https://github.com/hokaccha/nodebrew)をお勧めします。Mac OSを使用する場合、自作アプリとしてインストールすることができます。さらに、ソースコードをダウンロードするためのディレクトリを作成します。
```shell
$ brew install nodebrew
$ mkdir -p ~/.nodebrew/src
```
install-binary latest コマンドで最新のバージョンをインストールすることができます。
```shell
$ nodebrew install-binary latest
Fetching: https://nodejs.org/dist/v10.7.0/node-v10.7.0-darwin-x64.tar.gz
######################################################################## 100.0%
Installed successfully
```
10.7.0バージョンがインストールされました。

今.envrcのNodeをセットアップします。direnvの標準ライブラリには、use_nodeが定義されています。したがって、RubyやPythonのとは異なり、Node.jsの場合`~/.direnvrc`に`use_node`関数を定義しなくてもされます。use_node関数の場合、Nodeがインストールされてパスを`NODE_VERSIONS`環境変数で指定します。したがって、シェルの設定ファイルや.envrc、この環境変数を定義する必要があります。また、バージョン名の前に付くプレフィックスを`NODE_VERSION_PREFIX`指定できます。ここでは、環境変数を.envrc定義します。`layout_node`も追加できます。
```shell
export NODE_VERSIONS=$HOME/.nodebrew/node/
export NODE_VERSION_PREFIX=v
use node 10.7.0
layout node
```
Node.jsのパッケージマネージャは、基本的に、プロジェクトディレクトリの下のnode_modulesを使用します。したがって、RubyやPythonのとは異なり、.direnvディレクトリを使用していません。direnvを使用している場合は、Nodeのパスを指定することに加えて、特別なことはありません。

Nodeのパスが正しく設定されていることを確認します。
```shell
$ which node
/Users/nacyot/.nodebrew/node/v10.7.0/bin/node

$ which npm
/Users/nacyot/.nodebrew/node/v10.7.0/bin/npm
```
NodeBrewにインストールされたNodeを見つけることを確認することができます。

## 他の言語
direnvストアのウィキでは[go](https://github.com/direnv/direnv/wiki/golang)、[Erlang](https://github.com/direnv/direnv/wiki/Erlang)、[Haskell](https://github.com/direnv/direnv/wiki/Haskell)、[Perl](https://github.com/direnv/direnv/wiki/Perl)などの他の言語の設定法も扱っています。direnvで直接サポートしていなくても、`use_xxx`や`layout_xxx`は、単にシェル関数であるため、直接作って使用することもできます。

## その他の活用法
上記で述べた内容に加えて、direnvを使用するために役立ついくつかのものをいくつかまとめてみました。

## グローバル設定ファイル.direnvrc
プログラミング言語設定で扱ったように.envrc、ファイルをロードするときに、常に最初に`~/.direnvrc`ファイルを読み取ります。このファイルに.envrcで共通に使用ヘルパー関数を定義したり、常に読むべき内容を追加しておくことができます。

## dotenvファイルのインポート
direnvでdotenv形式の環境変数の設定ファイルを読み込むことができます。次の内容を持つ.envと仮定してみましょう。
```shell
HELLO1=hello
HELLO2=world
```
dotenv関数で.envファイルを読み込むことができます。次の内容を.envrc追加します。
```shell
dotenv .env
```
この内容を許可すると.envの環境変数がシェル環境に追加されます。
```shell
$ direnv allow
direnv: loading .envrc
direnv: export +HELLO1 +HELLO2

$ printenv | grep HELLO
HELLO1=hello
HELLO2=world
```
## 親ディレクトリの.envrc読み込み
.envrcファイルがある場合、サブディレクトリでは、すべての内容を実行します。次のような.envrcファイルがあると仮定します。
```shell
export HELLO=world
```
fooディレクトリを作成し、このディレクトリに入ってHELLO環境変数があることを確認してください。
```shell
$ cd foo
$ printenv | grep HELLO
HELLO=world
```
このディレクトリに.envrcは作成すると、これ以上の親ディレクトリの.envrcを読んでません。
```shell
$ touch .envrc
$ direnv allow
$ printenv | grep HELLO
<出力なし>
```
このファイルを追加するには、source_up関数を使用します。fooディレクトリの.envrcでsource_up関数を実行します。
```shell
$ echo 'source_up' > .envrc
$ direnv allow
$ printenv | grep HELLO
HELLO=world
```
通常、親ディレクトリの.envrcファイルを読み込みます。

source_up他にもsource_env <DIR>関数を使用して、別のディレクトリの.envを読んで来ることができます。

## direnv標準ライブラリ
direnvに.envrcで使用できる標準ライブラリが用意されています。この記事で取り上げた`layout_node`、`source_up`、`dotenv`関数もここに定義されています。他の関数については、公式リポジトリの[stdlib.shファイルを参照](https://github.com/direnv/direnv/blob/master/stdlib.sh)してください。

# おわりに
開発者は、コマンドラインインターフェイスを愛用します。それだけシェルの環境を構築するための様々な試みがありました。シェル環境の場合、代表的に[autoenv](https://github.com/kennethreitz/autoenv)、[dotenv](https://github.com/bkeepers/dotenv)、direnvのようなツールがあって、プログラミング言語の場合、上記で述べたrbenv、RVM、NVM、pyenv、virtualenvすべてのシェル環境を扱うためのツールとすることができます。direnvは、ディレクトリごとにシェル環境を設定することができ、さらにとして、よりシンプルに、この問題にアプローチしています。direnvが万能ではないが、プロジェクトごとにシェル環境を構築することができるように支援します。楽しいコマンドラインライフに少しでも役立つことを願ってます。

# 参考URL
- [direnv公式ストア](https://github.com/direnv/direnv)
- [フォルダごとの環境管理のためのdirenv | Outsider's Dev Story](https://blog.outsider.ne.kr/1306)