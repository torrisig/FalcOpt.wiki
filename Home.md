# Solving efficient nonlinear Model Predictive Control problems with FalcOpt.

**FalcOpt stands for First-order Algorithm via Linearization of Constraints for OPTimization. It allows the user to solve nonlinear Model Predictive Control problems via a novel first-order algorithm presented in [[1](https://arxiv.org/abs/1610.06834)]. This tool works in Matlab and it allows one to automatically generate the C code to solve a custom-made control problem, together with the MEX interface. It heavily exploits sparsity of the problem and it is specifically indicated for time-critical applications.**

The nonlinear Model Predictive Control problem that we aim to solve is:

![<opt problem>](http://mathurl.com/lmdwk5e.png)

where the index _j_ spans the predicted horizon state _x_ and input _u_ in the horizon _N_. The bounds satisfy _a_ < _b_  componentwise, _ck_ > 0 and _Q, P, R_ are positive semidefinite. The discrete-time dynamics, _f_, can be nonlinear and the nonlinear function _n_ can be nonconvex. Besides the dynamics, all of the other constraints can be missing.

## Installation

Add the folder +FalcOpt to your Matlab path. 

## Setting the problem

## FAQ

**What compiler is required?** 

For the mex compilation, a C compiler must be installed and correctly interfaced to Matlab. Use the command `mex -setup` in Matlab to check your current compiler. The software was successfully tested in Matlab 2016b with the following compilers:

* Linux: GCC compiler
* Mac: cLang compiler via XCode 7
* Windows: Visual Studio C++ 2015





