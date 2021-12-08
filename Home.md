### Delphi用EPUB作成ユニットEpubGen

> このユニットは電子書籍用フォーマットであるEPUB3.2仕様に準拠した日本語縦書き用のEPUBファイルを作成するためのものです。

> Delphi XE2で作成していますので、XE2以前のバージョンでは動作するかどうか不明です。

### 公開関数・変数
    InitializeEpub(TEpubInfo)　：新しいEpubファイルの作成を準備します
    EPubAddPage(TEpisInfo)　 　：１話分の情報を追加します
    FinalizeEpub               : 追加した全ての情報を元に目次ファイルを構成してEPUBファイルを出力する

    ZipPath             ZIP.EXEのフルパス名を指定する（初期値は'zip.exe'）
                        zip.exeにパスが通っている場合は省略可
    　　　　　　　　　TEpubInfo  ：Epubファイルを作成するための基本情報
      引数   TEpisInfo  追加する１話の情報

