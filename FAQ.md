# Frequently asked questions

> How to chmod to 777?
>> Well it depend on the ftp software you are using.
>>
>> For most of them , just right-click on the file[example index.php]
>>
>> Click on button set attribute or change permission,
>>
>> Then write 777 in the display box or by clicking on all the radio button.
>>
>> That all.

> You get the message” Error getting access image url”
>> Download the latest rapidleech script.

> Progress bar is not seen while server is downloading
>> Don’t worry, after few minutes refresh the page, you will see your files has been downloaded and listed under server files menu.

> You get the message” Service speaks that it is necessary to wait XX seconds”
>> This is because it is time limit set by the filehosting service in order for free users to download, so just wait

> Download does not work, got the 5kb file.
>> Well, download the latest rapidleech script.
>>
>> OR
>>
>> You are tyring to download via your premium account ,and it must have maxxed out its daily bandwidth which is limited by the filehosting service to every premium user per day.

> How to setup password on rapidleech ?
>> 1. Open config.php using notepad (or Any ASCII editor).
>> 2. Find $login = false;
>>> set : $login = **true**;
>> 3. Find $users = array('admin' => 'admin', 'test' => 'test');
>>> set $users = array('**user1**' => '**pass1**', '**user2**' => '**pass2**');
>>>
>>> where **user1** means your Username and **pass1** means your Password.
>> 4. Change them as you like.
>> 5. Save the file and upload it to the web server.
>> 6. Now it will ask for user name and password every time the page is opened.

> I want to split files and then join them after I have downloaded it to my Pc.
>> Say you have a file on webserver. [aa.avi]
>> 
>> You splitted it using rapidleech split option in suppose 2 parts.
>>
>> You will get 3 files
>>
>>> aa.001
>>>
>>> aa.002
>>>
>>> aa.crc
>>
>> Download all these files to your PC and put them in 1 folder
>> 
>> Download the software: [HJSplit](http://www.treepad.net/download/hjsplit.zip)
>>
>> Run the software
>>> select the .crc or .001 file and click join

> How to download files from a FTP site which requires a username and password and cannot b logged in as anonymous using rapidleech?
>> In the download box type:
>> 
>>> ftp://username:password@theftpsite/example.zip

> Can rapidleech download torrent files.
>> Sorry, no.

> Couldn’t Connect To Rapidshare.com At Port 80 ?
>> Well Your hosting provider has blocked the usage of port 80 in order to stop proxy and rapidleech type of scripts. Ask him to allow access of port 80 or change over to a new web host.

> While Downloading From Megaupload It Says Chmod Folder to 777 , but it is 777 ?
>> Megaupload has limited downloading of files per country , so if you get this error then country where you host your server or ip has reached its limit of downloading files set by Megaupload . So Try Again Later.

> Why I Get Slow Speeds While Downloading Via Rapidleech ?
>> Rapidleech is a script which uses your server to download file to your server , it neither limits speed nor regulates it. So if you get slow speed then you server is having too many connection or too many downloads going on or it is on slow speeds

> My Download Stops After XX Time Or XX MB ?
>> Either your host has PHP Time Execution limit or file size limit. Ask them is it possible to remove the php time limit in php.ini file or file size limit. If yes ask them where is the php.ini file.

> Does Rapidleech Uses A Premium Account ?
>> Well Rapidleech just downloads file like a free user from the file hosting service the difference is that it downloads at a higher speed . You can use premium account too to download file if you are a uploader[Downloading and uploading back again ].

> Where Can I Find Rapidleech Hosting ?
>> Well currently there is no hosting company that provides rapidleech hosting , but i am going to sell rapidleech hosting here but the server costs too much and i am not that rich to buy a server of my own i have collected some money but am falling short by a little, so do donate me some money via the paypal button in the sidebar and i will get a server soon for rapidleech hosting. Otherwise buy a dedicated server for your own personal rapidleech.

## From:
* [rapidleech.info/rapidleech/faq/](https://web.archive.org/web/20090224143746/http://rapidleech.info:80/rapidleech/faq/)
* [wiki.rapidleech.com/FAQ](https://web.archive.org/web/20140626122951/http://wiki.rapidleech.com/FAQ)
* [FAQ by Worldsoft786](https://web.archive.org/web/20081211152049/http://www.rapidleech.com:80/index.php?showtopic=813)