The Generator class uses the data from the generator config class to generate byte counts for traffic data and put it in a csv and/or in an InfluxDB database instance.

## Generator source code location:
/Generator/generator_framework/generator.py

## The Generator class contains the following functionality:

write_data_to_csv: creates traffic data for a given number of days using a given distribution function (e.g. Weibull) and writes it to a csv file.  The title of the csv file will be the name of the distribution function followed by an underscore and the word "generated" (e.g. "weibull_generated.csv"), and the file will be saved in the generator resources folder (/Generator/resources).

write_data_to_database: creates traffic data for a given number of days using a given distribution function.  Then, it writes the data to a csv file and sends it to an InfluxDB database instance.  The database is specified in the Generator Config class instance that the Generator takes in as input when first run.  It then removes the csv file from the resources folder after it has committed all of the data to the database (this can be changed).