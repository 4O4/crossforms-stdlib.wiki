# Getting started

## Installation

1. Build `XX_STDLIB.pll` library from sources or get the prebuilt one from `forms/libraries/XX_STDLIB/dist` folder
2. Upload the whole project folder to EBS Application Server
3. Launch `./install.sh` and answer **Y** when prompted 

## Local dev environment setup

In case you need to use local installation of DevSuite to edit or compile some module / library which depends on STDLIB, do one of the following:

- adjust `FORMS_PATH` to point to the `crossforms-stdlib/forms/libraries/XX_STDLIB/dist` folder
- copy `XX_STDLIB.pll` to one of the folders listed in `FORMS_PATH` and keep it up to date

`FORMS_PATH` is either an environment variable on Linux or registry key on Windows.

## Project setup

1. Add dependency to your library

    #### When using newer versions of CrossForms (preferred):

    1. Open `crossforms-module.json` file in some ditor
    2. Add `XX_STDLIB` string to `dependencies.libraries` array like this:
    
    <br>
    
    ``` json
    {
        "name": "CUSTOM",
        "type": "library",
        "dependencies": {
            "libraries": [
                "APPCORE",
                "FNDSQF",
                "XX_STDLIB"
            ]
        }
        ...
    }
    ```

    #### When using legacy version of CrossForms:

    1. Open `META-PLL` file in some editor
    2. Add `.attach LIBRARY XX_STDLIB END NOCONFIRM` at the top (below existing `.attach` commands):

    <br>

    ```
    .attach LIBRARY APPCORE END NOCONFIRM
    .attach LIBRARY FNDSQF END NOCONFIRM
    .attach LIBRARY XX_STDLIB END NOCONFIRM
    ```

2. Add dependency to Form Module 

    All dependencies of your form library must also be attached to the form module which is using it. Otherwise you will end up with random, unfixable EBS crashes at runtime.

    1. Open the Form Module file (.fmb) in Oracle Forms Builder
    2. In **Object Navigator** window, click on **Attached Libraries** node
    3. Press green plus sign button on the left toolbar
    4. Type in `XX_STDLIB` and press **Attach**

        > Note: `XX_STDLIB.pll` must be available in `FORMS_PATH`. See [Local dev environment setup](#local-dev-environment-setup) for details.

        ![fmb attach lib](assets/images/fmb-attach-lib.gif)

    5. Save the Form Module (and remember to re-deploy it)

