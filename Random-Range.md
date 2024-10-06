```go
package main

import (
	"fmt"
	"math/rand/v2"
)

func main() {
	fmt.Println(randRange(1, 10))
}

func randRange(min, max int) int {
	return rand.IntN(max-min) + min
}
```