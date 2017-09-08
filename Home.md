Welcome to the New-BingPhoto wiki!
I have a new api
so bulid my code restart
^ _ ^

现在已知的API的接口http://www.bing.com/HPImageArchive.aspx
format指定返回的结果格式类型
idx指定日期，-1是明天，0是当天，以此类推
n指定返回的结果数量

现在的问题是，接口使用的域名是国际版域名，但是返回的始终是中国版的结果，我记得IT之家以前发过的一个接口（目前已失效）有一个mkt参数用来指定国家和地区的代码
经过研究我发现其实这个mkt参数应该还是存在的
这个API返回的json中有一个copyrightlink字段，后跟的URL中有一个mkt参数并且始终为zh-cn，但是这个URL的具体含义不是很清楚

你若知道关于这个API的详细用法，请告诉我，不胜感激