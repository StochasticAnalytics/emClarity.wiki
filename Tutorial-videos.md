# Introductory 

_you may need to increase your streaming resolution on YouTube to <u>720p or 1080p</u> in order to read details clearly_

## Docs 

* [[ Tutorial_vs_1.1.7   | https://github.com/bHimes/emClarity/blob/master/docs/emClarity_tutorial_v-1.1.7.pdf ]]

## Other notes

<details><summary>Phase plate data</summary><p>
Data collected using a phase plate have only limited support in emClarity:
    * It is assumed that you moved to a new area for each tomogram
    * It is assumed that you have calculated the expected phase plate shift evolution over your data collection. E.g. for [TODO link ribo paper] the phase shift is predicted to start around 0.35*pi and end around 0.55*pi. 

    * Set PHASE_PLATE_SHIFT=[0.35,0.55]
    * Set your defocus estimate and search range closely. I am not sure if overfocus conditions will be properly fit.

* This is currently broken - I'm just going to integrate CTF find as soon as I can. Sorry: /


</p></details>


## Videos 

* [[Overview on info related to emClarity (4:30) | https://www.youtube.com/watch?v=hpYcwvGIGts/ ]]
* [[ Coarse alignment with Imod/etomo (30:01)| https://youtu.be/T1daQYxHmy4/ ]]
* [[ Initial CTF estimation (14:56)|https://youtu.be/cC6Ei-L_5yc/ ]]
* [[Select regions for reconstruction (8:21)| https://www.youtube.com/watch?v=G6K-EV2Yngc/ ]]
* [[Template matching - setup and run (9:35)| https://www.youtube.com/watch?v=B6IA0TzeW7k/ ]]
* [[ Template matching - editing the results (13:14) |https://www.youtube.com/watch?v=TiEP6y38zog/ ]]

~~2d CTF correction (5:28)~~
* 2d corrected tilt-series exist only transiently and are generated automatically during 3d CTF correction. This program is fully deprecated.
* [[Initialize project, Average, Align (14:52)| https://www.youtube.com/watch?v=Aogz2I81DAM/ ]]

<details><summary></summary><p></p></details>