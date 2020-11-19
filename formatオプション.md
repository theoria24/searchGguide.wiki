`-f`, `--format` オプションで検索結果の日時の表記を指定できます。

引数を`"`等で囲めばスペースを含むフォーマットを指定できます。

## 例
`ruby -f "%Y年%m月%d日 %H時%M分" KEYWORD`

## 使用可能な形式
[Time#strftime (Ruby リファレンスマニュアル)](https://docs.ruby-lang.org/ja/latest/method/Time/i/strftime.html) を参照してください。  
`Time#strftime`を使用しているので`Date#strftime`のみで使える形式は使用できません。