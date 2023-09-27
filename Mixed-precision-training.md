VisCy supports automatic mixed precision (AMP) when training on modern CUDA devices.
This feature can be turned on by setting `trainer.precision` to `"16-mixed"`.

While AMP reduces VRAM usage and can speed up training when the task is GPU-bound,
it may have issues with numerical stability and slower convergence.

For example, when training a 3D-LUNeXt model,
some voxels can overflow (left: AMP, right: 32-bit):

<img width="512" alt="image" src="https://github.com/mehta-lab/VisCy/assets/67518483/5db83fd0-789a-4a37-b833-2e2306229507">

The training also appears to converge slower (grey: AMP, blue: 32-bit):

<img width="512" alt="image" src="https://github.com/mehta-lab/VisCy/assets/67518483/c81863b9-3ddb-4257-9aef-6575f57b0e88">

These issues do not always occur.
For example when training the same model on a different dataset,
there was no overflowing observed.
In general AMP is a good starting place to improve GPU performance,
keeping in mind these common issues when using a lower-precision representation.