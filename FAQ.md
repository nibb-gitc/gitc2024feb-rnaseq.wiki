### samtools flags した時に一番前に出る数字
```
samtools flags 83
0x53	83	PAIRED,PROPER_PAIR,REVERSE,READ1
```
「0x53」　は、頭の「0x」が「この先は16進数」という意味であり、83を16進数で表すと53になる。<br>
なぜ16進数も併記しているのか...？　　はわかりません

---

### R

作業ディレクトリの設定

メニューからその他→作業ディレクトリの変更(command+D)　でディレクトリ選択

またはsetwd("ディレクトリ名") で選択

---

### data以下のファイルを消してしまった、改変してしまった。復活したい。

（方法１）bias5の講師用のホームディレクトリにオリジナルデータがあります。講師用のホームは、/home/courset1 です。

例　IU/etec_1.fq を復活させる場合。

```
$ cp /home/courset1/data/IU/etec_1.fq ./
```

（方法２）フルのデータセットは以下からダウンロードできるのでそこから復活する。

  * https://www.nibb.ac.jp/

bias5環境にて
```
$ mkdir download
$ cd download
$ wget https://www.nibb.ac.jp/cproom/gitc/nibb_gitc_rnaseq_20210310.tar.gz
$ tar xzvf nibb_gitc_rnaseq_20210310.tar.gz
```
downloadディレクトリ以下にオリジナルのdataディレクトリが解凍されます。

（方法３）rsyncを使う。

rsyncは途中でコピーが止まった場合、再開(resume）できるのがメリット。

```
$ rsync -avH couseXX@bias5.nibb.ac.jp:~/gitc/data ./
```
---

### HomebrewでインストールしたHISAT2でエラーが出る

MacOS環境のHomebrewでHISAT2をインストールしてHISAT2を実行した際に、以下のようなエラーが出ることがあります。

```
$ hisat2-build
/xxxx/yyyy/genome.fa
genome_index dyld: Symbol not found:
__ZNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEED1Ev   Referenced from: /usr/local/Cellar/hisat2/2.1.0/bin/hisat2-build-s  
Expected in: /usr/lib/libstdc++.6.0.9.dylib  in
/usr/local/Cellar/hisat2/2.1.0/bin/hisat2-build-s Abort trap: 6
```

これは既知の問題として取り上げられています。　参考）　https://www.biostars.org/p/328289/
そのため、バイナリから実行することを検討下さい。

まず、HISAT2のサイトに移動し、該当するバイナリをダウンロードします。
https://daehwankimlab.github.io/hisat2/download/

解凍すると、フォルダにhisat2一式があります。
このまま実行できるので、このディレクトリに移動し、 

```
./hisat2
```

でhisat2を実行できます。

初回起動時のみ、最近のMacOSでは、開発元を検証できない場合の警告が表示されます。
![Link Text](https://github.com/nibb-gitc/gitc2021sep-rnaseq/blob/main/images/hisat2_1.png "hisat2_1.png")

この場合、一旦キャンセルしたあと、「システム環境設定」→「セキュリティとプライバシー」→「一般」を見ると、"hiast2からのソフトを許可します"という選択肢があります。これをOKすると、該当の警告はでなくなります。
![Link Text](https://github.com/nibb-gitc/gitc2021sep-rnaseq/blob/main/images/hisat2_2.png "hisat2_2.png")
![Link Text](https://github.com/nibb-gitc/gitc2021sep-rnaseq/blob/main/images/hisat2_3.png "hisat2_3.png")

成功例：
```
% ./hisat2
No index, query, or output file specified!
HISAT2 version 2.2.1 by Daehwan Kim (infphilo@gmail.com, www.ccb.jhu.edu/people/infphilo)
Usage: 
  hisat2 [options]* -x <ht2-idx> {-1 <m1> -2 <m2> | -U <r> | --sra-acc <SRA accession number>} [-S <sam>]

  <ht2-idx>  Index filename prefix (minus trailing .X.ht2).
  <m1>       Files with #1 mates, paired with files in <m2>.
             Could be gzip'ed (extension: .gz) or bzip2'ed (extension: .bz2).
  <m2>       Files with #2 mates, paired with files in <m1>.
             Could be gzip'ed (extension: .gz) or bzip2'ed (extension: .bz2).
  <r>        Files with unpaired reads.
             Could be gzip'ed (extension: .gz) or bzip2'ed (extension: .bz2).
  <SRA accession number>        Comma-separated list of SRA accession numbers, e.g. --sra-acc SRR353653,SRR353654.
...（以下略）
```

---

### ssh -X と -Y の違い

sshのオプションでX11フォワーディングをする場合、オプションとして -X と -Y のいずれかを選択する必要がある。この違いはリモート先を信頼するサーバとして扱うか、という違いがある。

 -X の場合は接続先を信頼しないサーバとして取り扱い、グラフィカルなデータを送信するのみになる。
 -Y の場合は接続先を信頼するサーバとして取り扱い、グラフィカルなデータのみならずssh接続によるデータの改変などが可能になる。

セキュリティ的には -X を使うべきである。ただし -X ではデータ改変がされないことから、X11 forwarding でエラーが出る可能性があるため、そのような場合は（相手先は信頼できるサーバであることを前提として） -Y を使用することを検討してもよい。

StackExchangeからの引用

```
If you use ssh -X remotemachine the remote machine is treated as an 
untrusted client. So your local client sends a command to the remote 
machine and receives the graphical output. If your command violates 
some security settings you'll receive an error instead.

But if you use ssh -Y remotemachine the remote machine is treated 
as a trusted client. This last option can open security problems. 
Because other graphical (X11) clients could sniff data from the 
remote machine (make screenshots, do keylogging and other nasty stuff) 
and it is even possible to alter those data.
```