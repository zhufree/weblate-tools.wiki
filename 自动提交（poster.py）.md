分割后的大量文本如果手动提交很费时费力，该工具用来自动登陆weblate后台并批量提交components。
## 设置站点网址和cookie
`__init__(self, site_url, cookie_filename)`
- `site_url`：weblate后台地址，`http://xyz.com/admin/`
- `cookie_filename`：代码中使用LWPCookieJar读取cookie，cookie文件格式形如：
```
#LWP-Cookies-2.0
Set-Cookie3: csrftoken="5BbOS93S0To93afVtNWn7PeWA4V6ILNh"; domain=".local";expires="Sat, 24-Jun-2017 06:17:25 GMT"; Path="/"
Set-Cookie3: sessionid="ze95l17d211jknlc2uvmi3f395xjcb3e"; domain=".local";expires="Sat, 09-Jul-2016 06:17:25 GMT"; Path="/"
```
保存为txt格式
## 批量提交
`post(self, num, project_id, comp_name, git_url, filename)`
假定一批po文件都是同一个名字+分隔符+后缀。
- num: 当前文件的后缀数字，一般用for循环
- project_id: 提交的project的id
- comp_name: component的名称
- git_url: 项目的git地址
- filename: 文件名前缀