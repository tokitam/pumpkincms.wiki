
### ツールチップ tooltip を付けるには
HTML中で次のように記述
```
F-15は、アメリカ合衆国の<a rel="tooltip" data-toggle="tooltip" data-placement="bottom" 
title="マクドネル・ダグラスは、かつてのアメリカの大手航空機製造会社である。">マクドネル・ダグラス</a>社（現ボーイング社）の
開発した制空戦闘機。
```

### scaffold で使われるテンプレートを変更する

module/モジュール名/form/form_config.php の定義に追加。
```
'list_php' => 'ファイル名', // 一覧表示を変える
'form_php' => 'ファイル名', // 追加・更新のフォームを変える
'detail_php' => 'ファイル名', // 詳細表示・削除確認画面を変える
```

