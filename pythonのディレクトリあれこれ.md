#### 親より前のディレクトリを参照
```python
cur = os.path.dirname(os.path.abspath(__file__))
os.path.abspath(cur + '/../../')
```