## Issues

### Search API

Subsonic API中关于搜索的部分，本项目中使用`<host>/rest/search2`，对于**新版本**的Subsonic，`search2`API**不包含**艺人结果的专辑数量，因此如果用户的版本从`search2`的结果中无法获取到`artist/<index>/albumCount`，则显示"/"，移动版的netPlayer则不会显示专辑数量。

另：Subsonic API中包含一个`search3`的API，这个API的搜索结果包含`artist/<index>/albumCount`，但是在新版本中使用这个API专辑标题从`title`变成了`name`，而在旧版本中这个API不存在`name`这个参数，因此本项目并没有使用这个API作为搜索。