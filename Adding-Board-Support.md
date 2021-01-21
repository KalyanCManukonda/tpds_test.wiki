# Adding new Development Board to Trust Platform Design Suite
 Trust Platform Design Suite usecases are built around Application and Core packages provided by Design Suite, usecase Notebooks, usecase Python scripts and usecase firmware project based on MPLABX IDE. All the building blocks are provided as part of Application and Core packages. User can add their custom boards by providing board details. Once it is integrated with Core package, the development board will be available along with other supported boards for the general users to prototype the Secure elements.

## Prerequisites
1. Kit Protocol Parser - Custom development kit that would like to be part of Trust Platform Design Suite should be capable of handling Microchip Kit Protocol Parser to exchange the information between host PC and the Secure element. Reference project can be downloaded [here](https://github.com/MicrochipTech/kitprotocolparser_projects).
2. The development kit should have atleast one Trust Platform device to perform the Usecase Prototyping.
3.  Usecase Firmware Applications - Part of the Usecase Prototyping includes running the application on the development kit to demonstrate how it works in real embedded applications.

## Board Package
The following are the details required to review the board addition into Trust Platform Design Suite.
1. Developement Kit Name
2. Weblink for the Development Kit
3. Trust Platform Sub-family(ies) available on the board
4. List of existing usecases to support along with their Firmware Applications
5. Kit Protocol Parser hex file
6. Usecase package as mentioned in [Adding-Usecase-Support](Adding-Usecase-Support.md) for new usecases

## Integrating with Trust Platform Design Suite
Once the Board package is available, it is important to have this as part of the Trust Platform Design Suite. Prior to adding the usecase to Design Suite, users can verify the functionality locally. After verifying the content locally and ready to publish to Design Suite, follow the instructions in [Adding to Design Suite](#Adding-to-Design-Suite).

### Adding to local path
Trying the new Board support on local installation is always a good idea and it helps to set it correctly. Since the Trust Platform Design Suite is fully located in local system, it is possible to add the new board by following the below sequence,
1. Goto tpds-core folder located in the Trust Platform Design Suite installer location.
2. Goto tpds-core/assets/html/js/boards_info.js to register the board.
3. Goto Boards list section in the boards_info.js and add a new entry with following details. Board number should be unique and incremented by 1 from the last allocated value.
 - name: Name of the Board to display for User selection
 - imgpath: Board image relative path from tpds-core/assets/html
 - weblink: Weblink to provide the additional details of the Board
 - usecases: Ids of the usecases supported by this board
4. Goto assets/Factory_Program.X to copy the Kit Protocol Parser application. The file name should be BoardName.hex as in baords_info.js. For Ex: DM320118.hex for DM320118 developement kit
5. Copy the usecase firmware applications into individual usecase folder under usecase_name/assets/firmware. For Ex: 04_ip_protection/assets/firmware/ip_protection_dm320118.hex

### Adding to Design Suite
Adding the board to Trust Platform Design Suite will enable it and its usecases for general users along with other boards. Once, the complete functionality is verified locally, the [Board Package](#Board-Package) content to be shared to Microchip for reviewing and integrating into tpds-core package.
