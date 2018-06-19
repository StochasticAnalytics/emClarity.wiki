= GPU related =

_I am running on Volta architecture and emClarity seems to be slooooow_

Matlab pre-compiles all of their gpu code specifically for each arch, and links to this whenever emClarity is compiled. They have not yet caught up to the newest arch which means that _ALL_ the gpu code is compiled at run-time, for every call to emClarity. Fortunately setting a couple of environmental variables to increase the size of the default cache, allows this to be done just once, instead of every time emClarity is run.

Here are the lines I've added to my own ~/.bashrc
