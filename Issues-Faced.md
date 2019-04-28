* Initially we read the research papers related to coap. The link to these is available in the resources 
  section.
* Next we had to install contiki. If you have ubuntu then there is no need to install a virtual machine. 
* How to compile and run, client and server programs in cooja.
  Cooja is a simulator where we can demonstrate routing and interaction between motes in a network.
  It is already present in Contiki, in the contiki/tools/cooja directory.
  To run Cooja, in the terminal type: sudo ant jar
  Then type: sudo ant run

* To run a simulation in Cooja:
  1. Click on File->Simulation->New simulation->Create
  2. To add motes, click on Motes->Create new mote type->Then choose the mote as per requirement
  3. Browse and select the code which needs to be run on the mote. Compile and create the mote.
  In case there is not enough memory available on the mote to run the code then your code will not compile. In 
  which case the code needs to be optimised and all the unnecessary part of the code has to be removed.

* Finding details about how to perform tuneslipping in cooja.
  Creating a bridge between the client and the server through a border-router is known as tunsliping. 
  /5. To make the connection, right click on the border-router->select mote tools->Serial socket(SERVER) 
  \6. In the window which opens click on start.
  7. Then in the terminal type: make connect-router-cooja. This will perform the tunsliping.
  8. Now you can start running the simulation.
  9. To collect pcap data click on Tools->radio messages. 
     Then in the window which opens click on Analyser->6Lowpan analyser with pcap.
     The generated pcap can be seen in contiki->tools->cooja->build

* Initially when we ran the server program in cooja, it gave us memory problems[server program is taking more memory because of the resources described in that program]. This happens because the memory available on IoT devices is very constrained.
* To deal with this issue we had to remove many resources, which we were not using in our simulation, from the 
  server code. So we removed most of the resources except hello-world and toggle as we needed these for testing purposes.
* Then we added the ip-address of server in client code so that client can communicate with server.
* Then we uploaded the images[.sky files of server, client and router code] in flocklab and also created the xml file for test configuration in flocklab.
* First when we ran the test configuration we ran it without serial conf. so because of that we are not getting output like ``` requesting hello/world ``` and other messages, we are only getting toggle at that time.
* After that we have added the serial conf. , so we are getting those messages also.[ascii mote in the serial conf in xml file is responsible for that messages]
* When we ran the xml file in flocklab, after seeing the output we analyzed that server is not getting activated[not connected] and we are also not able to do the tuneslipping in that.
* So we tried to find out how to add a bridge connection between server and client and how to do the tune slipping.
* After that we changed the test configuration as per following: <br>
    ``` Client code- to run it on our own system ``` <br>
    ``` Server code and router code- to run those in the flocklab server ``` <br>
    ``` Output: Empty data <br> ```
* In the above we think that client should be able to ping,but we that we need ip address of server mote which we don't have[we only have port no of it]
* So we are still figuring out how to find the ip address of server mote which is there in flocklab.
