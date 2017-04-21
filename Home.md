# Solving efficient nonlinear Model Predictive Control problems with FalcOpt.

**FalcOpt stands for First-order Algorithm via Linearization of Constraints for OPTimization. It allows the user to solve nonlinear Model Predictive Control problems via a novel first-order algorithm presented in [[1](https://arxiv.org/abs/1610.06834)]. This tool allows one to automatically generate the C code to solve a custom-made control problem. It heavily exploits sparsity of the problem and it is specifically indicated for time-critical applications.**

The nonlinear Model Predictive Control problem that we aim to solve is:

![<opt problem>](http://mathurl.com/lmdwk5e.png)

where



