# Developing for MYR
If you're a new web developer and have started to work on MYR, everything may be little intimidating. 

![](Images/Directory.png)

If it is your first time working with MYR, it might be hard to find exactly what files you're supposed to be working on.

# Myr Directories

- **img**

    This folder has a few files including material files and object files for testing purposes

- **node_modules**

    This folder is where all the imported node.js modules that MYR uses are located

- **public**

    This folder is used by react, it contains the MYR icon, the html document that serves the purpose of the virtual DOM for react, and a json file for some react configurations

- **src**

    This is the main folder used by react where most of the site is written in. There are several sub directories here.

    - **actions**

        This folder contains several javascript files that contain functions corresponding to site or user actions, such as a function for deleting a project saved by a user.

    - **components**

        This folder contains several sub directories each containing react
        components that are used for rendering what you see on the site.

        - **collection**

            This folder contains react components used for handling the collections menu and collection selection
        
        - **courses**

            This folder contains react components used for handling the courses menu and menu selection

        - **editor**

            This folder contains react components used for the user editor, font and keyboard shortcut buttons, and objects for autocompleting text

        - **layouts**

            This folder contains functions that return JSX used to set the main layout for the MYR webpage

        - **reference**

            This folder contains react components used for rendering the reference page

        - **structural**

            This folder contains react components for rendering other parts of the MYR site such as the header, footer, welcome screen, and more

    - **constants**

        This folder contains some constants for strings to make everything else more readable

    - **containers**

        (Incomplete)

    - **css**

        This folder has a bunch of css files to style the MYR website