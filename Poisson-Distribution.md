The source code for the Poisson Distribution can be found here:

Generator/resources/poisson.py

## Sample Code
`my_config = GeneratorConfig()`

`my_config.set_func_type = "poisson"`

`my_generator = Generator(my_config)`

## Reference
* **get_array(int maximum, int increments):** internal function used to generate Poisson arrays.
* **generate():** called by the Generator object to create a complete Distribution array.