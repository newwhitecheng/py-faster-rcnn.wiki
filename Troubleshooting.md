
# Troubleshooting
This file record the py-faster-rcnn and bugs that we've met. The purpose of this file is to provide a simple solution that worked for us and would probably work for you. 

1. error CUDAHOME

    ```Shell
    python setup.py build_ext --inplace
    Traceback (most recent call last):
    File "setup.py", line 58, in <module>
    CUDA = locate_cuda()
    File "setup.py", line 55, in locate_cuda
    raise EnvironmentError('The CUDA %s path could not be located in %s' % (k, v))
    EnvironmentError: The CUDA lib64 path could not be located in /usr/lib64
    Makefile:2: recipe for target 'all' failed
    make: *** [all] Error 1
    ```
    solution
    ```Shell
    export CUDAHOME=/usr/local/cuda-8.0
    cd ~/py-faster-rcnn/lib
    make
    ```
   
2. ./bin/sample_fasterRCNN: error while loading shared libraries: libcudnn.so.7: cannot open shared object file: No such file or directory

   **Note:** you might meet the above error. It's because you did not include `cuda/lib64`.
    ```Shell
    # solution
    export LD_LIBRARY_PATH=/usr/local/cuda-9.0/lib64:$LD_LIBRARY_PATH
    ```
   