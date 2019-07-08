## Preparation

go get -u -v github.com/fatih/color

## Implement interface we need

- `interface.go`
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

- Overwrite in `userdef.go`
```go
func NewNode(port int) dhtNode {
    // your code
}
```


## `Run()` needs `WaitGroup`

### What may write in your code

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


