# Analyze logs
The log files output by Savannah Manager from Savannah Manager v2.6.52.0 can be analyzed and information can be output in TSV format.  

## Open Log Viewer
![1](Images/AnalyzeLog/En/1.png)  
The log viewer can be opened from "Tools -> Log Viewer".  

## See Analysis Results
![2](Images/AnalyzeLog/Ja/2.png)  
You will see a list of log files output by Savannah Manager 2 in the list on the left when you open the Log Viewer.  
Click a log of the day you want see and the log is displayed to right column.

### Log
The "Log" tab displays the contents of the log file as is.  
Initially the amount of information displayed is small to reduce memory consumption, but as you scroll through, the continuation will be loaded sequentially.  

![3](Images/AnalyzeLog/Ja/3.png)  
To search for a specific string, enter search word in the "Filter" field and click the "Apply" button to search the log contents and display the hit lines.  
Advanced searches using regular expression patterns are also possible.  

### Player
![4](Images/AnalyzeLog/Ja/4.png)  
The "Players" tab lists all players who have logged in/logged out.  
The information displayed is as follows.  

|項目|説明|備考|
|:--|:---|:------------|
|Date|The date and time logged in/logged out.||
|In/Out|logged in/logged out.||
|Name|The name of the user.||
|Id|The id of the user.||
|Steam Id|The Steam ID of the user.||
|IP|The IP address of the user.|Cannot be retrieved when logged out.|
|Position|The position (X/Y/Z) of the user.|Cannot be retrieved when logged out.|

\*Support only a20 in Savannah Manager v2.6.52.0.  

### Chat
![5](Images/AnalyzeLog/Ja/5.png)  
The "Chat" tab displays the chat messages that users have said, along with the date, time, and name.  
Chat from the server is also supported for display.  

\*Support only a20 in Savannah Manager v2.6.52.0.  


## Export results to file
### Player
![6](Images/AnalyzeLog/Ja/6.png)  
To output the player analysis results in TSV format, right-click on the player list and click "Export Players to File.  
\*"Tools" to "Export Player" is the same function.  


### Chat
![8](Images/AnalyzeLog/Ja/8.png)  
To output the chat analysis results in TSV format, right-click on the player list and click "Export Chats to File.  
\*"Tools" to "Export Chat" is the same function.  


### Log Export
![7](Images/AnalyzeLog/Ja/7.png)  
The "Log Export" screen will open on both player and chat.  

The "Column Definition" list on the left shows the order of the items to be output.  
Select the column you want to move and drag and drop it to the desired location if you want to adjust the position of an item.  

The "Preview" on the right shows the actual output text.  
This will also change at the same time if you adjust the columns.  
You can save the text to a file, or you can select all of the text, copy it, and paste it into Excel, etc.  

To output to a file, click the "Save" button and select a destination.  
Follow the save dialog to save the file and you are done.  


## Analyze logs exported another clients
Savannah Manager can analyze them if the logs are output by 7dtd's Telnet.  
Now it is not possible to read them for  Savannah Manager individually at this stage, they can be read by saving them as *.log files in the following directory  

[The directory of Savannah Manager 2]\\logs

ex: D:\\Tools\\SavannahManager2\\logs