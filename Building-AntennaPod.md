# Building AntennaPod

## Step 1: Clone the repository, download dependencies

Execute the following commands to download the AntennaPod repository and the repositories of its library projects:
	
	git clone --recursive https://github.com/danieloeh/AntennaPod.git  
  
Create a new directory called `libs` in the root directory of the AntennaPod repository. Next, download the following libraries and move their jar-file into the `libs` directory (You don't have to download these files manually if you are building with maven!):  

- [flattr4j](http://www.shredzone.org/attachments/download/232/flattr4j-core-2.5.jar)
- [Apache Commons Lang](http://commons.apache.org/lang/download_lang.cgi)
- [Apache Commons IO](http://commons.apache.org/io/download_io.cgi)
- [NineOldAndroids](https://github.com/downloads/JakeWharton/NineOldAndroids/nineoldandroids-2.4.0.jar)
	
### Pulling from the main repository

This repository uses git submodules. That means you should run `git submodule update` every time you pull from the main repository to receive any changes in the submodules.

## Step 2: Create FlattrConfig.java

AntennaPod accesses the Flattr API for flattring podcasts. In order to gain access, a client ID and a client secret is required, which you can get by registering a new app on the flattr website. The official API credentials have been excluded from the public source code.  
In order to successfully build the project, a java class called `FlattrConfig` with two fields containing the credentials has to be created in `src/de/danoeh/antennapod/util/flattr` . You can also use the file called `FlattrConfig.java.example` to do that. If you leave the two fields blank, everything except the authentication process will work. 

Execute the following command from the root directory of the AntennaPod repository to create `FlattrConfig.java`:

	cp src/de/danoeh/antennapod/util/flattr/FlattrConfig.java.example src/de/danoeh/antennapod/util/flattr/FlattrConfig.java
	
## Step 2A: 
- In Eclipse, go to File → Import... → Android → Existing Android Code Into Workspace
- Select the root directory of the AntennaPod repository as the root directory in the import dialog.
- Deselect all projects except the one located in the root directory of AntennaPod (it should be called "AntennaPod"). Click "Finish".

## Step 3: Set up build system

There are several different tools available for building AntennaPod. You only have to choose one of them.

### Building in Eclipse

- In Eclipse, go to File → Import... → Android → Existing Android Code Into Workspace
- Select the root directory of the AntennaPod repository as the root directory in the import dialog.
- Deselect all projects except the one located in the root directory of AntennaPod (it should be called "MainActivity"). Click "Finish".
- Next, you have to import three library projects. Open the same import dialog and select the same root directory as before. Deselect all projects except the one located in `submodules/ViewPagerIndicator/library` (it should be called "library"). Click "Finish" and rename the project, for example to "ViewPagerIndicator".
- Open the import dialog again and deselect all projects except the one located in `submodules/ActionBarSherlock/library` (it should be called "library"). Click "Finish" and rename the project, for example to "ActionBarSherlock".
- Open the import dialog again and deselect all projects except the one located in `submodules/dslv/library` (it should be called "library"). Click "Finish" and rename the project, for example to "dslv".
- If you want to run tests, you can also import the test project that is located in the "test" directory. This step is optional.
- Eclipse might refuse to build the app because of different versions of the support library. To solve this issue, right-click the AntennaPod project and go to Android Tools → Add Support Library... . Repeat this step with every one of the three library projects.
- Wait until Eclipse has finished building the workspace. If no errors are displayed, you can start developing. Congratulations!

### Building on the command-line with maven

- Set the environment variable called `ANDROID_HOME` to the location of your Android SDK installation
- Make sure you have added the `tools` and `platform-tools` directories of the Android SDK to your `PATH`.
- Clone the "drag-sort-listview" project (`git://github.com/bauerca/drag-sort-listview.git`) into a folder outside of the AntennaPod repository.
- In the "drag-sort-listview" directory, execute the following command to add the library to your local maven repository:

		mvn clean install  
	
	You might have to repeat this step if the version of the library that is used by AntennaPod changes.
 
#### Building release APKs with maven (optional)

- If you want to build signed release APKs and want them to be signed automatically by maven, create a new file called `settings.xml` in `~/.m2` if it doesn't exist yet.  
- Add the following lines to it or modify it accordingly if it already has any content. Replace the content of the `<sign.*>` tags with information about your keystore:

		<settings>
		<profiles>
			<profile>
		    	<activation>
		        	<activeByDefault>true</activeByDefault>
				</activation>
				<properties>
					<sign.keystore>/absolute/path/to/your.keystore</sign.keystore>
					<sign.alias>youralias</sign.alias>
					<sign.keypass>keypass</sign.keypass>
					<sign.storepass>storepass</sign.storepass>
				</properties>
			</profile>
		</profiles>
		</settings>
  
#### Useful commands for building with maven

Build APK for developing/debugging:  

	mvn clean package
  
Build release APK:

	mvn clean install -P release
	
		
### Building on the command-line with ant
- Make sure you have added the `tools` and `platform-tools` directories of the Android SDK to your `PATH`.
- From the root directory of the AntennaPod repository, execute the following commands:
  
		android update project -n "AntennaPod" -p . -t "android-17"  
		android update lib-project -p submodules/ActionBarSherlock/library/ -t "android-14"
		android update lib-project -p submodules/ViewPagerIndicator/library/ -t "android-16"
		android update lib-project -p submodules/dslv/library/ -t "android-14"
  
#### Useful commands for building with ant

Build APK for developing/debugging:  

	ant debug
  
Build release APK:

	ant release