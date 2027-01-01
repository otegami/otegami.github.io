---
layout: post
title: "MNIST の手書き数字認識を Ruby (torch-rb) でやってみた"
date: 2027-01-01 10:00:00 +0800
categories: Ruby Torch
---

## 最初に

[fukabori.fm](https://www.youtube.com/@fukaborifm) のチャンネルに上がっていた「ニューラルネット入門」シリーズの第 1 ~ 8 回を見ました。
せっかくなので、自分の理解を確かめるために MNIST の例を[Torch.rb](https://github.com/ankane/torch.rb)を利用して実装してみました。

- [ニューラルネット入門 第8回 -MNIST編-](https://www.youtube.com/watch?v=98KnQpGUTvE)

先に結果を書くと約 30 行くらいでできました。正解率も動画とほぼ同じです。

| | 動画 | Ruby (torch-rb) |
|---|---|---|
| 1 エポック後の正解率 | 90.8% | 91.2〜92.1% |
| 10 エポック後の正解率 | 96.3% | 95.9〜96.9% |

Ruby の列は、20 回実行した結果の範囲です。

この記事では、コードを読みながら理解したことをまとめます。
ニューラルネットワークそのものの解説は、ぜひ動画の方を見てください！

## 試した環境

- macOS 26.5.1 (Apple M5 Max)
- Ruby 4.1.0
- LibTorch 2.16.0
- torch-rb 0.27.0
- torchvision 0.5.1

## 準備 {#setup}

`Gemfile` はこうしました。

```ruby
source "https://rubygems.org"

gem "torch-rb",
  git: "https://github.com/ankane/torch.rb",
  ref: "b96d582ae8f3ff0c1250ea3187449a53b7dcf0d8"
gem "torchvision"
```

torch-rb のコミットを直接指定しているのは、LibTorch のバージョンでつまずいたためです。詳しくは[付録](#appendix-libtorch)に書きました。

あとは、LibTorch と、torchvision が使う libvips を入れて `bundle install` します。

```console
$ curl -L https://download.pytorch.org/libtorch/cpu/libtorch-macos-arm64-2.16.0.zip -o libtorch.zip
$ unzip -q libtorch.zip
$ bundle config set --local build.torch-rb --with-torch-dir=$PWD/libtorch
$ brew install vips
$ bundle install
```

## コード全体

動画と同じハイパーパラメータの設定で書いてみています。
- ミニバッチ: 100 枚
- 学習率: 0.1
- エポック数: 10
- 中間ノード: 50

```ruby
require "torch"
require "torchvision"

# 1. データを用意する
def load_mnist(train:)
  mnist = TorchVision::Datasets::MNIST.new("data", train:, download: true)
  [ mnist.data.view(-1, 784).float / 255, mnist.targets.long ]
end

train_x, train_y = load_mnist(train: true) # 訓練用 6 万枚
test_x, test_y = load_mnist(train: false) # テスト用 1 万枚

# 2. ネットワークを作る
model = Torch::NN::Sequential.new(
  Torch::NN::Linear.new(784, 50), # 入力レイヤー（784 画素） -> 中間レイヤー 50
  Torch::NN::ReLU.new, # 中間の活性化関数 ReLU
  Torch::NN::Linear.new(50, 10) # 中間レイヤー 50 -> 出力レイヤー
)

# 3. 学習のしかたを決める
## 損失関数: 答えが正解からどれだけ外れているかを、1 つの数で表す
## 内部で Softmax を呼んで点数を確率に直してから、交差エントロピーを計算している
## def cross_entropy(input, target, weight: nil, ignore_index: -100, reduction: "mean")
##   nll_loss(log_softmax(input, 1) ...)
## end
loss_fn = Torch::NN::CrossEntropyLoss.new
## 勾配降下法で、重みとバイアスを更新する (学習率 0.1)
optimizer = Torch::Optim::SGD.new(model.parameters, lr: 0.1) 

# 4. 学習する
1.upto(10) do |epoch|
  # 6 万枚の画像をランダムに、100 枚ずつに分ける
  Torch.randperm(60_000).split(100).each_with_index do |batch, i|
    # 100 枚の画像それぞれに、数字 0〜9 の点数を付ける
    scores = model.call(train_x[batch])
    # 点数を正解と比べて、どれだけ外れているかを損失関数を利用して求める
    loss = loss_fn.call(scores, train_y[batch])
    puts "  更新 %4d 回  損失 %.2f" % [(epoch - 1) * 600 + i, loss.item] if i % 100 == 0

    # 前回の勾配を 0 に戻す。忘れると古い勾配が足し込まれてしまうため、詳細は後述する
    optimizer.zero_grad
    loss.backward       # 誤差逆伝播法で、重みとバイアスの勾配を求める
    optimizer.step      # 勾配をもとに、重みとバイアスを更新する
  end

  # 5. 正解率を測る
  # テスト用の 1 万枚それぞれで、点数が一番高い数字を答えにする
  answers = model.call(test_x).argmax(1)
  # 正解と一致した枚数を数えて、1 万枚で割る
  accuracy = answers.eq(test_y).sum.item / 10_000.0
  puts "エポック %2d  正解率 %.1f%%" % [epoch, accuracy * 100]
end
```

実行するとこうなります。データのダウンロードが済んでいれば、だいたい 3 秒ほどで終わりました。

```console
% bundle exec ruby mnist.rb
  更新    0 回  損失 2.33
  更新  100 回  損失 0.66
  更新  200 回  損失 0.46
  更新  300 回  損失 0.37
  更新  400 回  損失 0.26
  更新  500 回  損失 0.26
エポック  1  正解率 91.7%
...
エポック 10  正解率 96.8%
```

ここからは、コードを読んでいて「これは何をしているんだろう？」と思ったところを順番に見ていきます。

## view は並べ方を変えている

```ruby
mnist.data.view(-1, 784).float / 255
```

`view` は、中の数字はそのままで、並べ方 (形) だけを変えるメソッドです。
2x2 の小さな画像が 3 枚あるとすると、こうなります。

```ruby
images = Torch.tensor(
  [
    [[1, 2], [3, 4]],
    [[5, 6], [7, 8]],
    [[9, 10], [11, 12]]
  ]
)
images.shape # => [3, 2, 2]
images.view(-1, 4) # => [[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]]
```

`-1` は「ここは計算して決めて」という意味です。
上の例だと、4 列の行列になるように変換してという指示になるので、3x4 の行列に変換されます。

```ruby
mnist.data.view(-1, 784)
```
今回のコードでは、MNIST の画像は 60000x28x28 なので、`[60000, 28, 28]` を `[60000, 784]` に伸ばしています。

## Linear の引数は、入力の数と出力の数

```ruby
Torch::NN::Linear.new(784, 50)
```

784 個の数を受け取って 50 個の数を出す層、という意味です。
出力の 1 個ごとに、全部の入力に重みを掛けて足し、最後にバイアスを足します。
入力が 1 個なら `y = a * x + b` という直線の式と同じ形です。Linear (線形) という名前はここから来ています。

2 つの `Linear` が持つ重みとバイアスを合わせると 39,760 個になり、動画で紹介されていた数と一致します。

```ruby
model.parameters.sum(&:numel) # => 39760
```

### 重みの最初の値は乱数になっている

重みを乱数で初期化する処理をどこにも書いていないのが気になったのですが、`Linear.new` した時点で乱数が入っていました。

では、乱数でなかったらどうなるのか。全部の重みとバイアスを同じ値にして学習させてみました。

| 最初の値 | 10 エポック後の正解率 |
|---|---|
| 乱数 (標準) | 96.7% |
| 全部 0.01 | 65.1% |
| 全部 0 | 11.4% |

同じ値から始めると、50 個のニューロンがみんな同じ計算をして、同じように更新されてしまいます。50 個用意しても、それを活かせないわけです。

## batch には画像の番号が入っている

```ruby
Torch.randperm(60_000).split(100).each_with_index do |batch, i|
  scores = model.call(train_x[batch])
```

`randperm` で 0〜59,999 の番号をシャッフルして、`split` で 100 個ずつに分けています。
`train_x[batch]` は、その番号の画像をまとめて取り出す書き方です。Ruby の配列でいうと `values_at` と同じ動きです。

```ruby
x = Torch.tensor([[10, 11], [20, 21], [30, 31], [40, 41]])
x[Torch.tensor([2, 0])] # => [[30, 31], [10, 11]]
```

## 損失は、正解に付けた確率の -log

個人的に、一番ピンときていなかったのがこの行です。

```ruby
loss = loss_fn.call(scores, train_y[batch])
```

`CrossEntropyLoss` は、次の順番で計算しています。

1. 数字 0〜9 の点数 (`scores`) を、Softmax で確率に直す
2. 正解の数字に付けた確率だけを見て、`-log(確率)` を計算する
3. 100 枚分を平均する

なぜ `-log` なのかは、グラフにするとわかりやすかったです。

![log x と -log x のグラフ]({{ '/assets/images/log-and-minus-log.svg' | relative_url }})

確率は 0〜1 なので、見るのは色の付いた範囲だけです。
`log x` はこの範囲でマイナスになるので、符号を反転してプラスにします。すると、正解に付けた確率が 100% なら損失は 0 で、0% に近づくほど大きくなります。(確率は 0<= x <= 1 の範囲に収まるため)

| 正解に付けた確率 | 損失 |
|---|---|
| 100% | 0 |
| 50% | 0.69 |
| 10% | 2.30 |
| 1% | 4.61 |

実行結果の「更新 0 回」で損失が 2.33 だったのも、これで説明がつきます。
学習前はどの数字にも 10% くらいの確率を付けているので、`-log(0.1)` の 2.30 に近い値になるわけです。

## zero_grad を忘れると、学習が壊れる

```ruby
optimizer.zero_grad
loss.backward
optimizer.step
```

勾配を求める `backward` と、重みを更新する `step` はわかるのですが、`zero_grad` はなぜ必要なのかが気になりました。
理由は、`backward` が勾配を上書きせず、前の値に足し込んでいくからです。

```ruby
w = Torch.tensor([2.0], requires_grad: true)
(w * 3).sum.backward # w.grad は 3
(w * 3).sum.backward # w.grad は 6 (前回の 3 に足された)
(w * 3).sum.backward # w.grad は 9
```

正しい勾配は毎回 3 なのに、どんどん大きくなっています。
では、`zero_grad` の 1 行だけを消して学習させるとどうなるでしょうか。同じ乱数で比べてみました。

| | 1 エポック後の正解率 | 10 エポック後の正解率 | 最後の損失 |
|---|---|---|---|
| `zero_grad` あり | 91.4% | 96.7% | 0.15 |
| `zero_grad` なし | 24.2% | 10.3% | 5.26 |

正解率は、当てずっぽうと同じ 10% まで落ちました。損失も、学習前の 2.31 より大きくなっています。

勾配は「今の重みを、どちらへどれだけ動かせば損失が減るか」を表す値です。
重みは更新するたびに変わるので、前回の勾配はもう古い情報です。それが全部足されて大きくなっていくので、毎回動かしすぎてしまい、学習が進まなくなります。

## 最後に

動画で仕組みを知ってから Ruby で動かしてみると、1 行ごとに「これは動画のあの話だ」と結びつけられて、理解が進みました。
torch-rb は PyTorch とほとんど同じ書き方ができるので、PyTorch の資料を読みながら Ruby で試すのにも良さそうです。

今回は正解率を見るところまでで、動画の後半で紹介されている過学習や正則化 (Weight Decay, Dropout) は扱っていません。気になった方は、ぜひ動画を見てみてください。

わかりやすい動画を公開してくださり、ありがとうございました！

## 付録: LibTorch のバージョンが合わずにつまずいた話 {#appendix-libtorch}

LibTorch をダウンロードして `bundle install` したところ、ビルドでこけました。

```console
./utils.h:11:31: error: static assertion failed due to requirement '16 == 15': Incompatible LibTorch version
   11 |   TORCH_VERSION_MAJOR == 2 && TORCH_VERSION_MINOR == 15,
      |                               ^~~~~~~~~~~~~~~~~~~~~~~~~
```

gem torch-rb は、バージョンごとに対応する LibTorch が決まっています。
最新の torch-rb 0.27.0 が対応しているのは LibTorch 2.15 系で、私が入れていたのは 2.16.0 でした。

素直に直すなら、[README](https://github.com/ankane/torch.rb#installation) の通りに LibTorch 2.15.0 を入れるのが良いと思います。

今回は 2.16.0 のまま動かしたかったので、[準備](#setup)の `Gemfile` のように、2.16 に対応したコミットを `ref` で直接指定しました。

ただし、この対応は master では[一度取り消されています](https://github.com/ankane/torch.rb/commit/5759a58f) (2027-01-01 時点)。
理由は書かれていませんが、直前の CI では Linux の valgrind が失敗していて、LibTorch に入っている Intel MKL の FFT の中でエラーが出ていました。
PyTorch 側にも、この MKL の不具合を避けるための [PR](https://github.com/pytorch/pytorch/pull/211865) が出ています。
なので、この upstream の変更が直ったら、LibTorch 2.16 系に対応した torch-rb もリリースされると思います。

[準備に戻る](#setup)
