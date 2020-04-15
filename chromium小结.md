最近在接触chromium项目，不得不说这真是个庞大到工程。

说到chromium最先接触到应该就说它独有到gn+ninja编译工具，优点就不用说了，直接自行google。
首先下载源码编译什么到都直接从chromium官网上库，注意mac系统都话，chromium版本跟mac sdk要对应起来，不然编译不过。
其次无论是下载代码，还是编译都是一个耗时的过程，少则半天，多则一天。

编译和学习chromium首先要熟悉都是gn，gn是一个生成相应配置都命令，包括支持不同都平台配置，编译哪些模块等
1 生成配置的命令：
  gn gen out/Debug
2 添加编译选项的命令：
  gn args out/Debug
3 ninja --help是编译选项
  -v 打印出来编译命令
  -d list 
4 编译部分模块：
  ninja -C out/Debug net
5 查看模块依赖，以及编译时的各个参数：
  gn desc out/Debug net