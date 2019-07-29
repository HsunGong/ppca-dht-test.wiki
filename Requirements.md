## only use packages provided by offical-golang

## Preparation

go get -u -v github.com/fatih/color

## Implement interface in `your file`

**一切以实物(具体代码)为准**

- `interface.go` (**Details can be seen in code**)
```go 
type dhtNode interface {
    	Get(k string) (bool, string)
	Put(k string, v string) bool
	Del(k string) bool
	Run()
	Create()
	Join(addr string) bool
	Quit()
	Ping(addr string) bool
}
```
## `Replace given function` with your code

- `userdef.go`
```go
func NewNode(port int) dhtNode {
    // your code
}
```

<!--
## Specially of `Run(wg *sync.WaitGroup)`
`Run(wg *sync.WaitGroup)` needs `WaitGroup`

- Implement of `Run()`

```go
// in func (n *dhtNode) Run(wg *sync.WaitGroup)
defer func() {
	// your code
}()
```

### Explain: We will use `wg` to simulate dht crash

Simulate real program crash, where a small program can still remained only to free up space.

### Restrict: Only `free up space operation`  is allowed in `your code`

- It means can not use function like `notify` to remain other nodes that this node is quiting.

- we will check later in `code review`

### Give an e.g.
```go
	defer func() {
		rpc.listener.Close()
		close(n.message)
	}()
```
-->

## TODO(never mind): dht-additive