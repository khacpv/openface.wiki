### install.sh
```
# bin/bash
# run with 'sudo -H ./install.sh' or run with root

echo "installing prerequirements"

curl \
    -L https://github.com/cmusatyalab/openface/archive/0.2.1.tar.gz \
    -o openface-0.2.1.tar.gz

apt-get update && apt-get install -y \
    build-essential \
    cmake \
    curl \
    gfortran \
    git \
    graphicsmagick \
    libgraphicsmagick1-dev \
    libatlas-dev \
    libavcodec-dev \
    libavformat-dev \
    libboost-all-dev \
    libgtk2.0-dev \
    libjpeg-dev \
    liblapack-dev \
    libswscale-dev \
    pkg-config \
    python-dev \
    python-numpy \
    python-protobuf\
    software-properties-common \
    zip \
    && apt-get clean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

echo "extracting openface"
mkdir ~/openface
cp openface-0.2.1.tar.gz ~/openface
cd ~/openface
tar -xvzf openface-0.2.1.tar.gz

echo "installing torch lib"
curl -s https://raw.githubusercontent.com/torch/ezinstall/master/install-deps | bash -e
git clone https://github.com/torch/distro.git ~/torch --recursive
cd ~/torch && ./install.sh && \
cd install/bin && \
./luarocks install nn && \
./luarocks install dpnn && \
./luarocks install image && \
./luarocks install optim && \
./luarocks install csvigo && \
./luarocks install torchx && \
./luarocks install tds

echo "installing opencv-2.4.11"
cd ~ && \
    mkdir -p ocv-tmp && \
    cd ocv-tmp && \
    curl -L https://github.com/Itseez/opencv/archive/2.4.11.zip -o ocv.zip && \
    unzip ocv.zip && \
    cd opencv-2.4.11 && \
    mkdir release && \
    cd release && \
    cmake -D CMAKE_BUILD_TYPE=RELEASE \
        -D CMAKE_INSTALL_PREFIX=/usr/local \
        -D BUILD_PYTHON_SUPPORT=ON \
        .. && \
    make -j8 && \
    make install && \
    rm -rf ~/ocv-tmp

echo "installing dlib-19.0"
cd ~ && \
    mkdir -p dlib-tmp && \
    cd dlib-tmp && \
    curl -L \
        https://github.com/davisking/dlib/archive/v19.0.tar.gz \
        -o dlib.tar.bz2 && \
    tar xf dlib.tar.bz2 && \
    cd dlib-19.0/python_examples && \
    mkdir build && \
    cd build && \
    cmake ../../tools/python && \
    cmake --build . --config Release && \
    cp dlib.so /usr/local/lib/python2.7/dist-packages && \
    rm -rf ~/dlib-tmp

echo "installing python libs"
ln -s ~/torch/install/bin/* /usr/local/bin
apt-get update && apt-get install -y \
    curl \
    git \
    graphicsmagick \
    libssl-dev \
    libffi-dev \
    python-dev \
    python-pip \
    python-numpy \
    python-nose \
    python-scipy \
    python-pandas \
    python-protobuf \
    python-openssl \
    wget \
    zip \
    && apt-get clean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*


python -m pip install --upgrade --force pip

echo "installing openface"
cd ~/openface && \
    ./models/get-models.sh && \
    sudo -H pip2 install -r requirements.txt && \
    python2 setup.py install && \
    sudo -H pip2 install --user --ignore-installed -r demos/web/requirements.txt && \
    sudo -H pip2 install -r training/requirements.txt

sudo apt-get install libffi-dev libssl-dev
sudo pip install pyopenssl ndg-httpsclient pyasn1
sudo pip2 install opencv-python
sudo pip install numpy -U


echo "install completed"
#demos/web/start-servers.sh
```