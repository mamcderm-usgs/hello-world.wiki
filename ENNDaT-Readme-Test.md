About EnDDaT
=============
EnDDaT is a tool used to discover data from our natural environment. This tool accesses data from a variety of data sources, compiles and processes the data, and performs common transformations. The end result is that environmental data from multiple sources is sorted into a single table. See the user guide for step-by-step instructions on obtaining data, specifying transforms, and processing data.

## To Set up Locally


## Use Cases

Use Case
Discover sites with monitoring data and metadata about the data available at those sites

Actor
User

Basic Flow
Select a location to begin the data search
Select types of data to include


Use Case
Retrieve data from selected sites

Actor
User

Basic Flow
Select date range and other filter options for available data
Select output format
Request data

Use Case
Transform retrieved data and download

Actor
User

Basic Flow
Select fields desired for download
Select formatting options for data
Select output type for data
Request download of data

## Web Service Dependencies

ENDDAT-120
Prepare a summary of web service dependencies, both EnDDaT-internal services and external-to-the-system services, that are needed to run the UI.
What does each service do?
How is it called?
Why is it called?
Where is the code that calls it?
Is the code being used reusable?


nude_beaches (these services are called to populate selections in the UI based on “choose data” work flow)
http://<URL to Application>/service/*
http://<URL to Application>/uv
http://<URL to Application>/precip15
http://<URL to Application>/precipHR
http://<URL to Application>/debug/proxy/*
http://<URL to Application>/gdp/*
http://<URL to Application>/dv
http://<URL to Application>/waterService/*
http://<URL to Application>/pcmodes
http://<URL to Application>/stcodes
http://<URL to Application>/bouy
http://<URL to Application>/qw/*
http://<URL to Application>/OPeNDAP/*
http://<URL to Application>/radar/*
http://<URL to Application>/geo/*
http://<URL to Application>/geoupload/*
http://<URL to Application>/a/service/data/*
http://<URL to Application>/

enddat-services (used when “Get Data” is clicked in UI)
http://<URL to Application>/enddat-services/
http://<URL to Application>/enddat-services/execute/*
http://<URL to Application>/enddat-services/async/*
http://<URL to Application>/enddat-services/retrieve/*
http://<URL to Application>/enddat-services/model/*

External Services (called by nude_beaches to get data for criteria and called by enddat-services to get data based on selected criteria)
http://waterservices.usgs.gov/
http://data.glos.us/glcfs/
http://www.waterqualitydata.us/
http://cida.usgs.gov/gdp/

## User Documentation

## License
