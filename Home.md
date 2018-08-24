makeself-archives should be opened encoded UTF-7.

So if you use the Kate texteditor of KDE, then set fallback-encoding to UTF-7.

unfortunately, Kate does not allow a modeline for encodings, e.g. the following is impossible:

### #kate: byte-order-mark off; encoding UTF-7;

![kate](https://i.imgur.com/JczSWdh.png)