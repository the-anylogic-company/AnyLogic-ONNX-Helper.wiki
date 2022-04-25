## Underlying technology

This helper library is a simple wrapper around the [ONNX Runtime Library](https://onnxruntime.ai/).

## Hardware acceleration

By default, this library is packaged with the version of the ONNX Runtime Library without any hardware acceleration (i.e., "Default CPU") to accommodate the majority of intended users. If you have hardware capable with one of the provided options (listing is available in the link above), it's possible to switch the underlying library.

In the case of CUDA or TensorRT, the ONNX Runtime page will instruct you to add a maven/gradle dependency. While AnyLogic does not currently support either, there is a simple workaround. Download the repo and follow the instructions found in `/scripts/maven2jar` to create a single jar of the dependencies.

Open the source library inside of AnyLogic, removing the old jar file from its dependencies (under the model's Properties) and replacing it with the new jar file. To save on the export size, you can delete the old jar file. 

Re-export the library, making sure the jar file will be saved to the "build" folder and that all checkboxes are _not_ checked (see image below).

![Exported library dialog](https://user-images.githubusercontent.com/40703071/165168269-697ca3df-7020-4f57-bc7d-a335e35f3fb0.png)

The next step is optional, but advised. AnyLogic exported the helper library to a jar file, but separated the dependency into a "lib" folder alongside it - meaning that wherever the library's jar file goes, the "lib" folder must be moved too. If you would like to merge the dependency into the jar file (as this project provided by default), run the Python script "merge_libs.py" within the "build" directory.
