# Speed boosts with GSL
To speed up the calculation of the ray tracing and attenuation lengths, we have provided a python wrapper to a C++ implementation of the 2D ray solving and attenuation length integral. **Usage of the wrapper accelerates the calculation by roughly a factor of 10**.

This speed boost arises because the C++ implementation relies on calls of the pure-C GNU Scientific Library (GSL), which is about 100x faster than the Scipy based one. We lose about a factor of 10 in the python wrapper and some conversion overhead, but the boost is still considerable.

**If you do not want to utilize this speed boost, or don't want to mess with the GSL dependency, you can ignore this page altogether**. The analytic ray tracing class should auto-detect if you're configured to utilize the C++ implementation, and proceed with a completely python based implementation if not.

## How to Use

This C++ implementation is located in [SignalProp/CPPAnalyticRaytracing](https://github.com/nu-radio/NuRadioMC/tree/master/NuRadioMC/SignalProp/CPPAnalyticRayTracing). The wrapper is `wrapper.pyx`.

To utilize the C++ implementation, you will need to have a working installation of GSL, and have the environment variable `GSLDIR` active and pointing to your installation of the GSL libraries. You will also need to have `GSLDIR` in your `LD_LIBRARY_PATH`.

You only need to compile the C++ implementation once. The command to use is: `python setup.py build_ext --inplace`.

If you want to use the C++ implementation as a standalone program, it also comes with a Makefile. Further instructions are located in the directory's [README](https://github.com/nu-radio/NuRadioMC/blob/master/NuRadioMC/SignalProp/CPPAnalyticRayTracing/README.md).

## "But I don't wanna mess with GSL..."

It's worth noting that GSL is extremely common in scientific computing environments. If you're running on a supercomputer cluster, **it's almost certainly already installed**. 

In it's "Python only mode", the speed bottleneck in NuRadioMC is the ray tracing. So if you intend to simulate lots of neutrinos, you'd probably benefit a lot by compiling the GSL library.