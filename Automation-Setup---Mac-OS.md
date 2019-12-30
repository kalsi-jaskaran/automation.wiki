# Automation Setup - Mac OS

Step-By-Step instructions guide to setup Mac for mobile Automation.

## Required Softwares:

Here’s a comprehensive list of everything you need on a fresh
installation of Mac OS X.

|   | **Software**        | **Version** | **Note**                                      |
| - | ------------------- | ----------- | --------------------------------------------- |
| 1 | Xcode               | 11.1        |                                               |
| 2 | Android Studio      | 3.5.1       |                                               |
| 3 | Intellij or Eclipse |             | Select preferred Java IDE for development     |
| 4 | Appium              | 1.15.1      |                                               |
| 5 | Appium Desktop      | 1.15.1      | For finding Element locators for test scripts |
| 6 | Java                | 8           |                                               |
| 7 | Maven               |             |                                               |

##  Instruction:

  - **Install Xcode**
    
      - [Download](https://apps.apple.com/us/app/xcode/id497799835?mt=12)
        and Install Xcode from App Store.

Open Xcode and let it load additional libraries

  - **Setup Xcode**
    
      - Setup Apple Developer Account in Xcode
        
        1.  Goto **Xcode** \> **Preferences...** \> **Accounts**
        
        2.  Click **+**
        
        3.  Click **Apple ID** \> **Continue**
        
        4.  Add Apple Developer Account
    
      - Setup Certificate
        
        1.  Click **Manage Certificates...**
        
        2.  Click **+** sign Drop Down
        
        3.  Click **iOS Development** and close

  - **Install Android Studio**
    
      - [Download](https://developer.android.com/studio/) and Install
        Android Studio.
    
      - To install Android Studio on your Mac, proceed as follows:
        
        1.  Launch the Android Studio DMG file.
        
        2.  Drag and drop Android Studio into the Applications folder,
            then launch Android Studio.
        
        3.  Select whether you want to import previous Android Studio
            settings, then click **OK**.
        
        4.  The Android Studio Setup Wizard guides you through the rest
            of the setup, which includes downloading Android SDK
            components that are required for development.
        5.  When we open and select the default settings, Android Studio will start to download the required libraries as shown below.

  - **Install
    [<span class="underline">HomeBrew</span>](https://brew.sh/)**
    
      - Package management software that make’s it simpler to install a
        other software’s.
        
        1.  Open Terminal
            
            1.  Run following command:
            ```cmd
            ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
            ```
  - **Install Node & NPM** 
      - Node is a javascript run-time environment.
      - npm is the node package manager. Required as Appium is a node
        application.
        1.  Open Terminal
            1.  Run following command:
            ```cmd
            brew install node
            npm -g upgrade npm
            ```

  - **Install JAVA & SetUp JAVA\_HOME**
      - As we’ll be writing our tests in Java, we need the Java
        Development Kit (JDK)
        1.  Download the JDK, jdk-8u181-macosx-x64.dmg, from this link:
            <http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>.
        2.  Then double click the JDK and follow through all the installation steps.
      - Setup JAVA\_HOME in .bash\_profile
        
        1.  Find the location of where the JDK was installed by entering
            the following into terminal:
            ```cmd
            /usr/libexec/java\_home --v
            ```
        2.  The terminal output should be along the lines of
            ```cmd
            /Library/Java/JavaVirtualMachines/jdk1.8.0\_171.jdk/Contents/Home
            ```
        3.  Next edit your bash\_profile by editing it in vim editor. Type the following into terminal:
            ```cmd
            vim \~/.bash\_profile
            ```
            > Press the ‘i’ key to enter insert mode then move the cursor to a new line and add the following lines
            ```shell
            export JAVA\_HOME=\[path of your java home\]
            export PATH=$JAVA\_HOME/bin:$PATH
            ```
            > Press the ‘esc’ key and then type ‘:wq’ and press enter to save and quit vim.
            ```cmd
            source .bash\_profile
            ```
        4.  Restart Terminal to pick up the new .bash\_profile settings.

<!-- end list -->

  - **SetUp ANDROID\_HOME**
    
      - Setup ANDROID\_HOME in .bash\_profile
        
        1.  Edit your bash\_profile by editing it in vim editor. Type
            the following into terminal:
            ```cmd
            vim \~/.bash\_profile
            ```
            > Press the ‘i’ key to enter insert mode then move the cursor to a new line and add the following lines
            ```shell
            export ANDROID\_HOME=$HOME/Library/Android/sdk
            export PATH=$PATH:$ANDROID\_HOME/platform-tools:$PATH
            export PATH=$ANDROID\_HOME/tools:$PATH
            ```
            > Press the ‘esc’ key and then type ‘:wq’ and press enter to save and quit vim.
            ```cmd 
            source .bash\_profile
            ```
        2.  Restart Terminal to pick up the new .bash\_profile settings.

<!-- end list -->

  - **Install Carthage**
      - Dependency manager. Required by WebDriverAgent.
        1.  Open Terminal
            1.  Run following command:
            ```cmd
            brew install carthage
            sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
            npm install -g webpack
            ```
  - **Install libimobiledevice**
      - In order to run our tests on real devices, we need to
        install **libimobiledevice dependency.**
        1.  Open Terminal
            1.  Run following command:
            ```cmd
            brew install libimobiledevice
            ```
  - **Install authorize-ios**
      - [authorize-ios](https://github.com/appium/authorize-ios) is a
        utility which pre-authorizes to run UIAutomation scripts on iOS
        devices. We need this tool for running our tests on real
        devices.
        1.  Open Terminal
            1.  Run following command:
            ```cmd
            npm install -g authorize-ios
            ```
  - **Install ios-deploy**
      - [ios-deploy](https://github.com/ios-control/ios-deploy) is a
        small utility to install and debug iPhone apps from the command
        line, without using Xcode.
        1.  Open Terminal
            1.  Run following command:
            ```cmd
            brew install ios-deploy
            ```
  - **Install ideviceinstaller**
      - [ideviceinstaller](https://github.com/libimobiledevice/ideviceinstaller)
        is a tool to interact with the installation\_proxy of an iOS
        device allowing to install, upgrade, uninstall, archive, restore
        and enumerate installed or archived apps. Required to run tests
        on real devices.
        1.  Open Terminal
            1.  Run following command:
            ```cmd
            brew install ideviceinstaller
            ```
  - **Install ios\_webkit\_debug\_proxy**
      - Appium uses this tool to access web views on real iOS devices.
        1.  Open Terminal
            1.  Run following command:
            ```cmd
            brew install ios-webkit-debug-proxy
            ```
  - **Install Appium**
      - Appium is an open source test automation framework for use with
        native, hybrid and mobile web apps. It drives iOS, Android and
        Windows mobile apps using the WebDriver protocol.
        1.  Open Terminal
            1.  Run following command:
            ```cmd
            npm install -g appium
            npm install -g appium-doctor
            ```
  - **Setup WebDriverAgent**
    1.  Open Terminal
        1.  Run following command:
        ```cmd
        cd /usr/local/lib/node\_modules/appium/node\_modules/appium-webdriveragent/
        mkdir -p Resources/WebDriverAgent.bundle
        ./Scripts/bootstrap.sh -d
        Open .
        ```
    2.  Once Finder Open, Double click WebDriverAgent.xcodeproj to open it in Xcode.
      1.  Select **WebDriverAgentLib** \> **General**  
        1.  Select **Automatically manage signing**
        2.  Select **Team** and select **Apple Developer Account** from
            Drop Down.
      2.  Select **WebDriverAgentRunner** \> **General**  
        1.  Select **Automatically manage signing**
        2.  Select **Team** and select **Apple Developer Account** from
            Drop Down.
      3.  Build the code
      > Add device to Apple Developer Account if not already added.

  - **Install Maven**
      - Maven is a tool used for building and managing Java-based
        projects.
        1.  Open Terminal
            1.  Run following command:
            ```cmd
            brew install maven
            ```
  - Setup MAVEN PATH in .bash\_profile
    1.  Edit your bash\_profile by editing it in vim editor. Type the
        following into terminal:
        ```cmd
        vim \~/.bash\_profile
        ```
        > Press the ‘i’ key to enter insert mode then move the cursor to a new line and add the following lines
        ```shell
        export PATH=$PATH:/opt/apache-maven/bin:$PATH
        ```
        > Press the ‘esc’ key and then type ‘:wq’ and press enter to save and quit vim.
        ```cmd
        source .bash\_profile
        ```
    2.  Restart Terminal to pick up the new .bash\_profile settings.

<!-- end list -->

  - Page:

> [Automation Setup - Mac
> OS](file:////wiki/spaces/GS/pages/703299585/Automation+Setup+-+Mac+OS)
