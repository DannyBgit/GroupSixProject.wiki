The program will be written using the Python using procedural code. The program will import the PyGame to perform the audio-related functionality.  

 
The program will have 3 application layers: data, engine and display. 

 
The data layer will be responsible for receiving a target file path, pointing to a directory located on the user’s computer. The layer will iterate across the directory’s files and extract the file path and metadata. Once the raw file data has been collected, it will be mapped to a data structure which groups the metadata by file.  

 
The engine layer will be responsible for the main logic of the music player and contain the code to interact with the other layers. Initially, when the program begins execution, the layer will set up the required default values, such as volume, playlist index, and the current track play back status. The layer will also take care of interpreting the user’s console command. The types of commands that the user will be able to enter, will cover the playback controls, volume controls, and the option to exit the program.  

 
The display layer would be responsible for the main outputs of the music player. The primary output intended for the project is a console interface. The console would be used to display the current playlist of files that have been imported, as well as the data regarding the currently playing track – updated each time a new track is played. The layer would also deal with user commands, by providing a continuous prompt for entering console commands, which once entered, will be validated internally, and used as string parameters for determining which engine function is required to be executed. 
![](https://i.imgur.com/vSxY4NJ.png) 

https://imgur.com/a/baHGxjC