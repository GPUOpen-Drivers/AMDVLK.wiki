## 2018-2-1 update
* Implement the VK_EXT_external_memory_host extension
* Fix some issues of AMD_gpu_shader_half_float extension.
* Bug fix and enhancement for gfx9 merged shader support
* Refine the implementation of VK_EXT_debug_report extension
* Add Gfx9 support for dynamic indexing of descriptor range value.
* Enhancement for on-chip GS support, passes CTS dEQP-VK.geometry.* group testing with on-chip GS
* Fix an issue that LLPC always creates new context when compiling shader with multi thread
* Split the sync object support from semaphore
* Fix default compiler warnings for clang 5.
* Fix an crash issue in LLVM for subrange join unreachable

## 2018-1-22 update
* Implement VK_AMD_buffer_marker extension
* Implement VK_EXT_debug_report extension
* Pass layout to InitImmutableDescriptors(), removes 80% of the time in DescriptorSet::Reassign()
* Calculate location of bindings for descriptor set layout to avoid a memory lookup
* Disable depth clamping when enableDepthClamp is set to false
* Fix CTS dEQP-VK.tessellation.shader_input_output.barrier failure, simplify the TessFactorToBuffer offset calculation
* Fix CTS dEQP-VK.glsl.440.linkage.varying.component group testing failure

## 2018-1-16 update
* Fix dEQP-VK.api.external.semaphore.opaque_fd.signal_wait_import_permanent
* Fix dEQP-VK.spirv_assembly.instruction.compute.image_sampler.imagefetch.* hang  issue.
* Pass image format list to PAL to allow enabling DCC for certain cases.
* llpc: Use llvm build's llvm-as and llvm-link to save driver build time  
* llpc: update merged shader implementation
* Get rid of unnecessary synchronization for present jobs.
* Fix a couple of asserts when loading llvm-generated ELF
* [PAL Util] Enhancements for containers.
* Fix PalAlert when create null ps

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
