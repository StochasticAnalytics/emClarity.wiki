= GPU related =

**_I am running on Volta architecture and emClarity seems to be slooooow_**

Matlab pre-compiles all of their gpu code specifically for each arch, and links to this whenever emClarity is compiled. They have not yet caught up to the newest arch which means that

 **_ALL_ the gpu code is compiled at run-time** 

for every call to emClarity. Fortunately setting a couple of environmental variables to increase the size of the default cache, allows this to be done just once, instead of every time emClarity is run.

Here are the lines I've added to my own ~/.bashrc

`# On the titan Vs the matlab command gpuDevice takes ~ 3 minutes unless you bump up the cache size, then it is ~ 3 sec`

`export CUDA_CACHE_MAXSIZE='2147483648'`

`export CUDA_CACHE_DISABLE=0`

`export CUDA_CACHE_PATH='/groups/grigorieff/home/himesb/.matlab/cudaCache`
