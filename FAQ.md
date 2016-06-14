#Frequently asked questions - FAQ
---
This page tries to answer some of the most frequently asked questions. If you have any problem when using **do-mpc**, please do not hesitate to contact us. We will do our best to provide you with a quick answer.

## - I have a CasADi error, what should I do?
Make sure that you have installed the version 3.0.0 of CasADi if you are using version 2.0.0 of **do-mpc**. **do-mpc** only works with those versions. We will make our best to keep the code updated as long as CasADi gets developed.

## - I have a Python error, what should I do?
Make sure that you have installed 2.7.x version of Python. **do-mpc** has been completetly tested only for these versions.

## - My optimization runs very slow, what should I do?
The precompiled version of IPOPT that comes with CasADi uses 'mumps' as linear solver. To achieve a much better performance (sometimes even orders of magnitude faster) it is highly recommended to install better linear solvers, as the one provided by HSL. More details and instructions can be read [here] (http://www.hsl.rl.ac.uk/ipopt/)
******
Please do not hesitate to contact us in case of any problem when using **do-mpc**