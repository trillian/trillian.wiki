# Example Workflows for Researchers

It’s useful to step through how Trillian will be used by researchers, partly to explain a typical use case, and partly to guide development. In a nutshell, we are enabling researchers to analyze extremely large volumes of data collected from many archives, telescopes, and satellites, nearly as if the data were local to the scientist.

#### Example Workflow 1: Searching for TP-AGB Star Candidates

##### Profile
Zoë is an astronomer who is interested in thermally-pulsating AGB (TP-AGB) stars. They are rare stars that are not easy to find, and she wants to perform a search across the sky for likely candidates. Most known TP-AGB stars have been found towards the Galactic center, but there's no specific reason why they can't be found elsewhere in the sky. A definitive catalog doesn't exist of these stars and she would like to make one, or at least build a catalog of likely candidates to start with.

Zoë knows the basic description of TP-AGB stars: they are very bright, they are variable on a time frame of approximately 50-200 days, they are surrounded by dust and thus are bright in the infrared, and the variability ranges between several magnitudes. She builds a model describing these characteristics that put limits on what she would expect to observe at any wavelength. Ideally, she would like to use observations taken of the same object at different time to look for the variability. If can be determined, things like distance and chemical composition (from spectra) would be useful, but of course we don't have that information from all stars.

##### Workflow

 * Zoë 