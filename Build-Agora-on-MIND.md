## Quick Overview

All dependencies of Agora have been properly configured at an NFS (will go over in the following sections). Therefore, you don't need to run any dependency setup script unless you don't have access to the NFS or the current setup is modified later. The build process will be basically identical to what official upstream documentation has stated. The key difference is that a modified `CMakeList` file is needed.

## Build

### Configure NFS for all preconfigured shared libraries

There is a well-written documentation [here](https://docs.google.com/document/d/1A4UFkmMQD4YYran_K_uqo7xgZveXvud_0dykaMDb8J8/). Please follow the instruction to set up the NFS. If you don't have the access to the doc, please contact Seung-seob, as he manages MIND-related infrastructure.

### Clone Agora Repo

Please use this repo: [https://github.com/totoroyyb/Agora](https://github.com/totoroyyb/Agora) and branch `mind_integrate`.

### Compilation

You can compile all agora targets by doing: (this is identical to the upstream building instructions)

``` bash
 $ cd Agora
 $ mkdir build
 $ cd build
 $ cmake ..
 $ make -j
```

> **Note**:  
> By default, this branch `mind_integrate`'s cmake configuration will try to locate all dependencies from the NFS and assume you are building for MIND cluster. If you just need to a normal (local) build, you can do so by `cmake -DBUILD_ON_MIND=OFF ..`; Or, you can also explicitly tell agora to build for MIND cluster by `cmake -DBUILD_ON_MIND=ON ..`. Rest of instructions remain the same.
