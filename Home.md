# II. Preparation of your DNA Workspace 	

After [installing the program](www.github.com/link), you can now create a new DNA database for your own research project. As this section will show, DNAs user guidance in this step already allows you to customize the tool according to the needs of your personal research design.

[TOC]

## II.1. Creating a new DNA database

In order to create a new DNA database-file, you have to click on the index tab ***"File"*** (in the upper left corner of your DNA program window) and select the option ***"New DNA database"*** (*cf. figure 1*). As a result, a new window will open (*cf. figure 2*), in which you find a menu that provides you with a step-by-step guidance for specifying the configuration of your personal DNA project.

## 				![Figure 1](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 1.png)

![Figure 2](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 2.png)

Clicking on the first tab in the sidebar of this menu - ***"Database"*** (*cf. figure 2*) - opens a menu, which allows you to choose the file-name and storage location of your database. For this first step of your set-up, DNA provides you with two options in respect to the type of database, in which your data is stored (*cf. figure 3*). Which of these options best fits your research project is dependent on the nature of your coding process:

​		The preset option ***"Local .dna file"*** means, that the dataset is stored in a folder on your local PC or 	
​		device. You should select this option, if you employ a single coder working on a single computer, 	
​		multiple coders working on a single dataset at non-overlapping intervals or multiple coders 
​		working at the same time on different datasets, which you [merge](www.github.com/link) after the coding process. 
​		Furthermore you have to work with a locally stored .dna file, if you don´t have a stable 
​		internet connection during the coding process. If you use this Wiki as a Beginner´s Tutorial for 	
​		working with DNA and are not familiar with programming a MySQL-database on a remote 
​		server, you  should probably also proceed with the preset option.

