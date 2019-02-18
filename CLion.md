## cmakeList.txt文件

出现编写cmakeLists.txt文件，在项目目录下写好后，怎么include和add 打开文件都是not in project状态
最后新建环境，在代码module 1新建cmakeLis.txt文件(与src目录同级)，include("../module2") 解决
```cmake
project
    module2
        src
        include
        lib
    module1
        src
        include
        lib
        cmakeList.txt 

***

cmake_minimum_required(VERSION 3.12)
project(project1)

set(CMAKE_BUILE_TYPE DEBUG)
set(CMAKE_CXX_STANDARD 14)
SET(CMAKE_CXX_FLAGS_DEBUG "-g  -Wall")

AUX_SOURCE_DIRECTORY(./src DIR_SRCS)

include_directories(./include)
include_directories(../module2/include)
ADD_EXECUTABLE(exec ${DIR_SRCS})
```