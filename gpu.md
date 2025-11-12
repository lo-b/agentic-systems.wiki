# GPU drivers and info

Most laptop CPUs (whether from Intel/AMD) come with _integrated graphics_, i.e. a chip that has both a CPU and GPU,
albeit a one with limited performance.

**If your laptop has** a _dedicated graphics card_ (i.e. an `NVIDIA RTX 3060` GPU), some calculations can be sped up
drastically.

> ⚠️ To correctly use the GPU you will have to both: install card specific drivers and install the GPU-accelerated library
> for your dedicated AMD (ROCm) or NVIDIA (Cuda) GPU.

## GPU on macOS

If you are running new (M1/M2/etc.) based Apple hardware, there is nothing extra to do.

> If you are running on older Apple hardware (2013) with an Nvidia-based GPU, godspeed 🫡.

## GPU information on Windows

Follow the instructions below to find out GPU information such as name and VRAM:

1. Press the **windows key** + R which should open a window to **_Run_** a command.
2. type `dxdiag` and hit enter/click **OK**.
3. Under system you will see you available system memory:
<!-- TODO: add image -->
4. Most laptops come with a CPU that has _integrated graphics_ (i.e. _no dedicated/separate GPU_). If you have a
   dedicated graphics card you should see multiple **display tabs**:
   > **_Only see a single GPU (i.e. integrated graphics)? No further necessary steps._**
   <!-- TODO: add image -->
5. Select the second display tab (_Display 2_) which is most likely the (dedicated) GPU:
<!-- TODO: add image -->
6. You can see the amount of 'video random access memory' (_VRAM_) under **Display Memory (VRAM)**:

   Which in my case is `5996 MB` or approx. `6 GB`.

## Install GPU accelerated packages

### Windows

#### 🟩 NVIDIA

##### Drivers

Download the [NVIDIA app](https://www.nvidia.com/en-eu/software/nvidia-app/) to easily update your GPU drivers (now and
in the future) or go to [NVIDIA Driver Downloads](https://www.nvidia.com/Download/index.aspx/) to manually download the
driver.

##### CUDA

> Compute Unified Device Architecture (CUDA) library is a parallel computing platform and API by NVIDIA, used to accelerate applications by leveraging the processing
> power of NVIDIA GPUs for tasks like AI, machine learning, scientific simulations, and graphics rendering.

Download the CUDA Toolkit, allowing (faster) GPU-enabled LLM runs.

| GPU family                                                                 | Example (cards)                                                    | Compute Capability/Cuda Toolkit download                                       |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `GeForce GTX`, `GeForce GTX/RTX`, `GeForce RTX 30xx` or `GeForce RTX 40xx` | `GTX 1060` `GTX 1650 Ti` `RTX 2070` `RTX 3070 Ti` `RTX 4070 SUPER` | [CUDA Toolkit 11.8](https://developer.nvidia.com/cuda-11-8-0-download-archive) |
| `GeForce RTX 50xx`                                                         | `RTX 5060 Ti` `RTX 5070` `RTX 5080` `RTX 5090`                     | [CUDA Toolkit 12.9](https://developer.nvidia.com/cuda-12-9-1-download-archive) |

#### 🟥 AMD

##### Drivers

Go to [Drivers and Support for Processors and Graphics](https://www.amd.com/en/support/download/drivers.html) and
install (auto-detect) Windows 10/11 Drivers.

##### ROCm

> Radeon Open Compute platform (ROCm) is AMD's open-source platform for GPU-accelerated computing, used to enhance
> performance in AI, machine learning, scientific simulations, and high-performance computing on AMD GPUs.

Install the [HIP SDK](https://rocm.docs.amd.com/projects/install-on-windows/en/latest/how-to/install.html#install-hip-sdk)
(portability interface for ROCm library on windows) using the GUI or CLI.
