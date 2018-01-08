## 2018-1-8 update
* Enable VK_EXT_global_priority extension when libdrm version >= 3.22
* Enable VK_KHR_MAINTENANCE2 extension
* Madmax performance tuning, ~3% gain
* LLPC refine

## 2017-12-28 update

* Fix a bug when multiple devices access the same shader cache disk file, create internal shader cache instance per gfxip 
* Fix compile error with GCC7.2
* Fix Dynamic WaveLimits for Graphics Pipelines
* Cache robustBufferAccess in the descriptor set
* Hook up present timing events in RGP queue traces
* Add pass llpcSpirvLowerZero to optimize float zero operations
* Add implementation of AMD_gpu_shader_half_float and AMD_gpu_shader_int16 (not completed)
* Add implementation of VK_EXT_global_priority (not completed)
