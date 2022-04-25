## Basic Usage

The first section discusses the primary function available (`predict`) and shows some examples. The second section goes over some supplementary functions and also has some examples.

### Querying the ONNX model (`predict`)

The helper object has a one primary method - `predict` - that has a few possible variations, depending on your preferences. The arguments to it are as follows:

1. An optional class to specify the desired output type.

	- If omitted, the function will return a map with the keys as the output name (a String) mapped to the corresponding value; the names and underlying object type are based on the types in the provided ONNX file.
	
	- For ONNX models with multiple outputs, you can use a `List`-type class to have an ordered sequence or use primitive arrays if all values are the same type/dimension.
	
2. The inputs to the ONNX model. This can be passed as either:

   - A map, with the key as the input name (a String) mapped to the corresponding value.
   
   - A sequence of one or more values, the order of which is dependent on the configuration of the ONNX model.
 

#### Example

_Scenario:_

An ONNX model is able to take two arrays of the same length, pairing up the numbers between the two and dividing the first by the second.

_Inputs:_

1. "numerators", a double array with shape `(*)` (1D, variable length)

2. "denominators", a double array with shape `(*)` (1D, variable length)

_Outputs:_

1. "quotients", a double array with shape `(*)` (1D, variable length)

------

The following shows two depictions of an ONNX file for this scenario, depending on where you view it:

![Division ONNX file in AnyLogic and Netron](https://user-images.githubusercontent.com/40703071/165156642-bcfd0e3c-b4e0-4842-83f0-1ed1894cf718.jpg)

------

Say that we have the following arrays:

```java
double[] numers = new double[]{1.0, 2.0, 4.0, 1.25};
double[] denoms = new double[]{5.0, 1.0, 0.1, 7.5};
```

For the most direct way to pass the inputs and get the output:

```java
double[] quots = helper.predict(double[].class, numers, denoms);
// == [0.2, 2.0, 40.0, 0.1666]
```

Note that order of inputs is important; e.g., if you swap the inputs:

```java
double[] quots = helper.predict(double[].class, denoms, numers);
// == [5.0, 0.1, 0.025, 6.0]
```

If you were to omit the desired output type (first argument), it would default to returning as a map:

```java
// Since all output values are the same datatype, we could also swap
//	"Object" for "double[]" and wouldn't have to do typecasting.
Map<String, Object> output = helper.predict(numers, denoms);
double[] quots = (double[])output.get("quotients");
```

In some cases, it might make sense to pass a Map-type as input. A simple case could be if you are working with many inputs and/or you know the input layer names and don't want to be concerned with order.

```java
Map<String, double[]> inputs = new HashMap<>();
inputs.put("denominators", denoms);
inputs.put("numerators", numers);

double[] quots = helper.predict(double[].class, inputs);
// == [0.2, 2.0, 40.0, 0.1666]
```

### Miscellaneous functions

The helper comes with a few miscellaneous functions for performing common operations.

#### argMin and argMax

These functions can take a single or double array as input; it will output the index of the minimum (`argMin`) or maximum (`argMax`) value in the array.

##### Examples

With a 1D list:

```java
double[] values = new double[]{0.1, 0.2, 100.23, 100.22222229, -5.0};

int maxIndex = helper.argMax(values); // == 2
```

With a 2D list:

```java
float[][] values = new float[][]{
					{1f, 2f},
					{-1f, -2f, -3f, -4f, -5f},
					{0.75f, 0.25f, 0.50f}
					};
int[] maxIndices = helper.argMax(values) // == [0, 4, 1]
```

#### convert

This function attempts to convert an object to a given class type. 

Technical note: It currently uses the built-in Jackson library to do this and should not be considered efficient.

##### Examples

In the following, assume "getDataPerAgent" is a valid function that returns a 2D *double* array, comprised of "rows" of numerical data per agent in some population.

The ONNX model being used in this example expects a 2D *float* array.

```java
double[][] data_array = getDataPerAgent();

float[][] nn_input = helper.convert(float[][].class, data_array);

// ...
```

#### flatten

This function converts a multi-dimensional array to one that is a single dimension. 

Technical note: any primitive types get converted to their respective wrapper type (e.g., int to Integer).

##### Examples

```java
int[][] data2d = new int[][] { {0,1,2}, {3,4,5}, {6,7,8} };

Integer[] data1d = wrapper.flatten(data2d, int.class);
// = [0,1,2,3,4,5,6,7,8]
```