## 设置文件名，文件夹和分隔符
`__init__(self, po_filename, dir_name='', separator='-')`
一般来说分割后的文件和源文件可以放在一个地方一起上传，这样weblate可以将二者同步，如果有分开存放的必要可以设置dir_name。
这里的po文件名是源文件名，分隔符是分割文件名和数字后缀的。
默认分割后的文件名使用相同的文件名加上分隔符和数字后缀
如abc.po分割成abc-1.po/abc-2.po/.etc

## 分割文件
`cut_po_file(self, output_filename, **kwargs)`
- `output_filename`： 输出文件名
- `kwargs`: key-value参数，key需要为'byte_length'/'item_count'，来表示字节数或条目数
        