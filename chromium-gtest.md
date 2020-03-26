1 编译chromium中gtest
 gn gen out/unittest
 ninja -C out/unittest -j2000 -l50 net_unittest

2 net_unittest帮助命令
  out/unittest/net_unittest -h

3 net_unittest支持的gtest集合
  out/unittest/net_unittest --gtest_list_tests

4 执行gtest
  out/unittest/net_unittest --gtest_filter=<模块名称>

5 查看gtest代码
  某模块保护*Test.cpp，打开该文件后，包含TEST_F(xxx, yyy)中的yyy即为--gtest_filter后面的模块名称。
  如：
  TEST_F(HTMLVideoElementTest, setBufferingStrategy_UserPause)
  out/unittest/net_unittest --gtest_filter=setBufferingStrategy_UserPause --single-process-tests
