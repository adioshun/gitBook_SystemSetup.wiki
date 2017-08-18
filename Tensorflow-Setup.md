# Tensorflow Setup

## 1. pip 이용 설치

```bash
export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-0.12.1-cp34-cp34m-linux_x86_64.whl
pip install --ignore-installed --upgrade $TF_BINARY_URL

# install tensorflow-gpu
``` 
## 2. Conda 이용 설치


```bash
conda install tensorflow 
conda install tensorflow-gpu
# conda install -c conda-forge tensorflow
``` 

-Tensorflow(GPU) 설치

> CUDA installation : [외부링크참고](https://github.com/adioshun/Blog_Jekyll/blob/master/2017-07-18-CUDA_CuDNN_Installation.md)


> `apt-get install -y libcupti-dev`  #에러발생 "/sbin/ldconfig.real: /usr/lib/nvidia-375/libEGL.so.1 is not a symbolic link"

> libcudnn.so.5: cannot open shared object file 
> - ldconfig -v 로해당라이브러리위치확인
> - LD_LIBRARY_PATH="/usr/local/cuda-8.0/targets/x86_64-linux/lib
> - export LD_LIBRARY_PATH
> - echo $LD_LIBRARY_PATH