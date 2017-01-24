
## Install OpenMPI

If OpenMPI is not currently installed, one can build it from source and install it locally with the following steps.

Download the source files from the [OpenMPI website](https://www.open-mpi.org/software/ompi/v2.0/). Then follow the instructions [here](https://www.open-mpi.org/faq/?category=building#easy-build) to build it with CUDA support.

```bash
 $ gunzip -c openmpi-2.0.1.tar.gz | tar xf -
 $ cd openmpi-2.0.1
 $ export OMPI_HOME=$HOME/.local/
 $ ./configure --prefix=$OMPI_HOME --with-cuda=/opt/cuda-8.0/
   <...lots of output...>
 $ make all install
```

The OpenMPI package will be installed locally to `$OMPI_HOME` folder. Then make sure `$OMPI_HOME/lib` is on your `$LD_LIBRARY_PATH`, `$OMPI_HOME/bin` is on your `$PATH` and `$OMPI_HOME/include` is on your `$CPATH`.

Test its version:
```bash
 $ mpirun --version

mpirun (Open MPI) 2.0.1

Report bugs to http://www.open-mpi.org/community/help/
```

## Install mpi4py

You just installed OpenMPI locally. Follow the [mpi4py](https://mpi4py.scipy.org/docs/usrman/install.html#building) to build mpi4py against your local OpenMPI. 

Download the mpi4py release from [here](https://bitbucket.org/mpi4py/mpi4py/downloads). Untar the tarball and cd into it. Edit the OpenMPI section in mpi.cfg as follows.

```bash
# Open MPI example
# ----------------
[openmpi]
mpi_dir              = /export/mlrg/hma02/.local/
mpicc                = %(mpi_dir)s/bin/mpicc
mpicxx               = %(mpi_dir)s/bin/mpicxx
include_dirs         = %(mpi_dir)s/include
libraries            = mpi
library_dirs         = %(mpi_dir)s/lib
runtime_library_dirs = %(library_dirs)s
```

Then install mpi4py by
```bash
 $ python setup.py build --mpi=openmpi
 $ python setup.py install --user
```

After installing mpi4py, verify the mpi4py-OpenMPI linking with [check_mpi.py](https://github.com/jjmaldonis/mpi-parallelization/blob/master/check_mpi.py).


## Install Theano

To install bleeding edge Theano, clone the [repo](https://github.com/Theano/Theano) and cd into it. Install it locally with pip:

```bash
pip install . --user
```


To let Theano locate CUDA, update ''$HOME/.theanorc'' with following to reflect your CUDA installation path:

```bash
[cuda]
root = /usr/local/cuda-8.0/
```

## Install other packages

pyzmq can be built from source release [here](https://github.com/zeromq/libzmq.git), follow [this link](http://zeromq.org/docs:source-git) to build libzmq locally from source, then [this link](http://zeromq.org/bindings:python) to build pyzmq locally.

NCCL can be built from source [here](https://github.com/NVIDIA/nccl) against your CUDA Installation.

cuDNN is available for downloading [here](https://developer.nvidia.com/cudnn).

libgpuarray and pygpu can be installed following the steps on [this site](http://deeplearning.net/software/libgpuarray/installation.html).