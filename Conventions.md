# General coordinates and transformations

<details><summary>Euler angle convention</summary><p>
The angles input to emClarity describe ZXZ active intrinsic rotations of the particles coordinate system. That is to say, the basis vectors describing the average particle in the microscope reference frame are rotated (positive anti-clockwise) around Z, the new X, and the new Z axis. The final transformation describes the coordinate system attached to any given particle in your data set.</p></details>

<details><summary>Interpolation</summary><p>
Given the above description of the Euler angles, the gridvectors calculated in matlab (micrscope basis) are transformed by Z1,X,Z2 and used to ask what is the density there, rotate it back into the microscope reference frame. To rotate an average from the microscope frame to the particle, the gridvectors are multiplied by -Z2,-X,-Z1.

* Most interpolation is linear and uses fast lookups in the texture memory on the GPU
* The 2D stacks are rotated, stretched, and shifted entirely in Fourier space (padded 2x) in order to reduce loss of high-resolution signal.
* Matlab 2018b supports spline interpolation on the GPU, and I will be testing this to see if it improves resolution in the final average. 
</p></details>

<details><summary></summary><p></p></details>