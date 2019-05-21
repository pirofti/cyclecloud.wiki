# Installing Dask using CycleCloud Projects

## Set Up a New Project

If you completed the tutorial on modifying cluster templates, you should already have a `cyclecloud_projects` sub-directory in your home directory. If not, create this directory now with the `mkdir` command. This directory can be used as the base directory for all projects. Go into the directory and initialize a new project named `dask`. Specify azure-storage as the default locker.

    cd cyclecloud_projects
    cyclecloud project init dask

Move into the new project directory. It will contain three sub-directories, one for each component of a CycleCloud project: `blobs`, `specs`, and `templates`. A `project.ini` file containing project properties is also created.


## Stage the Dask Installer

Set `V` to the appropriate value and download the Dask installation file:

    $ V=1.2.2; wget -O blobs/dask-${V}.tar.gz https://github.com/dask/dask/archive/${V}.tar.gz

Edit `projects.ini` to add the `dask` installer blob

    [project]
    version = 1.0.0
    type = application
    name = dask

    [blobs]
    files = dask-1.2.2.tar.gz

The addition to the `project.ini` file defined the project type as application and the location of the required installation file within the blobs directory. Save the file and exit the editor.