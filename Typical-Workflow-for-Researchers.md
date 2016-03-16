# Example Workflows for Researchers

It’s useful to step through how Trillian will be used by researchers, partly to explain a typical use case, and partly to guide development. In a nutshell, we are enabling researchers to analyze extremely large volumes of data collected from many archives, telescopes, and satellites, nearly as if the data were local to the scientist.

#### Example Workflow 1: Searching for TP-AGB Star Candidates

##### Profile
Zoë is an astronomer who is interested in thermally-pulsating AGB (TP-AGB) stars. They are rare stars that are not easy to find, and she wants to perform a search across the sky for likely candidates. Most known TP-AGB stars have been found towards the Galactic center, but there's no specific reason why they can't be found elsewhere in the sky. A definitive catalog doesn't exist of these stars and she would like to make one, or at least build a catalog of likely candidates to start with.

Zoë knows the basic description of TP-AGB stars: they are very bright, they are variable on a time frame of approximately 50-200 days, they are surrounded by dust and thus are bright in the infrared, and the variability ranges between several magnitudes. She builds a model describing these characteristics that put limits on what she would expect to observe at any wavelength. Ideally, she would like to use observations taken of the same object at different time to look for the variability. If can be determined, things like distance and chemical composition (from spectra) would be useful, but of course we don't have that information from all stars.

##### Workflow

 * Zoë’s model isn’t specific to a particular wavelength. If infrared data is available, she will use it, if optical data is available, she will use that. She implements her model into a new Python module that she writes, which can be arbitrarily complex.
 * The custom Python module will contain some class that will be called by the Trillian framework, passing in a pointer to whatever data is available for a particular object. The class will then take the data, use what it needs, then calculates a likelihood value that the object is a TP-AGB star.
 * Zoë downloads a Docker container from Trillian that contains a Python 3 installation and the most commonly used astronomical packages (possibly a full installation of Anaconda). She installs her custom module into the container.
 * She then creates a new “job” on the Trillian web site, specifying what part of the sky she wants to analyze (here, the full sky). She uploads the Docker container.
 * The module is reviewed by a person to make sure the code makes sense, looks for any obvious optimizations, and is not doing anything.
 * A test is run against a very small number of objects (e.g. 50), and the results returned to Zoë. If she approves the result, the full job is then run.
 * Trillian contains a catalog of all objects, and one by one runs them against the model. (Multiple Docker instances can be created so that this process can be run in parallel.) For each object in the sky, Trillian gathers the available observations and passes them as a single Python object that either has or knows how to return the data.
 * The model returns to Trillian the likelihood value for each object and stores it in the central database.
 * The whole process will take days or more to run. In the meantime, Zoë can log into the Trillian web site and check on the status of the job. She can immediately begin to make queries against the objects that have already been analyzed, e.g. “give me all objects with a likelihood value greater than 0.90”.
 * Zoë selects a single object with the highest likelihood from the Trillian web site. It displays all of the data that was used in the calculation and provides links to download the individual FITS files if she wants. The page shows thumbnails of the images used and lists the catalog information from each data set.
 * When the job is complete, the final results can then be queried in the database.