Inference Engine

1. Ubuntu 16.04 install
2. sudo apt-get update
3. sudo apt-get dist-upgrade
4. sudo reboot
5. Download rocm 1.6.4 and install 4.11.0-kfd-compute-rocm-rel-1.6-180
    * http://repo.radeon.com/rocm/archive/apt_1.6.4.tar.bz2 -- download the package and untar
    * mkdir rocm
    * mv apt_1.6.4 rocm/
    * cd rocm
    * mkdir kfd-deb
    * find apt_1.6.4/ -name "*.deb" -exec mv "{}" kfd-deb/ \;
    * sudo dpkg -i *.deb (will give you a few errors)
    * sudo apt-get install -f (fix errors)
    * sudo dpkg -i *.deb (will install all packages)
    * sudo apt-get install -f (no errors to fix)
    * sudo apt autoremove
    * sudo reboot
6. uname -r (should give you -- 4.11.0-kfd-compute-rocm-rel-1.6-180) 
   * cd /opt/rocm/opencl/bin/x86_64/
   * ./clinfo -- if sucess, rocm 1.6.4 install sucessful
7. install deps form github, follow github instructions
    * install rocm-cmake
    * install MIOpenGEMM
    * install MIOpen (using cmake -DMIOPEN_BACKEND=OpenCL)
    * install protobuf
    * install opencv (cmake -DWITH_OPENCL=OFF -DWITH_OPENCLAMDFFT=OFF -DWITH_OPENCLAMDBLAS=OFF -DWITH_VA_INTEL=OFF -DWITH_OPENCL_SVM=OFF ../../opencv-3.3.0/ -- turn off opencl deps)
8. install amdovx-modules
    * export PATH=$PATH:/opt/rocm/bin
    * export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/rocm/lib
9. run annInference server and client, now you can run your models and dataset.