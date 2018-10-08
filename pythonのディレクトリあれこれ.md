#### 親より前のディレクトリを参照
```python
cur = os.path.dirname(os.path.abspath(__file__))
os.path.abspath(cur + '/../../')
```

例)

```/hoge/bar/foo/path/your/directory/file.py``` から```/hoge/bar/foo```へのパス
```
import os
import sys

cur = os.path.dirname(os.path.abspath(__file__))     # /hoge/bar/foo/path/your/directory

os.path.abspath(cur + '/../../../')                  # /hoge/bar/foo

```
