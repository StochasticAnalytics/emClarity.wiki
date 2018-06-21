# GPU related
<details><summary>I am running on Volta architecture and emClarity seems to be slooooow</summary><p>

Matlab pre-compiles all of their gpu code specifically for each arch, and links to this whenever emClarity is compiled. They have not yet caught up to the newest arch which means that

_ALLthe gpu code is compiled at run-time_

for every call to emClarity. Fortunately setting a couple of environmental variables to increase the size of the default cache, allows this to be done just once, instead of every time emClarity is run.

Here are the lines I've added to my own ~/.bashrc

`# On the titan Vs the matlab command gpuDevice takes ~ 3 minutes unless you bump up the cache size then it is ~ 3 sec`

`export CUDA_CACHE_MAXSIZE='2147483648'`

`export CUDA_CACHE_DISABLE=0`

`export CUDA_CACHE_PATH='${pathToHome}/.matlab/cudaCache`
</p></details>

# Processing related

<details><summary>What exactly is a "cycle" (aka the chicken and the egg)</summary><p>

1. It is easiest to answer this from a Bayesian viewpoint, even though we only keep the top N likely parameters. A minimal cycle involves forming a _weighted expectation value_ (average) based on your current beliefs about the world (alignment parameters, CTF parameters, and resolution parameters.) This new world view is then compared to the data, and you update your beliefs based on your findings.

`emClarity avg paramN.m N RawAlignment`

`emClarity alignRaw paramN.m N`



2. Unlike any other sub-tomogram software, *emClarity* goes back to the tilt-series alignment. Any time this is updated, including the initial coarse alignment in IMOD, a cycle must start with two additional steps. Creating a transformed tilt-series, and then making your 3d reconstructions (tomograms.)

`emClarity ctf update paramN.m`  [ prior to sub-tomogram work `emClarity ctf estimate paramN.m tiltM` ]

`emClarity ctf 3d paramN.m`

`emClarity avg paramN.m N RawAlignment`

`emClarity alignRaw paramN.m N`

`emClarity removeDuplicates paramN.m N`    [ Generally run each time I step down the binning  ]

`emClarity tomoCPR paramN.m N`             [ Generally run each time I step down the binning  ]

 

3. If you are running a cycle where you are doing classification. (set parameter flgClassify=1)

- update and 3d ctf if required, but generally it is advisable to run at least one round of alignment following a tilt-series geometry update.

`emClarity avg paramN.m N RawAlignment`

`emClarity pca paramN.m N 0 `

`emClarity cluster paramN.m N`

`emClarity avg paramN.m N Cluster_cls`

`emClarity geometry paramN.m N Cluster RemoveClasses selectedClasses.mod STD`

`emClarity skip paramN.m N`

</p></details>
<details><summary></summary><p></p></details>