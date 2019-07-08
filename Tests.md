## Test(beta)
  
#### Range

- nodes in DHT network >= 50
- `<key, value>` in DHT network >= 1500
- Give some time for your network to resume stable.

### Contents

#### Requirements

(1) Implement this interface in `interface.go`
```go 
type dhtNode interface {
    Get(k string) (string, bool)
	Put(k string, v string) bool
	Del(k string) bool
	Run(wg *sync.WaitGroup)
	Create()
	Join(addr string) bool
	Quit()
	Ping(addr string) bool
}
```

<!-- type dhtNode interface {
    Get(k string) (string, bool)
    Put(k string, v string) bool
    Del(k string) bool
    Run(wg *sync.WaitGroup)
    Create()
    Join(addr string) bool
    Quit()
    Ping(addr string) bool
} -->

(2) Overwrite in `userdef.go`
`NewNode()`

#### Tests

- standard test
  > get, put, del, join, quit, ping
- standard test of additive functions
  > append info in `<k, v>`\
  > del_append info in `<k,v>`

- additive test
  > get, put, del, join, quit, ping\
  > force quit\
  > load(max nodes and max data)\
  > unstable put and get\
  > mixed put, get, join, quit

<!-- - 初始时由一个 DHT 节点组成网络
- 循环五次：
> A. 向网络中加入 15 个节点
> B. 选择 5 个节点退出网络
> 每次一个节点加入/一个节点退出后等待 3s
- 上述的 A, B 操作之后均进行：
> 等待 30s
向 DHT 网络中插入 300 个键值对
在网络中现有的键中随机选择 200 个进行查询操作并验证正确性
从网络中现有的键中随机选择 150 个删除 -->

## Score
- 10% - learn go of navie protocol
- 60% - DHT tests
- 30% - Applications with stable network
