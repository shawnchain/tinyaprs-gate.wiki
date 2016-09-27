## TinyAPRS iGate 设计笔记


#### 为什么要重新写一个iGate程序？

- APRX代码太乱太难维护
- 了解一下iGate的逻辑
- 需要一个小巧的iGate程序可以同时跑在路由器和嵌入设备中


#### 设计原则
- 纯C代码，没有malloc
- 单进程结合一个大LOOP
- select非阻塞IO操作
- 不用复杂的库函数(目前可以在uclibc里面跑)


#### 模块设计
- 每个模块都包括独立的 xx_init() xx_run()函数
- 在主程序逻辑中依次初始化模块，并且在循环中依次调用xx_run()
- TODO：添加一个task模块，重构每个模块在初始化的时候，注册自己的xx_run()函数到task列表，带任务优先级，这样可以简化main loop


#### 串口访问
  - 使用标准的posix接口来访问串口代码，因此struct termios数据结构是关键，里面有很多参数要设置，来支持波特率和校验位设置
  - 波特率设置必须要用宏定义，不能用数字，因为在不同的系统下(Linux/OSX)不同的值。open的阻塞操作也是和操作系统底层驱动相关。目前尚未能实现独占打开端口
  － 串口通过轮训select来进行读写操作
  － 以上逻辑封装在serial_port.c中


#### IO访问抽象
- IO访问的操作封装在io模块中，提供了io_linereader来读取一行，以及io_timeoutreader来持续读取直到读取超时。分别用来对应按行读取及流式读取两种模式
- io_reader提供回调函数，当满足条件（超时或者buffer满活着读到一行）时刻进行回调。
- 以上逻辑封装在io.c中
  
#### TNC模块
- TNC初始化
  - 模块内部设置一个状态机，分别对应 close|open|iit_request|ready|closing几种状态
  - tnc端口打开后，会发送init命令串，该命令穿可以在配置文件中设置。目前缺省发送 "?\n",TinyAPRS固件在配置模式下，会返回设备的信息。
  - 模块在发送了init命令后进入等待响应模式，如果设备在3秒内没有返回，则认为初始化超时。目前该步骤失败会输出警告日志，但是不会影响后续流程，且状态直接切换到ready.
  － 初始化完成（或者超时）后，模块已经ready。接着要发送模式切换命令给tnc，譬如发送"KISS ON\n"给设备切换到KISS模式。目前该步骤被省略，改为直接初始化kiss模块。
- 模块目前只支持TinyAPRS，但是可以很方便扩展支持其他的设备
- 模块发送部分采用了fifo buffer来缓存写入的数据，确保buffer满的时候目前看来除了增加程序复杂度以外，没其他特别的好处。
- 模块异常处理逻辑
  - 如果串口打开失败，则会每隔15秒重试，打开时间会每次递增30秒
  - 如果读取串口失败连续达到10次，则自动关闭串口，重复上述打开的逻辑

  
#### KISS模块
- KISS协议是一种简单的封装协议，其定义参见 http://www.ax25.net/kiss.aspx
- 支持KISS协议的TNC可以直接把接收到的ax25数据报文用KISS协议封装后，转发给上层应用。我们可以在应用层进行转发，中继等操作。
- KISS模块是基于IO Reader模型抽象的协议处理模块
- kiss_init需要指定：IOReader对象，tnc串口设备FD，buffer及大小，回调函数等参数
- 当主程序poll检测到tnc有数据可以读取，则程序直接调用reader->fnRead(&reader)来完成，后续可以封装到统一的IO函数中，并且将reader->fnXXX函数隐藏。


#### AX25模块

- 本模块解析来自TNC的ax25协议帧，解析成AX25Msg数据结构
- 目前该模块无状态，也没有ax25_init()函数，直接调用ax25_decode()即可完成报文解析
- ax25_print()将报文数据以TNC2 Monitor字符串格式打印。该格式用于发送给IS-Server,以及日志记录用。
- 该模块代码直接复制自tinyaprs－tnc固件
- AX25协议参见http://www.ax25.net/


#### IS-Server Connector模块
- 与rotate.aprs2.net：14580 创建socket连接
- 服务器地址可配置
