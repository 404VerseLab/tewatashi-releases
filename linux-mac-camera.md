# 古い Mac に入れた Linux で、内蔵カメラを使う

古い MacBook Air に Ubuntu を入れて使っていますが、内蔵カメラだけが使えませんでした。Tewatashi だけでなく、どのアプリでもカメラが見つかりません。

調べてみると、2013 年ごろからの Intel の MacBook には、内蔵カメラが USB ではなく PCI Express でつながっている機種があり、Linux にはそのドライバーが入っていないためでした。有志が作っているドライバー [facetimehd](https://github.com/patjak/facetimehd) を入れたら、映るようになりました。そのときの手順です。

**カメラを使わないなら、何もしなくてかまいません。** Tewatashi のほかの機能はそのまま使えます。USB のカメラをつなぐ方法もあり、多くはドライバーを入れずに使えます。

## 入れる前に知っておきたいこと

- facetimehd は実験的なドライバーで、Ubuntu に付いてくるものではありません。私の Mac では動きましたが、機種や Ubuntu のバージョンが違うと、うまくいかないかもしれません
- カーネルに組み込むものなので、`sudo` を使います。何をするコマンドか、見てから実行してください
- カメラを動かすためのファームウェアは、手順の中で Apple のサーバーから直接ダウンロードします
- Ubuntu のアップデートでカーネルが新しくなると、使えなくなることがあります（[使えなくなったとき](#使えなくなったとき)）
- やめたくなったら、[外す](#外す)の手順で元に戻せます

私が試したのは、MacBook Air（MacBookAir6,1）、Ubuntu 26.04、カーネル 7.0、facetimehd 0.7.2 の組み合わせです。

## 1. 対象のカメラか確かめる

ターミナルで、次を実行します。

```
lspci -nn -d 14e4:1570
```

`720p FaceTime HD Camera [14e4:1570]` と出れば対象です。何も出なければ、この手順では使えるようになりません。

## 2. 必要なものを入れる

```
sudo apt install git make curl xz-utils dkms linux-headers-generic linux-headers-$(uname -r)
```

## 3. ファームウェアを入れる

```
mkdir -p ~/facetimehd && cd ~/facetimehd
git clone https://github.com/patjak/facetimehd-firmware.git
make -C facetimehd-firmware
sudo make -C facetimehd-firmware install
```

## 4. ドライバーを入れる

前の手順と同じターミナルで、続けて実行します。

```
git clone -b 0.7.2 https://github.com/patjak/facetimehd.git driver
V=$(sed -n 's/^PACKAGE_VERSION=//p' driver/dkms.conf)
sudo mkdir /usr/src/facetimehd-$V
sudo cp -r driver/* /usr/src/facetimehd-$V/
sudo dkms install -m facetimehd -v $V
sudo modprobe facetimehd
```

途中で `0.7.0.1` と出ますが、0.7.2 の設定ファイルに前の番号が残っているだけなので、そのままで大丈夫です。私の Mac でもそう出ました。

## 5. 確かめる

```
ls /dev/video*
```

`/dev/video0` などが出れば成功です。Tewatashi の「渡すもの」で「カメラ」を選ぶと、カメラを開いて写真を撮れます。次からは、Ubuntu を起動すると自動で使えます。

`~/facetimehd` のフォルダーは、消してもかまいません。

## ふたを閉じるときの注意

**カメラを使ったままふたを閉じてスリープに入ると、次に開いたとき、カメラの画面が真っ黒になることがあります。** 私の Mac でも起きました。facetimehd 0.7.2 のドライバーが異常停止するためで、再起動すると直ります。

Tewatashi は 0.4.0 から、スリープに入る前に自動でカメラを止めるので、そのままふたを閉じられます。0.3.0 を使っているときや、ビデオ会議など、ほかのアプリでカメラを使っているときは、先にそのアプリを終了してから閉じてください。

## 使えなくなったとき

Ubuntu のアップデートのあとにカメラが出なくなったら、次を実行します。

```
dkms status
```

今のカーネル（`uname -r` で出る番号）の行に `facetimehd` が無ければ、新しいカーネルに合わせたビルドに失敗しています。[facetimehd のページ](https://github.com/patjak/facetimehd)で、新しいバージョンが出ていないか確かめてください。

## 外す

カメラを使っているアプリを終了してから、実行します。

```
V=$(dkms status facetimehd | sed -n 's|^facetimehd/\([^,]*\),.*|\1|p' | head -n 1); echo "$V"
```

`0.7.0.1` のような番号が出たら、続けて実行します。番号が出なければ、ここで止めてください。

```
sudo modprobe -r facetimehd
sudo dkms remove -m facetimehd -v "$V" --all
sudo rm -r "/usr/src/facetimehd-$V" /lib/firmware/facetimehd
```
