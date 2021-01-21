# Getting Started with Trust Platform Design Suite
The Trust Platform Design suite helps you with:
 - Selecting the appropriate secure element family for your use case.
 - Generating an encrypted file to share your secure element's provisioning secrets with Microchip.
 - Provisioning the secure element with the given configuration and data.
 - Prototyping one of the use cases using C-based example projects and the [CryptoAuth Trust Platform](https://microchipdeveloper.com/boards:cryptoauth-trustplatform) hardware prototyping kit.

The Trust Platform Design Suite includes Anaconda (Python distribution) and Jupyter Notebook (open-sourced Python-based application). Jupyter Notebook communicates with a secure element on the CryptoAuth Trust Platform development board to provision it for specific use case. The CryptoAuth Trust Platform board includes all three Trust Platform devices: [Trust&GO](https://www.microchip.com/design-centers/security-ics/trust-platform/trust-go) (pre-configured and pre-provisioned black box), [TrustFLEX](https://www.microchip.com/design-centers/security-ics/trust-platform/trustflex) (pre-configured), and [TrustCUSTOM](https://www.microchip.com/design-centers/security-ics/trust-platform/trustcustom) (full custom).

## Launching Application
Click on the Windows Start icon and search for Trust Platform 2.x.x will launch the Trust Platform Design Suite.  This application is built around 2 views named as Webviews and Notebooks, with start_here as start up page in Webview.
 - Webviews - Renders html pages. All html pages or links will be displayed in this view.
 - Notebooks - Renders Usecase Notebooks. All Notebooks will be displayed in this view.

On launching the application it is possible to refer all the information provided, prototype an usecase on available/supported development kit,  generate secret exchange packets for Microchip Provisioning service and many more.

The start_here page is filled with lots of useful information including:
 - Prototyping Platforms
 - Datasheets, Part numbers and Links to Webpage for all 3 sub families
 - Individual subfamily points to different usecases supported by it

## Prototyping an usecase
The prototyping of an usecase can be performed with in this application. To open an usecase for prototyping, simply navigate to sub-family page, select the development kit, followed by usecase and click on 'Open Selected Use Case(s)'.

The following section provides the steps to prototype an usecase on TrustFLEX.start_here page has 'TrustFLEX Devices' section to provide details like available part numbers, packages, Minimum Order Quantiy details and link to list of predefined usecases.

1. Goto 'TrustFLEX Devices' section and click on 'Click here to start with TrustFLEX TLS Pre-defined Use Case(s)'. This opens up 'TrustFLEX Configurator' Webview
2. This page provides 'TrustFLEX METHODOLOGY', 'USE CASE LIBRARY' and 'TrustFLEX SECRET EXCHANGE PROCESS'. Goto 'USE CASE LIBRARY' section.
3. Prototyping a usecase is dependent on the development kit. Select the right development kit. Please note this physical board needs to be connected to PC for prototyping the usecase.
4. Selecting the development kit should display the available usecases to prototype. Select the usecase of interest
5. Once the usecase is selected, click on 'Open Selected Use Case(s)' to launch the usecase Notebook. You should see a Notebook view for the selected usecase

### Notebook View
This view enables prototyping of the selected usecase. It has two major parts, usecase description and usecase prototyping.

Usecase description is available as html content under different TrustFLEX Methodologies. The methodologies are collapsible headings and clicking on a specific methodology should expand the content.

Usecase prototyping is available as a transaction diagram. These transaction diagrams are interactive and helps user to perform the Usecase steps sequentially along with option to open associated embedded project using MPLABX IDE. The following are major functional blocks in the transaction diagram,
 - Executable scripts (Red colored boxes with  number and Hand Icon)
 - Code snippet image (Vivid Green colored area)
 - Html links (Blue colored link with underline)
 - Firmware project (MPLABX IDE Icon)
 - Output Terminal (Large block on Left hand side)

 #### Executable scripts
 These are the prototyping scripts that performs the actual usecase using the development kit attached. The sequence number inside the box represents the execution order. On click, these scripts pop-up another window with the highlights of the execution along with detailed execution log in the Output Terminal.

 #### Code snippet image
 These are the links for code block images. These images provide code snippets at higher level. On click, these pop-up another window that shows up the image  (code snippet) attached to this area.

#### Html links
These are the links to Webpages. These are provided to point the user to actual CryptoAuthLib apis being used in the usecase. On click, it opens the link in the Webview section of the application.

#### Firmware project
There is an MPLABX IDE Icon in the transaction diagram. This provides option to open the associated embedded project inside MPLABX IDE. On click, it opens MPLABX IDE window along with the selected project. Set the loaded project as Main project of the IDE. Once this is done, all operations like Build, Debug and Program can be performed.

#### Output Terminal
This part of the transaction diagram captures all the logs from usecase scripts. These logs help in understanding the additional details associated with usecase execution. Hide/Show Terminal and Clear Output options are provided to control the Terminal views/logs.

## Generating Secret Exchange Packet
MCHP offers secure provisioning of the secrets to secure elements before shipping them to Customer. To avail this feature, it is important to share certain details securely between Customer and MCHP Hardware Secure Modules(HSM).

The individual sub-family page provides the necessary details to generate tehe Secret Exchange Packet. The following section helps to understand how it works in case of TrustFLEX devices.

1. Goto 'TrustFLEX Devices' section and click on 'Click here to start with TrustFLEX TLS Pre-defined Use Case(s)'. This opens up 'TrustFLEX Configurator' Webview. One can also Click on this view if it is already available under Webviews.
2. This page provides 'TrustFLEX METHODOLOGY', 'USE CASE LIBRARY' and 'TrustFLEX SECRET EXCHANGE PROCESS'. Goto 'TrustFLEX SECRET EXCHANGE PROCESS' section.
3. This section provides information on how to get start with Secret Exchange Process along with 'TrustFLEX XML Generator'.
4. XML Generator provides fields for all 16 slots along with other necessary details to be populated by the User. This can also highlight the mandatory slots to be populated based on the usecase selected under "USE CASE LIBRARY'.
5. Once all the secrets and other necessary details are provided, there are 2 options to generate secret exchange packets, Package for Prototype and Package for Production.
    - Prototype package to verify the content generated by the XML generator. It contains the secrets in plain text, hence this package MUST NOT be shared to anyone
    - Production package to share with Microchip Provisionig Services. Part of this package generation, tool prompts for Encryption keys provided by Microchip. The generates package contains the secrets in encrypted format which can only be decrypted by MCHP Hardware Secure Modules before producing parts to user
6. The production provisioning package should be sent to Microchip provisoning service through Microchip Technical Support Portal.

## Contributions
Microchip welcomes contributions to add custom development kits and additional usecases from third parties. Refer to [Contributions](Contributions.md) section for details.