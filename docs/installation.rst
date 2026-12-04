Installation 
=============

QPDSA can be directly uploaded to a DSA instance for use out of the box or downloaded from source for development and customization.

.. note::
    Official instructions for uploading Docker plugins to the DSA can be found `here`_

Via Docker Image
-----------------

The official QPDSA Docker image can be found on `DockerHub`_ .

For out of the box deployment, there is no need to pull the image directly to your local machine; the DsA will pull directly from DockerHub if there is not a local build of the image being uploaded.

To upload the plugin onto the DSA:

- Starting at the DSA Homepage  

    - Select Collections Tab on left-hand side 
    - Select Tasks Folder 
    - Select SubFolder "Slicer CLI Web Tasks" 

        - To add a module, click on the white upload buttom with "CLI" 

            - Third button from the left on the right-hand side of the site
            - In the pop-up, enter the Docker image name (image:tag -- e.g., kaylaneal/qpdsa:latest) of the CLI Module
            - Click "Import Image"

.. image:: etc/upload_plugin.png

Via Local Build
-----------------

1. Clone the repository:

.. code-block:: sh 

    git clone https://github.com/kaylaneal/QPDSA.git

2. Build the Docker image:

.. code-block:: sh 

    docker build -t qpdsa .

3. Upload to the DSA:
    - To upload to the DSA, use the same steps as above, with the image:tag name as *qpdsa:latest*
    
    - This will pull the local build of the Docker image instead of the Docker Hub version


.. _here: https://github.com/DigitalSlideArchive/digital_slide_archive?tab=readme-ov-file#adding-docker-tasks
.. _DockerHub: https://hub.docker.com/r/kaylaneal/qupath-dsa