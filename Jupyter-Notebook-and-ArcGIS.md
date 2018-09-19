# Introduction

Jupyter notebook is a popular, web based python IDE utilized widely by both machine learning specialists and data scientists. To help these specialists integrate geo-spatial considerations into their work, Esri provides the ability to integrate the ArcGIS Python API into jupyter notebooks. For more information about jupyter notebooks and their use and functionality please refer to the jupyter documentation [here](https://jupyter-notebook.readthedocs.io/en/stable/notebook.html#), this page will focus primarily on the installation and use of ArcGIS technologies in conjunction with jupyter.

There are two main approaches to integrating ArcGIS into jupyter: the first, to run jupyter from ArcGIS Pro and the second, to install the ArcGIS Python API in your own jupyter instance. For the purpose of HackTheMachine, it has been decided that competitors will be responsible for hosting their own instance of jupyter to avoid unnecessary burden on server resources and allow for enhance customization of environments. To support this decision, this page will discuss both running jupyter through ArcGIS Pro and the recommended method for integrating the ArcGIS Python API into your own environments.

# Jupyter and ArcGIS Pro

When you install ArcGIS Pro, an Anaconda instance is automatically installed and can be accessed both from within Pro and independently. Anaconda is a package distribution manager that allows for the rapid integration of hundreds of APIs, including popular AI/ML packages like tensorflow, scikitlearn, and opencv. Anaconda (or Conda) allows the creation of multiple "environments," the user can create and switch between various environments all configured with different packages. By default, when you install ArcGIS Pro, an environment titled "arcgispro-py3" is created. This is the default environment that ArcGIS Pro will work from. It is recommended that you not edit this environment, but instead copy it using the command: 

> conda create --name myclone --clone myenv

This command can be run either in a console or the python window of ArcGIS Pro. To activate the copied environment, use the command:

> activate myclone

Once you have activated the cloned environment you can install further desired packages using "conda install" commands. By cloning the root environment, you are preserving the original copy of the environment in case you need to start again.

With your environment configured, you can launch a local instance of jupyter notebook by first activating the correct environment then entering the command:

> jupyter notebook

From here you can run the notebook as you would any other. For further guidance on the use of jupyter notebook please refer to the jupyter documentation linked at the top of this page.

# Anaconda On Its Own