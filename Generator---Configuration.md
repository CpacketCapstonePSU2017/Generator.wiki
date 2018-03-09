The Generator class uses a GeneratorConfig object to configure variables required for proper operation. Code for the GeneratorConfig class can be located in the following directory: 

/Generator/generator_framework/generator_config.py

The variables within the `__init__()` function should be modified to the desired values before the Generator is run. The GeneratorConfig class does include "setter" and "getter" functions to allow these values to be updated at a later time. 

# Sample Code
Getting the current configuration from your Generator object:

`my_generator = Generator()`

`print(my_generator._Config.get_config())`

Setting a new configuration:

`my_generator = Generator()`

`my_generator._Config.set_config('database', 7, 1.255 * 10000000, 0, 1.25 * 1500000, 0, 6, .5, datetime.date.today(), 8, 1000000, 'poisson')`

When setting each config parameter separatelly you need to set a function type after this:

`self.gen_config.set_func_type(func_type_name)`

The reason is that inside the setter config passes itself to a function with a given name to set parameters over there. For example for Poisson:

`self.Func_Type = Poisson(self)`

# Reference
* set_database(string db_name)
* set_days(int days)
* set_high_max(int high_max)
* set_high_min(int high_min)
* set_low_max(int low_max)
* set_low_min(int low_min)
* set_business_hours(int business_hrs)
* set_shape(int shape)
* set_start_date(date() start_date)
* set_work_hour_start(int work_hr_start)
* set_scale(int scale)
* set_func_type(string func_type)
* set_config(string db_name, int days, int high_max, int high_min, int low_max, int low_min,
             int business_hrs, int shape, date() start_date, int work_hr_start, int scale,
             string func_type)
* get_database(): 
* get_days()
* get_high_max()
* get_high_min()
* get_low_max()
* get_low_min()
* get_business_hours()
* get_shape()
* get_start_date()
* get_work_hour_start()
* get_scale()
* get_func_type()
* get_config()

    returns an array with the current Generator Configuration




