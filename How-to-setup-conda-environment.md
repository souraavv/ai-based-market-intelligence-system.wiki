

### How to install conda and setup an environment in Ubuntu 

1. First you need to install the conda. See [install conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html) and [conda for linux](https://www.anaconda.com/download/) for the installation of conda. 

2. In case if you want to install only from terminal or shell program [click here](https://stackoverflow.com/questions/28852841/install-anaconda-on-ubuntu-or-linux-via-command-line). 

&emsp;&emsp;`wget https://repo.anaconda.com/archive/Anaconda3-2020.07-Linux-x86_64.sh`

&emsp;&emsp;`bash Anaconda3-2020.07-Linux-x86_64.sh`

&emsp;&emsp;`echo 'export PATH="~/anaconda/bin:$PATH"' >> ~/.bashrc`

&emsp; &emsp;`source .bashrc`

The above is a sample version. For latest version you can refer [this](https://repo.anaconda.com/archive/)

3. Once conda is setup, you can proceed with the setup of an environment

4. We have provided you with the dependency file **environment.yml**. Directly setup the environment using that file

&emsp;&emsp;`conda env create -f environment.yml`

5. Activate the new environment: 

&emsp;&emsp;`conda activate myenv`

6. Verify that the new environment was installed correctly:

&emsp;&emsp;`conda env list`

For more detailed information check [this](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#activating-an-environment)