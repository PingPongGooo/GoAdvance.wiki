```
package main

import (
	"fmt"
	"net"
	"strings"
)

func HandlerConnect(conn net.Conn)  {
	defer conn.Close()
	addr := conn.RemoteAddr()

	fmt.Println(addr,"客户端成功连接！")

	// 循环读取客户端发送数据
	buf := make([]byte, 4096)
	for {
		n,err := conn.Read(buf)
		fmt.Println(buf[:n])

		if "exit\n" == string(buf[:n]){
			fmt.Println("服务器接收到客户端退出请求，关闭")
			return
		}

		if n == 0 {
			fmt.Println("服务器检测到客户端已关闭，断开连接！！！")
			return

		}



		if err != nil {
			fmt.Println("conn Read err:",err)
			return
		}
		fmt.Println("服务器读到数据",string(buf[:n])) // 使用数据
		// 完成小写转大写，回发给客户端
		conn.Write([]byte(strings.ToUpper(string(buf[:n]))))
	}

}

func main()  {
	//创建监听套接字
	listener, err := net.Listen("tcp","127.0.0.1:8001")

	if err != nil {
		fmt.Println("net.listen err:",err)
		return
	}
	
	defer listener.Close()
	
	// 监听客户端连接请求
	for {
		fmt.Println("服务器等待客户端连接。。。")
		conn, err := listener.Accept()
		if err != nil {
			fmt.Println("listener.Accept err:",err)
			return
		}

		// 具体完成服务端和客户端的数据通信
		go HandlerConnect(conn)
	}

}
```

nc 127.0.0.1 8001

```
服务器判断关闭：
Read 读客户端，返回0  ---- 对端关闭！
nc 命令发送数据时，默认在结尾自带 '\n'
```