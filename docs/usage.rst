Usage 
=============

**Objective**: Run QuPath scripts directly on the DSA.

**Steps**:

1. Upload a zip file containing your QuPath project

    - At minimum, the zip file should contain a scripts directory with the script(s) required for the analysis

2. Open image in HistomicsUI

3. Under the 'Analyses' tab in the HistomicsUI window, select 'qpdsa' |rarrow| 'latest' |rarrow| 'QuPath'

4. Fill out requisite parameters

    - The "QuPath Project Zip File" is the only parameter required to be filled for the plugin to run
    - If the analysis fails at any point, a log can be found under the "My Jobs" page, found by clicking on the user dropdown in the top right corner

        .. image:: etc/jobs.png

        - There will be a table of all the jobs run by the user. Clicking on the entry related to the failed analysis will display that log.

            .. image:: etc/errorlog.png


Set Up
--------

Running in HistomicsUI
^^^^^^^^^^^^^^^^^^^^^^^^

QuPath projects are uploaded to the DSA as a zip file and scripts can be run with HistomicsUI.

- Input Parameters:

    - **QuPath Project Zip File**: a zip file containing a QuPath project directory.
    - **Image Type**: a dropdown list of setting the image's stain type.

        - Options:
            - Auto Detect (default value)
            - Brightfield H&E
            - Brightfield HDAB
            - Brightfield Other
            - Fluorescence

    - **Script Name**: the name(s) of the script(s) to run.

        - one script name or a comma separated list of scripts to run in the specified order.

            - if any of the scripts given are not avaliable, the job will error and the avaliable scripts will be listed in the job log file
            - Groovy scripts are the only accepted script language

    - **Analysis ROI**: region of interest for analysis. 

        - the entire image is the default value
        - one or multiple regions can be defined

    - **Annotation ID**: name or DSA id value for an annotation to use as the ROI.

        - Anything in the Analysis ROI field will be ignored.

            - Requires Girder credentials:

                - **Girder Token**: a girder token found in the user settings of the DSA.
                - **Girder URL**: a girder API url (e.g., https://girder.example.com/api/v1)

                    - This is the API url for the site that hosts the DSA instance being used.

- Output Parameters:

    - **Image Annotation File**: If only an annotation file is created, the file is saved to the image item directly.
    - **Output File**: If only a text file is created, the file is saved to the user directory.
    - **Output File Zip**: If multiple files are created, a zip file of the project directory is saved to the user directory.


Creating the Input File
^^^^^^^^^^^^^^^^^^^^^^^^

- The entire QuPath project directory can be compressed and uploaded as a zip file.

    - Internally, QPDSA takes files from the classifiers, scripts, and models folders.

        - Files outside of those subdirectories are ignored. 

- Custom scripts should be added to the scripts directory within the project folder 
- External model files should be saved to a "models" folder 
- When the zipped project is imported, the `classes.json` file in the project's classifiers folder is automatically uploaded, making those classes avaliable for assignment. If no new classes are defined in the original project, the default classes are still avaliable even though there won't be a `classes.json` file.

.. note::
    The minimum contents of the zip file should be a folder named "scripts" containing at least one script

