``# Installing Chrome
1. Install Chrome Package

`wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb`

2. 

`sudo apt install ./google-chrome-stable_current_amd64.deb`

# Installing Cmake
```
cd Downloads
sudo apt install build-essential libssl-dev
wget https://github.com/Kitware/CMake/releases/download/v3.20.2/cmake-3.20.2.tar.gz
tar -zxvf cmake-3.20.2.tar.gz
cd cmake-3.20.2

./bootstrap --prefix=$HOME/cmake-install
make 
make install
export PATH=$HOME/cmake-install/bin:$PATH
export CMAKE_PREFIX_PATH=$HOME/cmake-install:$CMAKE_PREFIX_PATH
```

# Installing PyBind 
```
git clone https://github.com/pybind/pybind11.git 
cd pybind11 
mkdir build 
cd build 
cmake .. 
make install
```

