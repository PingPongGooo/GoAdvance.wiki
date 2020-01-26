Gosched

runtime.Gosched()用于让出CPU时间片，让出当前goroutine
的执行权限，调度器安排其他等待的任务运行，并在下次再获得CPU
时间轮皮的时候，从该出让cpu的位置恢复执行。


```
package main

import (
	"fmt"
	"runtime"
)

func main()  {

	go func(){
		for i := 0; i < 10; i++ {
			fmt.Println("this is goroutine testa")
		}
	}()


	for{
		runtime.Gosched()
		fmt.Println("this is main test")
	}
}

```