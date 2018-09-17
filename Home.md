# Welcome to the **do-mpc** wiki!

<img src="https://github.com/do-mpc/DO-MPC/blob/master/documentation/logo_v2.png" width="200" alt="do-mpc logo." 
  align="right">
**do-mpc** is a set of Python scripts for the easy, efficient and modular implementation of Nonlinear Model Predictive Control (NMPC) and in particular of Robust NMPC methods. **do-mpc** divides the implementation of an NMPC controller into four modules (_model, optimizer, observer and simulator_). With this classification the implementation of a new NMPC requires only the redefinition of the corresponding module. In addition we provide automatic design of a multi-stage NMPC algorithm to consider explicitly uncertainty in the model.   

**do-mpc** strongly relies on third-party software. Especially the whole code is based on the use of [CasADi](https://github.com/casadi/casadi/wiki) for the formulation of the problem and on [Ipopt](https://projects.coin-or.org/Ipopt) for the solution of the resulting nonlinear programming problems.

It has been developed by Sergio Lucia and Alexandru Tatulea-Codrean during the time working at the Chair of Process Dynamics and Operations at TU Dortmund, Germany.
<BR>
# Installation Instructions
1. Install the required third party-software: CasADi, Python, IPOPT. The easiest way is to install a precompiled version of CasADi (see [CasADi Installation Instructions](https://github.com/casadi/casadi/wiki/InstallationInstructions)). This can be done for Linux, Mac and Windows. Please note that the current do-mpc version works for CasADi 3.4.4.

2. Download **do-mpc**:
  * In Linux & Mac: `git clone https://github.com/do-mpc/do-mpc.git do-mpc`
  * In Windows: Download git for Windows from [here] (https://git-scm.com/downloads) and proceed as for Linux or download the code directly as a .zip file directly from [here] (https://github.com/do-mpc/do-mpc/archive/master.zip)

3. Test the examples `cd do-mpc/code/examples/CSTR; python do-mpc.py`

# Citing **do-mpc**
If you use **do-mpc** for published work please cite it as:

S. Lucia, A. Tatulea-Codrean, C. Schoppmeyer, and S. Engell.  Rapid development of modular and sustainable nonlinear model predictive control solutions. _Control Engineering Practice_, 60:51-62, 2017.

Please do not forget to cite other software that is also used in your solution, in case you also use it (CasADi, Ipopt, ...).
# Get Started in 60 Minutes
1. Write the model equations in the file `template_model.py`
2. Describe the Optimal Control Problem (OCP) in the file `template_model.py`. The OCP description contains:
    - Initial Condition
    - Cost function
    - Constraints
3. Describe the controller parameters in the file `template_optimizer.py`
4. Describe the simulator parameters in the file `template_simulator.py`
5. Describe the observer in the file `template_observer.py`
6. Choose the plotting of the results by modifying `template_simulator.py`
7. Run **do-mpc** using `python do-mpc.py`

<!---
[//]: # (For more information you can download a preliminary user guide from [here](https://github.com/do-mpc/do-mpc/blob/master/documentation/user_guide.pdf))
-->

# FAQ
Go [here](https://github.com/do-mpc/do-mpc/wiki/FAQ) for a list of the most frequently asked questions

# Acknowledgements

Several people have contributed to the ideas and development of **do-mpc**. We want to thank especially:
* For their advice: 
    - Joel Andersson
    - Sebastian Engell
* For test cases, debugging, improvement ideas: 
    - Christian Schoppmeyer
    - Sankaranarayanan Subramanian
    - Sakthi Thangavel
    - Daniel Haßkerl
    - Clemens Lindscheid

* The DAE implementation in v2.0 of **do-mpc** is a contribution of Daniel Haßkerl, as described [here](https://www.researchgate.net/publication/309337997_Steady-state_optimization_and_nonlinear_model-predictive_control_of_a_reactive_distillation_process_using_the_software_platform_do-mpc). 