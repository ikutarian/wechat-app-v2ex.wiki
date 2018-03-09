## API请求次数限制

默认情况下，每个 IP 每小时可以发起的 API 请求数被限制在 120 次。可以在 API 返回结果的 HTTP  Header 中找到 Rate Limit 信息

```
X-Rate-Limit-Limit: 120
X-Rate-Limit-Reset: 1409479200
X-Rate-Limit-Remaining: 116
```

对于能够被 CDN 缓存的 API 请求，只有第一次请求时，才会消耗 Rate Limit 配额。

## 热门主题

相当于首页右侧的 10 大每天的内容。

https://www.v2ex.com/api/topics/hot.json

## 最新主题

相当于首页的“全部”这个 tab 下的最新内容。

https://www.v2ex.com/api/topics/latest.json

## 根据提供信息取主题

https://www.v2ex.com/api/topics/show.json

接受参数：（任选其一）

* username: 根据用户名取该用户所发表主题
* node_id: 根据节点id取该节点下所有主题
* node_name: 根据节点名取该节点下所有主题

## 所有节点

获取V2EX上所有节点

https://www.v2ex.com/api/nodes/all.json