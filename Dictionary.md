遺伝子の特徴・範囲と遺伝子自体を対応させたいがdictionaryでは順番が保持されないので、対応できない。

そこで、collection.OrderedDictを使う。

OrderedDictはdictのサブクラスなので、apiはdictと同じである。

要素をupdateするとその順番も保持される。

[Pythonの順序付き辞書OrderedDictの使い方](https://note.nkmk.me/python-collections-ordereddict/)