# Compile network
Sergification is the process of compiling a caffe prototxt network specification along with the weights into an efficient CPU network implementation. To sergify a network, you first need to run the following docker container
```
sudo docker run -it -v /opt/intel/licenses:/opt/intel/licenses -v /import:/import seunglab/pznet:devel
```
Because Intel C++ Compiler (ICPC) is required for sergifying, you must mount the **local folder with use_server.lic** onto **/opt/intel/licenses**. ICPC will not work without a proper license file. You can find the license file on **Eyewire Slack #intel**. 

Once in the container, you can run:
```
/opt/znnphi_interface/code/scripts/sergify.py -n {/path/to/net.prototxt} -w {/path/to/weights.h5} -o {/output/path}
```

Once this is done, you will have your sergified network in the specified output folder. Note that there are several components in a compiled network, and thus a compiled network is **the whole output folder**, not any particular file in it.

You can also specify the number of cores with `-c` and the number of hyperthreads per core with `--ht`. Default is 2 cores with 2 hyperthreads per core. Use `-h` for help.

**IMPORTANT**: the output tensor of your network has to be named "output". 
