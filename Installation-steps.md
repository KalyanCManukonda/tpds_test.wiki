# Installing the Trust Platform Design Suite Graphical User Interface
The Trust Platform Design suite helps you with:
 - Selecting the appropriate secure element family for your use case.
 - Generating an encrypted file to share your secure element's provisioning secrets with Microchip.
 - Provisioning the secure element with the given configuration and data.
 - Prototyping one of the use cases using C-based example projects and the [CryptoAuth Trust Platform](https://microchipdeveloper.com/boards:cryptoauth-trustplatform) hardware prototyping kit.

The Trust Platform Design Suite includes Anaconda (Python distribution) and Jupyter Notebook (open-sourced Python-based application). Jupyter Notebook communicates with a secure element on the CryptoAuth Trust Platform development board to provision it for specific use case. The CryptoAuth Trust Platform board includes all three Trust Platform devices: [Trust&GO](https://www.microchip.com/design-centers/security-ics/trust-platform/trust-go) (pre-configured and pre-provisioned black box), [TrustFLEX](https://www.microchip.com/design-centers/security-ics/trust-platform/trustflex) (pre-configured), and [TrustCUSTOM](https://www.microchip.com/design-centers/security-ics/trust-platform/trustcustom) (full custom).

## Supporting Platform
### Operating systems:
 - Microsoft Windows® 10 64-bit

### Integrated Development Environments (for the C-based projects):
 - MPLAB® X IDE v5.25 and XC32 C compiler v2.30 or later

## Installation Instructions
### Windows
1. Download and run the installer

    ![](images/1.png)
2. Review and accept the end-user license agreement terms. Then, select the installation type as Just Me (recommended).

    ![](images/2.png)
    ![](images/3.png)
3. Browse to the installation folder of your choice.

    ![](images/4.png)
4. Leave both Advanced Installation Option boxes unchecked.

    ![](images/5.png)
5. Wait for the installation to complete

    ![](images/7.png)
    ![](images/8.png)
6. Start the Trust Platform Design Suite.
    - Click on the Windows Start icon and search for Trust Platform 2.0.11.

    ![](images/9.png)

### Settings / Menus
1. If you want to re-provision the secure element after using the CryptoAuth Trust Platform board to prototype your use case, you will have to reprogram the board with factory firmware. Jupyter Notebook can do this for you if you tell it where the MPLAB X IDE lives on your computer. Set MPLAB X IDE path below,
```
    File -> Preferences -> MPLAB X IDE path.
```
2. If you would like to check for any new updates at the start up of the application tick below
```
    File -> Preferences -> Look for updates upon start up
```
3. If you would like to check the current versions of the packages
```
    Help -> About
```
4. If you would like to check for updates availability
```
    Help -> Check for Updates...
```




