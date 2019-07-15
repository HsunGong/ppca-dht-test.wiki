
# Test of DHT (beta)

## Preparation

Satisify the [requirements](https://github.com/HsunGong/ppca-dht-test/wiki/Requirements/).

## Range

- nodes in DHT network >= 100
- `<key, value>` in DHT network >= 2000

- Will give some time for your network to resume stable.

## Contents

### Tests

- standard test
  > get, put, del, join, quit, ping
- standard test of additive functions
  > append info in `<k, v>`\
  > del_append info in `<k,v>`

- additive test
  > more about get, put, del, join, quit, ping\
  > force quit\
  > load(max nodes and max data)\
  <!-- > unstable put and get\ -->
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

- 70% - DHT tests
- 20% - Applications with stable network
- 10% - Bonus: more protocols of DHT; more app functions; tests suggestions

- DHT tests: 
> strong line: 1% wrong rate\
normal line: 3% wrong rate


> [1]: The actual score of this project will be adjusted by other groups' scores.

> [2]: More Bonus scores you get, the higher score you will achieve.