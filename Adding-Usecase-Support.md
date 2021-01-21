# Adding new Usecase to Trust Platform Design Suite
Trust Platform Design Suite usecases are built around Application and Core packages provided by Design Suite, usecase Notebooks, usecase Python scripts and usecase firmware project based on MPLABX IDE. All the building blocks are provided as part of Application and Core packages. Users can add their custom usecases by providing Notebook, Python scripts and MPLABX IDE based firmware project to integrate into Core package. Once it is integrated with Core package, it would be available along with other usecase for all other users.

Microchip provides an usecase template to get started with this process. It can be cloned/forked/downloaded from [TPDS Usecase Template](https://github.com/SPGTools/tpds_usecase_template). The template contains example Python scripts, Notebook and Firmware.

### Python scripts
These are the functional blocks of the Usecase. Each executable script will be pointed to a method in these scripts and is expected to execute on click. Refer to assets/python/template/template.py for reference.

### Transaction Diagram
The transaction diagram provides visual representation of the Usecase. This helps user to understand the various interactions with secure elements and the sequence of the interactions.

For the usecase it is required to provide as an image. This will be used in the Notebook to pass on Usecase rendering module of Core package. Refer to assets/td_template.png for reference.

### Notebook
This is most important part of the usecase. The Notebook puts together all the functional blocks and enables user to protype an usecase.

There are 2 components, html cells that describes the usecase (For TrustFLEX, under TrustFLEX Methodology) and python cells that renders the interactive transaction diagram. Refer to usecase_template.ipynb.

### Firmware
The firmware provides option to execute the usecase related code on the embedded platform, mostly on a standalone application board, in this case, the development kit meant to execute the usecase. This firmware also should refer to the resources generated from the transaction diagram to have a successful execution. Refer to firmware/template_dm320118.x

## Integrating with Trust Platform Design Suite
On completing the usecase development, its most important to run this as part of the Trust Platform Design Suite. Prior to adding the usecase to Design Suite, user needs to verify the functionality locally. After verifying the package locally and ready to publish to Design Suite, follow the instructions in [Adding to Design Suite](#Adding-to-Design-Suite).

It is also important to have the development kit support to Design Suite prior to reflecting this usecase under that kit. Refer to [Adding-Board-Support](Adding-Board-Support.md) for details on adding the development kit support.

### Adding to local path
Trying the newly implemented usecase on local installation is always a good idea and it helps to set it correctly. Since the Trust Platform Design Suite is fully located in local system, it is possible to add the new usecase by following the below sequence,
1. Goto tpds-core folder located in the Trust Platform Design Suite installer location.
2. Goto sub-family folder (TrustFLEX) and add the new usecase folder. Ensure it has the same folder structure as shown in `TPDS Usecase Template`.
3. Goto tpds-core/assets/html/js/boards_info.js to register the details of the usecase.
4. Goto usecase list section in the boards_info.js and add a new case entry with following details. Usecase numbe should be unique and incremented by 1 from the last allocated value.
    - name - Name of the usecase to be refered internally, should be unique in the list
    - title -  Title of the usecase to display in usecase selection
    - summary - Description of the usecase to disaply in usecase selection
    - notebook_path - usecase notebook path to open. Relative path from tpds-core. File name of the Notebook will be shown in Notebook view of the Application
    - ids - Mandatory slots for the usecase. This highlights the Slots in XML generator while the usecase is selected
    - imgpath - Image for the usecase to display in usecase selection
5. Goto board description section in the boards_info.js and add the new usecase number in the usecases array

### Adding to Design Suite
Adding the usecase to Trust Platform Design Suite will enable the usecase for general users along with other usecases. Once, the complete functionality is verified locally, the following content to be shared via a pull request to Microchip for reviewing and integrating into tpds-core package.
 - usecase folder i.e. updated based on usecase-template
 - boards_info.js updated with usecase details
