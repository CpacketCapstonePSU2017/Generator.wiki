Required Parameters:
* Business_Hours
* Work_Hour_Start
* Days
* Scale
* Shape
* Start_Date
* Low_Max
* High_Max


The source code for the Weibull Distribution can be found here:

Generator/resources/weibull.py

## Sample Code
`my_config = GeneratorConfig()`

`my_config.set_func_type = "weibull"`

`my_generator = Generator(my_config)`

## Reference
* **get_array(int maximum, int increments):** internal function used to generate Poisson arrays.
* **generate():** returns a Numpy array with timestamps and byte count columns. called automatically by the Generator.