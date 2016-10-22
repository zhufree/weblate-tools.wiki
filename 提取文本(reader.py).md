## 从txt文件中提取文本
`read_txt(self, read_filename, output_filename=None)`

根据文本格式的不同，代码可能不适用，如果需要使用可以自行修改源代码，未来有可能修改为使用正则匹配内容的代码。
目前可以使用的格式为：
翻译条目的id和句子分两行，每两个翻译条目之间两个空行，
即用`\n\n`分割条目，`\n`分割id和句子。

## 从xlsx文件中提取文本
`read_xlsx(self, read_filename, sheet_num, id_column, en_column, ch_column,
                  start_row=1, end_row=None, output_filename=None)`

通过python的xlrd库实现读取xlsx文件，一般来说文件中id，句子和翻译在不同的列，知道列数并读取就可以了。