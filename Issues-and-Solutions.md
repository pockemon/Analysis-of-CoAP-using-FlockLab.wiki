* Initially we read the research papers related to coap. The link to these is available in the resources 
  section.
* Next we had to install contiki. If you have ubuntu then there is no need to install a virtual machine,otherwise create 
  virtual machine and add contiki OS in it.

* How to compile and run, client and server programs in cooja. <br>
  Cooja is a simulator where we can demonstrate routing and interaction between motes in a network.
  It is already present in Contiki, in the contiki/tools/cooja directory.
  To run Cooja, in the terminal type: ``` sudo ant jar ``` <br>
  Then type: ``` sudo ant run ```

* To run a simulation in Cooja:
  1. Click on File->Simulation->New simulation->Create
  2. To add motes, click on Motes->Create new mote type->Then choose the mote as per requirement
  3. Browse and select the code which needs to be run on the mote. Compile and create the mote.
  In case there is not enough memory available on the mote to run the code then your code will not compile. In 
  which case the code needs to be optimised and all the unnecessary part of the code has to be removed.

* Finding details about how to perform tuneslipping in cooja.
  Creating a bridge between the client and the server through a border-router is known as tunsliping.<br>
  1. To make the connection, right click on the border-router->select mote tools->Serial socket(SERVER)<br> 
  2. In the window which opens click on start.<br>
  3. Then in the terminal type: make connect-router-cooja. This will perform the tunsliping.<br>
  4. Now you can start running the simulation.<br>
  5. To collect pcap data click on Tools->radio messages.<br> 
     Then in the window which opens click on Analyser->6Lowpan analyser with pcap.
     The generated pcap can be seen in contiki->tools->cooja->build

* Initially when we ran the server program in cooja, it gave us memory problems[server program is taking more memory because of the resources described in that program]. This happens because the memory available on IoT devices is very constrained.
To deal with this issue we had to remove many resources, which we were not using in our simulation, from the server code. So we removed most of the resources except hello-world and toggle as we needed these for testing purposes.
* In the cooja simulation by clicking on View->Address, we displayed the address. Then we added this IP-address of the server in the client code so that the client could communicate with the server.
On running the cooja simulation we were able to observe the CON and ACK messages being sent in the pcap, also we could see the Hello World resource being accessed.

* How to upload images in flocklab web interface? <br>
  1. First login into the flocklab web interface [https://user.flocklab.ethz.ch/user/login.php]
  2. After this go to manage tests section [https://user.flocklab.ethz.ch/user/images.php]
  3. In the manage tests section,click on add new test image.
  4. After that select the image you want to upload(.sky file which is there in our github repo),OS(in which you want to 
     upload-in our case it is contiki), Platform(in our case it is Tmote) and click on Upload image button. <br>
  5. When you click on upload image then your image will be shown in manage images section with specific ID given to it by 
     flocklab.


* Running a simulation in flock lab:
Compile the server, client and border-router codes. Upload the images[.sky files of server, client and router code] in flock lab. Create a xml file for test configuration in flock lab. The instruction to do this are available on the flocklab website in the tutorials section.
To compile a code for sky mote: ``` make <program_name> TARGET=sky ```

* Initially we were not getting any output like ``` requesting hello/world ``` , etc and other messages.
* To deal with this we added the <serial conf> tag in the xml file.
```
         <serialConf>
		<obsIds>004</obsIds> 		
		<baudrate>115200</baudrate> 
		<mode>ascii</mode>
	</serialConf>	
```
The ascii mode is responsible for generating the output file.

* After running the simulation in flocklab, we analysed the output and observed that server is not getting activated[not connected] and we are also not able to do the tunslipping to create the bridge between the client, server and border-router.<br>

* So we tried to find out how to add a bridge connection between server and client and how to do the tune slipping. <br>

* After that we changed the test configuration as per following: <br>
    ``` Client code- to run it on our own system ``` <br>
    ``` Server code and router code- to run those in the flocklab server ``` <br>
    ``` Output: Empty data <br> ```

* In the above we think that client should be able to ping,but we that we need ip address of server mote which we don't have[we only have port no of it] <br>

* So we are still figuring out how to find the ip address of server mote which is there in flocklab.
