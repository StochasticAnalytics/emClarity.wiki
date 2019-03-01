2018-Dec-19

The new binary for [[emClarity_1.1.2 |https://drive.google.com/open?id=1bGYy2uyCZ0VB4bEYhgksnGKZeYpAEFt6]] is available, and follows the format you are used to, only now you unzip it rather than pulling it down from git


2018-Nov-14

I'm into the final stages of verifying the new update is working, including:

* phase plate data
* new option for ctf estimation adaption of ctffind4 including an automatic handedness check
* more accurate 3D-CTF (Ewald sphere) correction
* fixes for the newer options for ignoring select tilts and automatic generation of exposure statistics (no need for order file.)
* a number of important bug fixes, including one that was reducing the quality of the anisotropic filtering. [[Here's the expected result (map & one of the half-set masks) | https://drive.google.com/open?id=1Eg6J9ukxJpF6N1KQchrSJlKeLq_nVK5R]] obtained for the yeast 80s tutorial data from EMPIAR 10045. 

-------------------

I've uploaded the source code to the repo, which you are welcome to have a look at and tell me where I should have done things better ; )

--> You may need to move or delete your mcr cache, usually found at "~/.mcrcache9.3/emClar0"

--> If anybody has the newest arch (Volta, i.e. titan V or V100) please note that matlab has not caught up yet, and unless you change some settings, will compile ALL the GPU code every time you run a program which is awful. While I'll get some notes up on this eventually, please let me know if this is an immediate issue for you.


-Ben
