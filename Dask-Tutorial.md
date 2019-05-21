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

# Specs

The specs directory contains specifications of a project, and can contain one or more specs. For example, a project may have a default spec that contains configurations steps meant to be performed on every node of a cluster, and also a master spec that contains scripts meant to only be invoked on the cluster's headnode.

A default spec is automatically created in each new CycleCloud project. Within each spec are two sub-directories: chef and cluster-init

The `chef` directory holds Chef cookbooks and recipes that can be used in configuring nodes.

The `cluster-init` directory contains three sub-directories: `files`, `scripts`, and `tests`.

* **files** contains small files that are downloaded into every cluster node using this spec.
* **scripts** has collections of scripts that are executed on each node using this spec when the node boots.
* **tests** contains test scripts used to validate the successful deployment of a spec.

## Create new script

Create a new script named `10.install_pypkgs.sh` inside the `default/cluster-init/scripts` directory.

    cat << EOF > ./default/cluster-init/scripts/10.install_pypkgs.sh
    #!/bin/bash
    set -ex
    
    # Set here the pip installable package names
    PY_PACKAGES=dask
    
    # make a /mnt/resource/apps directory
    # Azure VMs that have ephemeral storage have that mounted at /mnt/resource. If that does not exist this command will create it.
    mkdir -p /mnt/resource/apps
    
    # Install python packages
    pip install ${PY_PACKAGES}
    EOF
