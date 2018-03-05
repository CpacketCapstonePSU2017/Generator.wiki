The Generator class uses a GeneratorConfig object to configure variables required for proper operation. Code for the GeneratorConfig class can be located in the following directory: 

/Generator/generator_framework/generator_config.py

The variables within the `__init__()` function should be modified to the desired values before the Generator is run, but the GeneratorConfig class does include "setter" and "getter" functions to allow these values to be updated at a later time. 


***

Getting the current configuration:

`my_generator = Generator()`

`print(my_generator._Config.get_config())`

