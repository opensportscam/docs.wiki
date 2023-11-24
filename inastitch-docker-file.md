`
#https://github.com/inastitch/inastitch/wiki/Howto-build
#https://github.com/inastitch/inastitch
from ubuntu:focal
ARG DEBIAN_FRONTEND=noninteractive
RUN apt update
RUN apt install -y doxygen libpng-dev libpng++-dev cmake gcc g++ git libturbojpeg0-dev libglfw3-dev libgles2-mesa-dev libglm-dev curl bzip2 unzip 
RUN mkdir boost
WORKDIR /
RUN mkdir opencv_src
RUN mkdir inastitch

WORKDIR /boost
RUN curl -L -o boost.tar.bz2 https://boostorg.jfrog.io/artifactory/main/release/1.74.0/source/boost_1_74_0.tar.bz2
WORKDIR /opencv_src
RUN curl  -L -o opencv.tar.gz https://github.com/opencv/opencv/archive/4.4.0.tar.gz #https://github.com/opencv/opencv/archive/4.8.0.tar.gz

WORKDIR /inastitch
RUN git clone https://github.com/inastitch/inastitch.git

WORKDIR /boost
RUN tar --bzip2 -xf boost.tar.bz2 --strip-components=1
#WORKDIR boost
RUN ./bootstrap.sh --prefix=../local/
RUN ./b2 install link=static

WORKDIR /opencv_src
RUN tar -xf opencv.tar.gz --strip-components=1
RUN mkdir -p build
WORKDIR build
RUN cmake -DCMAKE_BUILD_TYPE=RELEASE -DCMAKE_INSTALL_PREFIX=../../local/ -DWITH_IPP=OFF -DINSTALL_C_EXAMPLES=OFF -DINSTALL_PYTHON_EXAMPLES=OFF -DBUILD_EXAMPLES=OFF -DBUILD_SHARED_LIBS=OFF ../
RUN make -j4
RUN make install
#RUN apt install -y doxygen libpng-dev libpng++-dev libboost-all-dev

WORKDIR /inastitch
RUN mkdir build
WORKDIR build
RUN cmake -DBOOST_INSTALL=/local/ -DOPENCV_STATIC_LIB_PATH=/local/ ../inastitch/
RUN make -j4

#RUN apt install gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu
#RUN echo "using gcc : arm : arm-none-linux-gnueabi-g++ ;" > $HOME/user-config.jam
#WORKDIR boost
#RUN ./b2 --clean-all -n
#RUN ./bootstrap.sh --prefix=../local/
#RUN ./b2 install link=static toolset=gcc-arm

#WORKDIR /opencv/build
#RUN make clean
#RUN CMAKE_SYSTEM_NAME= 


`