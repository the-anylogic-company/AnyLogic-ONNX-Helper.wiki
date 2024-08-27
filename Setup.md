## Installation

Before you can start requesting predictions from your ONNX models, you'll need to first install the library to your AnyLogic environment:

1. Download the latest version of this library from the [releases page](https://github.com/the-anylogic-company/AnyLogic-ONNX-Helper/releases).

2. Move the provided jar file to a location where it won't be accidentally deleted or moved. 

3. Open AnyLogic, then follow the instructions on the AnyLogic Help page, ["Managing Libraries"](https://anylogic.help/advanced/libraries/managing-libraries.html)

*Note: If you ever need to upgrade the library, close AnyLogic, then simply repeat step 1 and replace the old jar file.*

Once installed, you should have a new tab in the Palette panel, as shown in the image below:

![ONNX Helper in the Palette panel](https://user-images.githubusercontent.com/40703071/165158323-f24262ff-24ce-42fa-b75a-e8890ed57b74.jpg)

## About the Helper object

Dragging the Helper from your Palette panel inside your model will create an instance of it. This represents a single connection to an ONNX model. 

The only relevant parameter you need to setup in its properties is the "ONNX File", a String. This can point to a file relative to the model directory or as an absolute path. The following image shows an example of using a local path, relative to the model directory:

![Local ONNX file reference](https://user-images.githubusercontent.com/40703071/165160016-afc74b44-37a0-42b6-afbb-9d270307e180.jpg)

⚠ To windows users: when directories are included in your file reference, you'll need to use double backslashes (e.g., `"C:\\Users\\..."`)


***

When running the model, you can click on the Helper to bring up its inspection window. This will display useful information such as:

* The file it's connected to

* The names and type/shape of the inputs

* The names and type/shape of the outputs

ℹWhen arrays have a dimension that can accept variable sizes, they're denoted by an asterisk (`*`)

ℹThe inputs and outputs are listed in the order that ONNX expects or produces them in; this will be important if passing inputs as a sequence or retrieving outputs as a list (see the "Basic usage" page for more information).

The following shows an example from the "Simple Operations" example model, which includes an ONNX file that has an assortment of types and shapes used in its input and output. We can see that there are 5 inputs, the first of which is named "toTranspose_A" and accepts an array of type `long` (a 64-bit integer) with any number of rows, where each row has exactly 3 values (e.g., it would accept the 2x3 array: `new long[][]{ {1l, 2l, 3l}, {4l, 5l, 6l} }`).

![Simple Operations ONNX file inspection window](https://user-images.githubusercontent.com/40703071/165160765-37f088d1-3d54-49b5-916d-27451102d237.png)