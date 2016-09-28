### TinyAPRS 参数配置一览

| NAME          | DESCRIPTION                | DEFAULT                   | NOTE                             |   |
|---------------|----------------------------|---------------------------|----------------------------------|---|
| server        | IS服务器地址，可以带端口号 | rotate.aprs2.net:14580    |                                  |   |
| mycall        | gate呼号                   | N0CALL                    |                                  |   |
| pass          | IS服务器验证密码           | -1                        |                                  |   |
| filter        | IS服务器接收过滤条件       | r/30.2731/120.1543/50     |                                  |   |
| beacon.symbol | 信标符号                   | R&                        |                                  |   |
| beacon.lat    | 经度                       | 3012.48N                  |                                  |   |
| beacon.lon    | 纬度                       | 12008.48E                 |                                  |   |
| beacon.phg    | PHG数据                    |                           | 未启用                           |   |
| beacon.text   | 信标文字                   | 431.040MHz iGate/TinyAPRS |                                  |   |
| logfile       | 日志文件路径               | /var/log/tinyaprs.log     |                                  |   |
| tnc0.device   | 第一个TNC的设备路径        | /dev/tty.USB0             | 最多支持0,1,2,3四个设备          |   |
| tnc0.model    | 设备型号                   | tinyaprs                  | 目前只支持tinyaprs               |   |
| tnc0.name     | 设备名称                   |                           | 未启用                           |   |
| tnc0.init     | 设备初始化命令串           |                           | 用于初始化或者切换模式。尚未启用 |   |


#### 配置SAMPLE
  ```
#
# The TinyAPRS Configuration
#

server = rotate.aprs2.net:14580
callsign = BG5HHP-13
passcode = -1
filter = r/30.2731/120.1543/50
tnc0.device = /dev/ttyUSB0
tnc0.model = tinyaprs
beacon.symbol = R&
beacon.lat = 3014.46N
beacon.lon = 12008.44E
beacon.text = Greetings from iGate/TinyAPRS
logfile = /var/log/tinyaprs.log
   ```