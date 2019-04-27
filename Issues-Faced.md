* Paper Reading
* Finding details about how to compile and run,client and server programs in cooja.
* Finding details about how to perform tuneslipping in cooja.
* Initially when we ran the server program in cooja,it is giving us memory problems[server program is taking more memory because of the resources described in that program]
* So we removed most of the resources from the server code except hello-world and toggle so that it can run on cooja.
* Then we added the ip-address of server in client code so that client can communicate with server.
* Then we uploaded the images[.sky files of server,client and router code] in flocklab and also created the xml file for test configuration in flocklab.
* First when we ran the test configuration we ran it without serial conf. so because of that we are not getting output like ``` requesting hello/world ``` and other messages,we are only getting toggle at that time.
* After that we have added the serial conf. , so we are getting those messages also.[ascii mote in the serial conf in xml file is responsible for that messages]
* When we ran the xml file in flocklab, after seeing the output we analyzed that server is not getting activated[not connected] and we are also not able to do the tuneslipping in that.
* So we tried to find out how to add a bridge connection between server and client and how to do the tune slipping.
* After that we changed the test configuration as per following: <br>
    ``` Client code- to run it on our own system ``` <br>
    ``` Server code and router code- to run those in the flocklab server ``` <br>
    ``` Output: Empty data <br> ```
* In the above we think that client should be able to ping,but we that we need ip address of server mote which we don't have[we only have port no of it]
* So we are still figuring out how to find the ip address of server mote which is there in flocklab.
