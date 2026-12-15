Troubleshoooting & FAQs
============================

.. dropdown:: **Canceling a Job on DSA**
    To stop a script, the job has to be canceled in the DSA's job menu.
        - In the top right corner of the HistomicsUI page, select the user dropdown menu
        - Select "My jobs"

            - There should be a list of the jobs this user has run, the top one is the most recent.
            - If this gives a Bad Gateway error, use the main DSA page. There is an identical user dropdown in the top right corner.
            
        - Select the job
        - If the job is running, there will be a 'cancel' button in the 'Status' header. 

            - This will stop the job from running, the status will be 'ERROR'

        .. .. image:: etc/canceljob.png

.. dropdown:: **Creating QuPath Groovy Scripts**
    Scripts can be created through the QuPath UI. 
        - QuPath keeps a record of the commands run when an image is opened. 
        - After the analysis is completed, the 'Workflow' tab will contain a list of every command ran. 
        - Generate the script with the 'Create Script' button on the bottom right of the panel. 
            
            - Save the script to edit in a script editor. 

        .. note::
            QPDSA also allows for custom scripts! (Not just Groovy or scripts built in the QuPath UI)

                - Add custom scripts to the project scripts directory *before* zipping the file.
        
        .. .. image:: etc/save_qp_script.png

.. dropdown:: **Creating QuPath Models**
    Models are saved in the QuPath project directory after initialization in the classifiers subfolder.
            
        - Saved models are called by *filename* in QuPath scripts.
        - Non-QuPath model files should be saved in a models folder within the project directory. 

        .. .. image:: etc/createmodel.png

.. dropdown:: **Finding QPDSA in HistomicsUI**
    In the top right corner of the HistomicsUI landing page, select the "Analyses" tab.

    - This is where all uploaded (and the default HistomicsTK) plugins are avaliable. 

        - Select "qpdsa".

    - Each plugin can have multiple versions uploaded to the DSA, based on the image tag.

        - Select "latest".

    - There can be multiple modules for each plugin, as defined in `slicer_cli_list.json`.

        - Select "QuPath".

        .. .. image:: etc/find_qpdsa.png

