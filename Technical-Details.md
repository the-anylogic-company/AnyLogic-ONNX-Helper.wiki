## Underlying technology

This helper library is a simple wrapper around the [ONNX Runtime Library](https://onnxruntime.ai/).

## Upgrading ONNX / Hardware acceleration

By default, this library is packaged with the version of the ONNX Runtime Library without any hardware acceleration (i.e., "Default CPU") to accommodate the majority of intended users. If you have hardware capable with one of the provided options (listing is available in the link above), it's possible to switch the underlying library. In case this library falls behind on upgrading to the latest version of ONNX, you can also upgrade using these same steps.

If upgrading to use hardware acceleration (e.g., for CUDA or TensorRT), the ONNX Runtime page will instruct you to add a maven/gradle dependency. While AnyLogic does not currently support either, there is a simple workaround. Download the repo and follow the instructions found in `/scripts/maven2jar` to create a single jar of the dependencies.

Open the source library inside of AnyLogic, removing the old jar file from its dependencies (under the model's Properties) and replacing it with the new jar file. To save on the export size, you can delete the old jar file. 

Finally, re-export the library by following the steps below.

## Re-exporting the library

If you need a version of the library to be re-exported to be compatible in your desired environment, it will need to be rebuilt. Fortunately, this process is relatively simple. The following steps explain the process very verbosely:

1. Download the source of this model (from the "Code" dropdown in the main page of this repo, or by the following link: [direct zip download](https://github.com/the-anylogic-company/AnyLogic-ONNX-Helper/archive/refs/heads/main.zip))

2. Open the Helper model's "alp" file in your version of AnyLogic

  - If you cannot due to a message about an incompatibility, you _may_ be able to do the following to forcibly downgrade the model

    1. Create a new, empty model and then navigate to the model folder in your system's file explorer.

    2. Open the alp file in any text editor

    3. Near the top, find the line starting with `<AnyLogicWorkspace`; copy the entire line.

    4. Navigate to where the alp file is for the ONNX Helper. Create a backup of it (e.g., zip, copy/paste).

    5. Open the (original) alp file of the ONNX Helper in a text editor.

    6. Replace its line starting with `<AnyLogicWorkspace` with your copied one. 

    7. Save the file then try again to open the Helper model

  - ⚠ **Doing this process to any model has a chance of corrupting it (hence the backup step)**

  ![image](https://user-images.githubusercontent.com/40703071/235229062-ed9bf383-19f5-47d5-8663-4dfe50bcb933.png)

3. Export the library by....

   1. Righting click the library icon > Export Library...

   2. Ensure it's exporting to the **`build` folder** and that you **do not** add it to the palette
  
   ![image](https://user-images.githubusercontent.com/40703071/235231789-9a2a63bf-4912-42f9-9bae-0212c555cced.png)

4. Navigate to the `build` folder in your file explorer. You should see two folders ("doc" and "lib") and two files ("merge_libs.py" and "OnnxHelperLibrary.jar").

5. Embed the dependencies of the lib folder into the "OnnxHelperLibrary.jar" file using **one** of the following methods:

   1. Automated method: Use any Python 3.6+ to run the file `merge_libs.py`

   2. Manual method: Extract the contents of all jars inside the "lib" folder directly into the "OnnxHelperLibrary.jar" file. Then, edit the "library.xml" file to remove everything enclosed in ClassPathEntry tags (i.e., from `<ClassPathEntry>` to `</ClassPathEntry>`)

6. Optionally move the "OnnxHelperLibrary.jar" file to a permanent location. 

7. Add the "OnnxHelperLibrary.jar" file to your AnyLogic environment. Relevant AnyLogic Help article: [Managing Libraries](https://anylogic.help/advanced/libraries/managing-libraries.html#managing-libraries)

