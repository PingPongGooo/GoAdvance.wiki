

runtime.GOMAXPROCS 控制当前使用的cpu核数。

```
package main

import (
	"fmt"
)

func main()  {
	fmt.Println(runtime.GOROOT())
	fmt.Println(runtime.Version())
	fmt.Println(runtime.NumCPU())

	//n := runtime.GOMAXPROCS(1)  // n代表上一次设置的cpu核数
	for{
		go fmt.Print(0) // 子go程

		fmt.Print(1) // 主go程
	}

}
```