​		The second option ***"Remote database on a server"*** stores your data in a database on an online 
​		(Cloud) server.  You should select this option, if you employ a single coder working on multiple 
​		devices or multiple coders working on a single dataset at the same time. The preconditions for 
​		using this type of storage are that all coders have a stable internet connection during the 
​		coding  process and that you [set up an online MySQL database](https://dev.mysql.com/doc/mysql-getting-started/en/) in advance.

### II.1.1. Creating a local DNA file

You can create a local .dna file in three simple steps:

1. Click on the button ***"Browse"*** (*cf. figure 3*). Now a pop-up menu - similiar to the 
  one shown in *figure 4* - should be opened.

![II. Figure 3](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 3.png)

2. In this pop-up menu, you can choose the storage location of your database on your local device from the ***"Save in"***-slide down menu, enter the name of your database in the field ***"File Name"*** and confirm your choices by pressing the ***"Save"***-Button *(cf. figure 4).* Now the pop-up menu will close.

![Figure 4](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 4.png)

3. **Now it is important, that you confirm your choices again by pressing the *"Apply"*-Button** *(cf. figure 5)*. If you forget to press this Button, you cannot create the database in the [final step](#II.4. Final step: Approving your workspace and creating the DNA file), because the program will report "No database selected" *(cf. figure 15)*.

![Figure 5](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 5.png)

If you just employ a single coder and don´t want to change or supplement the preset standard research variables ("person", "organization", "concept", "agreement") or types of codeable statements ("Statement", "Annotation"), you can now proceed directly to the [final step](##II.4. Final step: Approving your workspace and creating the DNA file). If you use this Wiki as a Beginner´s Tutorial for working with DNA however, it would be helpful to follow steps [2](## II.2. User Management: Multiple Coders and Permissions) and [3](## II.3. Statement Types and Variables) in order to gain a better understanding of the program´s potential uses and his functioning.

### II.1.2. Using a remote database

#### II.1.2.1. Preparation in MySQL: Setting up database and creating MySQL-User(s)

Before you can configure DNA for working with a remote MySQL database, it is necessary to execute at least three basic operations in MySQL *(cf. figure 6, for a detailed introduction to database management with MySQL cf. [here](https://dev.mysql.com/doc/mysql-getting-started/en/))*:

​	1. You have to create a database on your MySQL-Server *(usually by the command* 
​          *"**CREATE DATABASE  'DatabaseName'** ")*

​	2.  As  you probably don´t want to allow all coders access to all other databases stored on your MySQL-			
​	Server, you should create distinct user-profile(s) for the coding process of your DNA-project. Even if 
​	DNA itself allows for [managing multiple different coder-roles](## II.2. User Management: Multiple Coders and Permissions), it is recommendable to create separate 						
​	user-profiles for each of the individual coders - especially if they simultaneously edit the content of
​	your database. It is also advisable to create passwords for the access to your database, not only for 	
​	safety reasons, but also because DNA sometimes has problems with signing in users without a 
​	password. Consequently you would use the ***"CREATE USER 'Username'@'%' IDENTIFIED BY 'Password'"***-
​	Command. It should be noted, that - if necessary - in this step you can restrict the respective users 
​	access to your database to a specific device (by replacing '%' through a particular server-address).

​	3.   Finally you have to equip the users with the necessary rights to edit your database. For this you  
​	use the "***GRANT ALL PRIVILEGES ON Databasename.* TO 'Username'@'%'***"-Command, because you
​	can specify distinct user roles and rights with DNA itself in [the next step](II.2. User Management: Multiple Coders and Permissions), which is particularly designed
​	for discourse network-analytical coding purposes.

![Figure 6](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 6.png)

#### II.1.2.2. Accessing the MySQL-database with DNA

To access this MySQL-database with DNA you simply have to select the option ***"Remote database on a server"*** in the first tab of the sidebar menu **"*Database*"** (cf. [II.1. Creating a New Database](##II.1. Creating a new Database)) and enter the respective username and password created in the previous step in the respective fields ***"User"*** and ***"Password"*** as well as to specify the Server-address of the database, with which you want to connect, in the field ***"mysql://"***. If you want to access the database remotely from another device, you have to indicate the URL or IP-address of your host-server, the port (which is 3306 in default, but can be [configured manually](https://dev.mysql.com/doc/refman/5.5/en/connecting.html)) and the name of your database in the format ***"Hostserveraddress:Port/Databasename"***. If you use DNA on the device hosting the database you can instead use the configuration shown in *figure 7* (***"localhost"/Databasename"***). By clicking the button ***"Check"*** you can now check, if DNA is able to connect to your database. If this is successful, you will receive the message ***"Ok. Tables will be created"*** *(cf. figure 7)*- if not, DNA will report  ***"Error: Connection could not be established"***. In case of the latter, you should check the validity of your Serveraddress, Username and Passwort and - if necessary - repeat the steps outlined in [II.1.2.1](#### II.1.2.1. Preparation in MySQL: Setting up database and creating MySQL-User(s)). It should be noted that - for security reasons - MySQL doesn´t allow remote access with the "root"-Superuser-Profile in most cases. Similar to the generation of a local .dna file, it is finally important, that you confirm your choices again by pressing the ***"Apply"*-Button** *(cf. figure 7)*. If you forget to press this Button, you cannot create the database in the [final step](#II.4. Final step: Approving your workspace and creating the DNA file), because the program will report "No database selected" *(cf. figure 15)*. 



![Figure 7](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 7.png)

## II.2. User Management: Multiple Coders and Permissions

This second step of preparing your DNA workspace allows you to generate multiple user identities with divergent sets of rights for different coders. Thus, you can specify for each coder, which parts of the dataset he can see or edit and thereby pre-structure your coding and research process. In order to do so, click on  second tab ***"Coder"*** in the sidebar of the "Create new database"-menu *(cf. figure 8)*.

![Figure 8](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 8.png)

In the main window *(cf. figure 8)* you can now see a list with all coders and their individual number of permissions. Now you can either add a new user-profile by clicking the ***"Add"***-button *(cf. figure 8)* or select an existing coder and adjust his users rights by clicking on the user and then on the ***"Edit"***-button *(cf. figure 11)*. Both options will open the pop-up menu depicted in *figure 9*.

![Figure 9](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 9.png)

This pop-up menu allows you to configure a individual profile for each coder in three simple steps:
1. You can choose the ***color*** for the coder *(cf. 1, figure 9)*. It is recommended to choose different - if possible - divergent colors for each coder, because this permits you to detect at the first glance, which user coded which statement, as every coded statement is marked in the individual color of its respective coder *(cf. middle column of figure 10)*.

2. You can enter the preferred name of each coder in the field ***"Name"***. If possible with respect to data protection rules, it is recommended to use the real names of the coders, as they have to select their own role from a slided own menu in the upper left of the main program window the first time they start the program *(cf. figure 10)*

3. The final step allows you to configure the permissions of each coder individually by (de)selecting the respective rights via a click *(cf. 3, figure 9)*. Each new user has all of the 12 configurable permissions in the preset mode. Which parts of the dataset a individual coder should be able to see or edit, should depend on your coding process. For better orientation a few practical implications of the 12 configurable permissions are listed in *table 1*. Please keep in mind, that every user can see and change to other user identities either accidentally or because of noncompliance, as he has to select his role the first time he starts the program and can change his role anytime *(cf. above & figure 10)*

![Figure 10](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 10.png)



Finally you approve your choices by clicking the ***OK***-button *(cf. 4, figure 9)*. It is possible to change the settings either in the "new database"-menu by selecting the respective user and clicking the ***"Edit"***-Button *(cf. figure 11)* or changing the [coder settings in the main menu](github.com/).



![Figure 11](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 11.png)




| Permission              | Practical Implication                    |
| ----------------------- | ---------------------------------------- |
| add documents           | The user can [add new documents (= raw data) manually](http://www.github.com/) (via copy & paste or retyping) to the database *=> user has (also) a research function* |
| import documents        | The user can [import new documents from other sources](http://github.com/) like *.txt* or other *.dna* files to the database or [recode the metadata](http://github.com) of multiple documents *=> user has (also) a research function* |
| delete documents        | The user can [delete documents](http://github.com/) from the database or dataset. This option requires at least the other permission *"view others' documents"*, if the user has a *organizing or editing function* (structuring database for coding by other users) or the permission *"add documents"*  and *"add statements"* if the coder *researches, codes and organizes* his own set of data. |
| edit documents          | The user can [edit](http://github.com/) his own documents (= raw data), but not necessarily the codings in this documents (requires permission *"edit others' statements"*) or the documents uploaded by other users (requires permission *"edit others' documents"*). This option requires at least the other permission *"add documents"* or *"import documents"* and should be selected, if the user *researches, codes and organizes* his own set of data or acts as a *researcher* for the other coders. |
| view others' documents  | The user can view the documents uploaded  by other users. This option is necessary for a collaborative coding process, in which only a part of the users researches and uploads the raw data (=documents) for all other users. The option should not be selected if each coder *researches, codes and organizes* his own set of data. |
| edit others' documents  | The user can [edit](http://github.com/) the documents uploaded by other users. This option requires at least the other permission *"view others' documents"* and should be selected, if the user *organizes or edits* the raw data researched by other users. |
| add statements          | The coder actually codes the data by [creating and editing statements](http://github.com/). If only a part of the users researches and uploads the raw data, this option requires the additional permission *"view others' documents"*. If the coder *researches, codes and organizes* his own set of data, this option requires the additional permission *"add documents"* or *"import documents"*. |
| view others' statements | The coder can view the statements coded by other users. For example, the Coder "DNA User" would not see the yellow statement of the Coder "Admin" in *figure 10*, if this option was deselected for his user role. This option should not be selected, if you want to establish a blind coding process. |
| edit others' statements | The coder can [edit or correct](http://github.com/) the statements coded by other users. This option requires at least the other permission *"view others' statements"* and should only be selected for few users with an *organizing, controlling or editing* function. |
| add coders              | The user can [add](##II.2. User Management: Multiple Coders and Permissions) new coders. This option should only be selected for few users with an *organizing* function. |
| edit statement types    | The user can [change or complement the variables of interest](##II.3. Statement Types and Variables). This option should only be selected for **very few users** or the researchers themselves, because possible adjustments of this variables can **fundamentally change the research design and the research questions**. |
| edit regex settings     | The user can [specify keywords which are highlighted in the text](http://github.com), along with a text color. For example, in *figure 10* the word "colors" is highlighted in the raw data text (middle column), because it was specified as a keyword in the *regex highlighter sidebar* in the bottom left of the DNA window. If a user does not have the right to edit the regex setting, the buttons "Add" and "Remove" in this highlighter would be hidden, but the keyword would nevertheless be visibly highlighted in the text and listed in the regex highlighter sidebar. Thus, if you specify a distinct set of theory-based keywords in advance in order to render the coding procedure semi-automatic, you should not enable this option or select it only for *few users*, as the respective coder could change the keywords. However, if you don´t have a theoretically relevant set of keywords in advance or just specify them as a assistance for your coders, you can allow them to formulate such keywords by themselves. |

## II.3. Statement Types and Variables

Clicking on the third tab in the sidebar of the "Create new database"-menu - ***"Statement Types"*** (*cf. figure 12*) - opens a menu, which allows you to adjust or supplement either the variables or the types of statements, which your coders derive from the raw data.

![Figure 12](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 12.png)

### II.3.1. Adjusting the variables of interest

The statement type ***"DNA Statement"*** represents a text portion of your raw data, where an actor reveals his opinion/belief/etc. about an issue. Thus, the main task of your coder(s) is to identify such text portions and gain the relevant data about the actor or his opinion/belief/etc. Your research question or theory should not only dictate what kind of information should be coded as statements but also which relevant variables of this information should be captured by the coder. As you can see in the "Statement Types"-menu, DNAs preconfiguration allows to capture four variables. Selecting ***"DNA Statement"*** and clicking on the button ***"Edit"*** (*cf. figure 12*) opens a pop-up window (*cf. figure 13*), which reveals the nature of this four preconfigured variables, along whose lines the coders can collect information:

1.  the ***person*** who makes the statement

2.  the ***organization*** the speaker is affiliated with

3.  the ***concept*** (opinion/belief/etc.) which is raised by the actor 

4.  a dummy variable indicating whether the actor ***agrees*** with the concept or not.   

Furthermore the pop-up window depicted in *figure 13* shows, that each variable is assigned to a specific data type: While "person", "organization" and "concept" - according to their nature as nominal variables - will be coded by a short text, "agreement" as a dichotomous variable will be coded as a [boolean data type](https://en.wikipedia.org/wiki/Boolean_data_type#Python.2C_Ruby.2C_and_JavaScript), which accordingly only allows for two forms (either agreement or non-agreement). Neither the data type nor the name of the variables can be changed directly. However by selecting a variable and clicking on the ***"Trash"-symbol*** (on the right side of the "Add Variable"-button, *cf. 4, figure 13*) you can delete a variable and subsequently replace it by a new one. Generating a new variable - either to replace one of the preconfigured variables or because you are interested in further or other than the preset variables - is possible in five simple steps:

      1.  You have to ***select a existing variable*** in order to activate the variable menu (*cf. 1, figure 13*)

       2.  Now you can enter the ***name*** of the new variable in the ***text field*** at the bottom of the pop-up window (*cf. 2, figure 13*). For example, in *figure 13* we are interested in collecting the age of the person who makes the statement. Please note, that DNA does not allow spaces in variable names: Putting a space in the variable name will disable the "Add Variable"-button necessary for step 4.

       3.  Now you can choose the ***data type*** of your variable by ***clicking*** on one of the ***four options***. In our example, we choose the option "integer", as the age of a person is neither a nominal nor a dichotomous variable, but an [integer number](https://en.wikipedia.org/wiki/Integer_(computer_science)) (*cf. 3, figure 13*). 

       4.  You have to click on the ***"Add-Variable"***-button, which has the form of a ***green plus-symbol*** (*cf. 4, figure 13*). If this button is disabled, you probably did not select a existing variable (step 1) or have a space in your variable name (cf. step 4).

       5.  Click the ***"OK"***-button to confirm your choices (*cf. 5, figure 13*).

Please note, that - for the statement type "DNA Statement" - you should only specify variables, in which you have an actual research interest and that accordingly have to be coded for all statements by all coders. If you are interested in additional and optional informations about some statements, you can specify them as variables of the other preconfigured statement type - ***"Annotation"***.

![Figure 13](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 13.png)

### II.3.2. Adjusting the statement types

There are very few research scenarios, in which it is necessary to complement the two existing types of statements. One of the very few instances, in which a further statement type (and an adjustment of "DNA statement") could provide an useful addition, would be, if you study two parallel yet divergent research questions, which employ the same dataset *and* the same coders at the same time. In this case, you could ***first rename*** the statement type "DNA Statement" by ***selecting*** it from the statement type menu, clicking the ***"Edit"***-button (*cf. figure 12*), entering the new name (in this case: "Statement for Research Project 1") in the ***text field on top of the pop-up window*** (*cf. figure 13*) and pressing the ***"OK"***-button (*cf. 5, figure 13*). Subsequently you would open a ***new pop-up window*** by clicking on the ***"Add"***-Button in the statement type menu (*left button in figure 12*), ***name*** the new statement type (in this case: "Statement for Research Project 2") in the text field on top of the pop-up window and ***choose a color*** (different from the other type) by clicking on the colored button next to this text field as well as ***specify the relevant variables*** synchronous to the procedure depicted in [II.3.1.](###II.3.1. Adjusting the variables of interest) However, please evaluate carefully, if your second research interest really necessitates the specification of a second statement type or if it would be possible to either conceptualize it as a variable of the existing statement type or study it sequentially or with a different set of coders (and therefore two datasets). **More than two statement types (besides "Statement" and "Annotation") can cause a confusion of the coders and therefore compromise the validity of the coding procedure**.

## II.4. Final step: Approving your workspace and creating the DNA file 

Finally, clicking on the last tab in the sidebar of the "Create new database"-menu - ***"Summary"*** provides you with a summary of your choices in respect to the configuration of your coding process (*cf. figure 14*). After controlling each of the three informations you can now create your database by clicking on the ***"Create database"***-button. If this button is disabled and you get the report ""No database selected" (*cf. figure 15*), you probably forgot to click the ***Apply-Button*** after specifying your database (cf. step 3 in [II.1.1.](###II.1.1.  Creating a local DNA file)). After creating the database, the new database will open in the main DNA window (*cf. figure 1*) and you can proceed towards [loading up and organizing the raw data](http://github.com).

![Figure 14](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 14.png)

![Figure 15](C:\Users\FelixRolf\Amazon Drive\Felix PC\HiWi\DNA Tutorial\Screenshots\Screenpresso\II. Figure 15.png)

