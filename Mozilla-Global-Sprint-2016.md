### Mozilla Global Sprint 2016

Welcome to the sprint! There are many areas of Trillian that need work, but I'd like to concentrate on one in particular for the sprint.

Trillian will depend on Docker for at least two aspects of work:

 * Users will download a container as a test or development environment. The container will have a subset of the database and be able to download the data from multiple archives from a tiny piece of the sky. The Python library will also be installed.
 * Users will submit jobs to run in the form of Python modules. The Trillian framework (on the server side) will execute these modules inside of Docker containers. This will provide a level of abstraction and security against potentially malicious code (though the security model is more than just that).

I've been giving thought to how developers can work on Trillian. Most work will depend on having access to the database and somme minimal amount of data, but it's not feasible to give everyone who wants to contribute an account on the Trillian server. Thus, the third use case:

 * A Docker container that is a "mini" version of Trillian. Developers will use this to write and test software.

The third use case is similar to the first, but the focus is a little different. It should also be built and tested in the context of a developer, not a user (yet). I know very little about how Docker works, so for the Global Sprint I'd like to:

 * learn how to build a container
 * determine what software will be needed, which will be at least:
    * PostgreSQL
    * Python (I prefer the [Anaconda](http://continuum.io) distribution)
    * Python packages: trillian, SQLAlchemy, psycopg2
 * learn how to update the contents of the container
 * learn how to distribute the container
 * write directions so that someone who is not familiar with Docker get up to speed

If you don't know Docker, that's ok! I don't either. At the end of this it would be great to have the beginnings of a tutorial for future Trillian developers or any other scientist who might be interested in using Docker.
