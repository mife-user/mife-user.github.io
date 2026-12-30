---
title: 'Go Channel'
description: ""
date: 2026-12-30T18:17:05+08:00
lastmod: 2026-12-30T18:17:05+08:00
draft: false
tags: ["channel", "go"]
---

# 视频推荐

[腾讯 Go二面：golang channel的底层实现](https://www.bilibili.com/video/BV1GTm5YHEg1/?share_source=copy_web&vd_source=fede6b7cbc276e206b4820d9bc3249aa)

# 正文

go中channel的结构体
```go
type hchan struct {
	qcount   uint           // total data in the queue
	dataqsiz uint           // size of the circular queue
	buf      unsafe.Pointer // points to an array of dataqsiz elements
	elemsize uint16
	closed   uint32
	timer    *timer // timer feeding this chan
	elemtype *_type // element type
	sendx    uint   // send index
	recvx    uint   // receive index
	recvq    waitq  // list of recv waiters
	sendq    waitq  // list of send waiters
	bubble   *synctestBubble

	lock mutex
}
```

channel中，在有缓冲区时，会先查看是否有接收协程，如果有则直接将数据放入接收的协程并唤醒。这样似乎会造成后来的数据反而先发送出去了。但是在go运行时中不会出现这种同时存在等待队列且其中还有阻塞的接收协程的情况



go中hchan内部有一个buf缓冲区，以及两个等待队列：recvq（阻塞等待接收数据的sudog（goroutine包装）队列）和sendq（阻塞等待发送数据的队列），通过加锁看状态，这两个队列不会同时非空。也就是说，想要出现发送时明明发送队列有数据，但是后来的发送队列抢先发送到接收队列，说明这个时候，接收队列是有协程的，那么就不会出现发送队列有数据。

因为有锁的机制所以不会出现创建发送协程了，创建接收协程了，而出现创建发送时没有接受，创建接受时没有发送的情况。

关于锁：

channel内部使用的时运行时的互斥锁（hchan.lock，即 runtime.mutex），其会对buf，qcount，recvq，sendq和摘取sudog时操作，会有限的区尝试获取锁。在发送满了或者空了会用
gopark将G挂起。

为什么不是直接进入等待队列：很显然的是，如果一个锁会很快让出，那么直接休眠的成本会更大。休眠挂起会进入等待队列，且调度器，唤醒还需要把线程（OS 线程 / M）拉回运行队列。

关于关闭的广播通知：

1. 将closed置为1
2. 遍历并摘出 recvq 中的全部 sudog（置空 elem 指向的接收槽位，调用 goready 批量唤醒这些等待中的接收 G，实现广播）
3. 遍历并摘出 sendq 中的全部 sudog（同样唤醒这些阻塞发送方，让它们回到 chansend 后触发 panic: send on closed channel）

关于sudog
```go
type sudog struct {
	g *g
	next *sudog
	prev *sudog

	elem maybeTraceablePtr

	acquiretime int64
	releasetime int64
	ticket      uint32

	isSelect bool

	success bool

	waiters uint16

	parent   *sudog
	waitlink *sudog
	waittail *sudog
	c        maybeTraceableChan
}
```

可以看得到sudog中有个字段elem unsafe。Pointer,指向数据槽位，当发送方进入sendq时，elem指向发送方要发的值（如ch <- x 中x的地址）
