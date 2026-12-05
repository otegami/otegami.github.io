---
layout: post
title: "C で文字列を返す関数を書いて学んだ、スタックとヒープの使い分け"
date: 2026-12-05 10:00:00 +0800
categories: Arrow ADBC
---

## 最初に

Apache Arrow ADBC の GLib バインディングに、コネクションのオプションを読む `gadbc_connection_get_option()` を追加する PR で学んだことをメモしておきます。
- [apache/arrow-adbc#5108 feat(glib): add gadbc_connection_get_option()](https://github.com/apache/arrow-adbc/pull/5108)

そのレビューで [kou](https://github.com/kou) さんから「まず Stack のバッファで読んで、収まらないときだけ Heap に取るのはどう？」という提案をもらいました。

恥ずかしい話、今まで雰囲気で C 言語のコードを書いてしまっていたので、
これを機会に改めてちゃんと理解して次に繋げようと思います。

## やりたかったこと

ADBC の C API には、オプションの値を文字列で読む関数があります。
今回は、この関数を利用してオプションに設定されている文字列を取得したいです。

```c
AdbcStatusCode AdbcConnectionGetOption(struct AdbcConnection* connection,
                                       const char* key, char* value,
                                       size_t* length, struct AdbcError* error);
```

この関数は、呼び出し側がバッファ (`value`) とその大きさ (`length`) を渡す必要があります。
その上で次のような操作をします。

- バッファに収まれば、ドライバがバッファに値を書き、`length` に書いた長さ（終端の NUL を含む）を入れる
- バッファに収まらなければ、何も書かずに `length` にその文字列に必要な長さだけを入れる

つまり、オプションの文字列を取得したければ、最大で 2 回呼ぶ必要がある関数になっています。
私がこの関数をいけていない感じに使っていたので、そこから学んだことを書きます。

## 先に: Stack と Heap 

まずそれを書く前にまず Stack と Heap を軽く復習します。
C の関数が使うメモリには 2 種類あります。Stack と Heap です。違いは「いつ消えるか」です。

| | Stack |  Heap  |
|---|---|---|
| 取り方（例） | 関数の中で `gchar buffer[256];` と書くだけ | `g_new()`・`g_malloc()` を呼ぶ |
| 消えるとき | 関数を抜けると自動で消える | `g_free()` を呼ぶまで残る |
| 大きさ | 書いたときに決まる | 動いている間に決められる |
| 速さ | 取るのも消すのもほぼタダ | 取るたびに確保の処理が走る |
| 呼び出し側に返せるか | 返せない | 返せる |

関数のスコープを超えて値を扱いたい今回のような場合は、 Heap に値を入れてあげる必要があります。
次の解説動画がわかりやすかったので、詳細が気になる方はこちらを見るとわかりやすいです。
ref: [【入門】メモリ、 Heap の仕組み](https://www.youtube.com/watch?v=arxW-pN4dek)

では、早速私のいけていない使い方をみて、その後に良い例を紹介します。

## 最初に書いた実装

最初は、 Heap に 256 バイト取り、足りなければ広げてもう一度呼ぶ形にしました。

```c
size_t length = 256;
gchar* value = g_new0(gchar, length); // <-  Heap に 256 bytes をとる
for (gint i = 0; i < 2; i++) {
  size_t capacity = length;
  struct AdbcError adbc_error = {};
  AdbcStatusCode status_code =
      AdbcConnectionGetOption(adbc_connection, key, value, &length, &adbc_error);
  if (!gadbc_error_check(error, status_code, &adbc_error, context)) {
    g_free(value);
    return NULL;
  }
  if (length <= capacity) { // 渡したバッファ 256 bytes に収まっていればそのまま返す。
    return value;
  }
  if (i == 0) {
    value = g_realloc(value, length);　// length の大きさで再度 Heap にメモリを確保する。
  }
}
g_free(value);
g_set_error(error, GADBC_ERROR, GADBC_ERROR_INVALID_STATE,
            "%s option length changed while reading", context);
return NULL;
```

上のコードでも動きます。ただ、次の点がいけていないです。

1 つ目は、余分に Heap 上にメモリを確保してしまう場合があります。
例えば、"public" という文字列を取得した場合を考えます。この文字列は、NUL を含めて 7 bytes です。
ただ、最初に Heap で 256 bytes を取っているので、249 bytes は使われない状態で余分に Heap にメモリを取っていることになります。
もし、257 bytes 以上の値なら必要な分だけを、`g_realloc` で確保するので、
その場合は問題ありませんが、基本的にオプション名は 256 bytes に収まるので無駄になります。

```c
size_t length = 256;
gchar* value = g_new0(gchar, length); // <-  Heap に 256 bytes をとる
// ...
AdbcStatusCode status_code =
    AdbcConnectionGetOption(adbc_connection, key, value, &length, &adbc_error);
```

## kou さんの提案

次が kou さんにいただいた良い例です。

```c
gchar buffer[256];　// stack 上に 256 bytes 確保する（関数を抜けたら捨てられる）
size_t length = sizeof(buffer);
struct AdbcError adbc_error = {};
AdbcStatusCode status_code =
    AdbcConnectionGetOption(adbc_connection, key, buffer, &length, &adbc_error);
if (!gadbc_error_check(error, status_code, &adbc_error, context)) {
  return NULL;
}
if (length <= sizeof(buffer)) {　// stack に確保しているバッファのサイズに収まっているか確認する
  gchar* value = g_new(gchar, length);　// バッファ上から取得した文字列の長さ分だけ取得する。
  memcpy(value, buffer, length); // 文字列の長さ分だけ Heap 上に値をコピーすることで確保します。
  return value;
}

size_t capacity = length;
gchar* value = g_new0(gchar, capacity); // バッファのサイズに収まらない場合は、長さの分だけ Heap に確保する。
adbc_error = (struct AdbcError){};
status_code =
    AdbcConnectionGetOption(adbc_connection, key, value, &length, &adbc_error);
if (!gadbc_error_check(error, status_code, &adbc_error, context)) {
  g_free(value);
  return NULL;
}
if (length > capacity) {
  g_free(value);
  g_set_error(error, GADBC_ERROR, GADBC_ERROR_INVALID_STATE,
              "%s option length changed while reading", context);
  return NULL;
}
return value;
```

この例では、次の点がいけています。
1 回目はStackの `buffer` に読みます。収まったら、読んだ大きさだけ `memcpy` で　Heap に値を確保して返します。
なので、'public' の 7 bytes (終端 NULL 含む) だけ Heap を確保するので、最初の例のような無駄がありません。
収まらなかったときに初めて、初回の例のように必要な大きさを Heap に取って 2 回目を呼びます。

## 比べると

| | 最初の実装 | kou さんの提案 |
|---|---|---|
| 短い値の時 | いつも 256 バイト | 値の大きさちょうど |
| 長い値の時 | `g_new0` のあと `g_realloc` | 必要な大きさを 1 回だけ |
| コピー | なし | 256 バイト以下の `memcpy` が 1 回 |
| 読みやすさ | ループの変数を追う | 上から順に読める |

増えるのは小さなコピー 1 回と数行のコードだけです。代わりに、返す文字列分ちょうどのメモリしか確保しないので効率的です。
API の約束（足りなければ長さを返す、もう一度呼ぶ）がそのままコードに並びます。

## 学んだこと

最初の実装は、ドライバに書いてもらう一時的な値と、呼び出し側に返す値を、 Heap の 1 つの塊で兼ねていました。
でも、この 2 つは寿命が違います。
- 一時的な値: 関数の中で終わるようなものは Stack で十分です。
- 呼び出し側に返す値: 関数の後も生きている必要があるので Heap にする必要があります。

値の寿命で分けると、それぞれにちょうどよい場所はどこなのかがわかるようになります。

他にも、その関数がどのように使って欲しい構造になっているのかよく考えて利用するべきだということを学びました。

## 最後に

小さな関数ひとつでも、メモリをどこに置くかで読みやすさも無駄の少なさも変わるのが面白かったです。
今自分が扱っている値の寿命や効率性などを今後も意識してコードを読んでいきたいです。
