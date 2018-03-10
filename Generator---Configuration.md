The GeneratorConfig class contains the variables required for proper operation of the Generator. A user should update the hardcoded variables within the `__init__()` function before creating a Generator object. If the configuration must be updated at a later time, the GeneratorConfig class does include various "setter" and "getter" functions to update or verify the configuration. See the "Sample Code" section for examples on how to do this. The "References" section details a list of all available functionality in GeneratorConfig. 

GeneratorConfig source code location:

/Generator/generator_framework/generator_config.py

## Sample Code
Getting the current configuration from your Generator object:

`my_generator = Generator()`

`print(my_generator._Config.get_config())`

Setting a new configuration:

`my_generator = Generator()`

`my_generator._Config.set_config('database', 7, 1.255 * 10000000, 0, 1.25 * 1500000, 0, 6, .5, datetime.date.today(), 8, 1000000, 'poisson')`

When setting each configuration parameter separately, it is important to note that the function type should be updated as follows:

`my_generator._Config.set_func_type(func_type_name)`

## Reference
* **set_database(string db_name):** configure a new database name
* **set_days(int days):** configure a new days value
* **set_high_max(int high_max):** configure a new High Maximum value
* **set_high_min(int high_min):** configure a new High Minimum value
* **set_low_max(int low_max):** configure a new Low Maximum value
* **set_low_min(int low_min):** configure a new Low Minimum value
* **set_business_hours(int business_hrs):** configure a new Business Hours value
* **set_shape(int shape):** configure a new Shape value
* **set_start_date(date() start_date):** configure a new date value
* **set_work_hour_start(int work_hr_start):** configure a new Work Hour Start value
* **set_scale(int scale):** configure a new Scale value
* **set_func_type(string func_type):** configure the distribution function type. valid inputs are "poisson" or "weibull"
* **set_config(string db_name, int days, int high_max, int high_min, int low_max, int low_min,
             int business_hrs, int shape, date() start_date, int work_hr_start, int scale,
             string func_type):** configure every variable of the GeneratorConfig object.
* **get_database():** return the database name
* **get_days():** return the number of days
* **get_high_max():** return the High Maximum value
* **get_high_min():** return the High Minimum value
* **get_low_max():** return the Low Maximum value
* **get_low_min():** return the Low Minimum value
* **get_business_hours():** return the Business Hours value
* **get_shape():** return the Shape value
* **get_start_date():** return the date value
* **get_work_hour_start():** return the Work Hour Start value
* **get_scale():** return the Scale value
* **get_func_type():** return the distribution function name
* **get_config():** returns an array with the current Generator Configuration




