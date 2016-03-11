## Install Dependencies
### Gnu/Linux

    sudo apt-get install libspeex-dev libspeexdsp-dev\
         libopencv-dev libavcodec-dev libavutil-dev

## Compile

    cd ~/retroshare/plugins/VOIP
    qmake && make clean && make
    cp libVOIP.so ~/.retroshare/extensions6

