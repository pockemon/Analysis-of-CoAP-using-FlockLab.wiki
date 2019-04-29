* Initially we read the research papers related to coap. The link to these is available in the resources 
  section.
* Next we had to install contiki. If you have ubuntu then there is no need to install a virtual 
  machine, otherwise create a virtual machine and add contiki OS in it.

* How to compile and run, client and server programs in cooja. <br>
  Cooja is a simulator where we can demonstrate routing and interaction between motes in a network.
  It is already present in Contiki, in the contiki/tools/cooja directory.
  To run Cooja, in the terminal type: ``` sudo ant jar ``` <br>
  Then type: ``` sudo ant run ```

* To run a simulation in Cooja:
  1. Click on ``` File->Simulation->New simulation->Create ```
  2. To add motes, click on ``` Motes->Create new mote type->Then choose the mote as per requirement ```
  3. Browse and select the code which needs to be run on the mote. Compile and create the mote.
  In case there is not enough memory available on the mote to run the code then your code will not compile. In 
  which case the code needs to be optimised and all the unnecessary part of the code has to be removed.

* Initially when we ran the server program in cooja, it gave us memory problems[server program is taking more memory because of the resources described in that program]. This happens because the memory available on IoT devices is very constrained.
To deal with this issue we had to remove many resources, which we were not using in our simulation, from the server code. So we removed most of the resources except hello-world and toggle as we needed these for testing purposes.

* The er-example-client code does not access the 'hello' resource and so we need to add the service url 'test/hello' into the client code.

* Finding details about how to perform tuneslipping in cooja.
  Creating a bridge between the client and the server through a border-router is known as tunsliping.<br>
  1. To make the connection, right click on the ``` border-router->select mote tools->Serial socket(SERVER) ``` <br> 
  2. In the window which opens click on start.<br>
  3. Then in the terminal type: make connect-router-cooja. This will perform the tunsliping.<br>
  4. Now you can start running the simulation.<br>
  5. To collect pcap data click on Tools->radio messages.<br> 
     Then in the window which opens click on ``` Analyser->6Lowpan analyser with pcap ``` .
     The generated pcap can be seen in ``` contiki->tools->cooja->build ```

* In the cooja simulation by clicking on ``` View->Address ``` , we displayed the address. Then we added this IP-address of the server in the client code so that the client could communicate with the server.
On running the cooja simulation we were able to observe the CON and ACK messages being sent in the pcap, also we could see the Hello World resource being accessed in the mote output.

* Running a simulation in flock lab:
Compile the server, client and border-router codes. Upload the images[.sky files of server, client and router code] in flock lab. Create a xml file for test configuration in flock lab. The instructions to do this are available on the flocklab website in the tutorials section.
To compile a code for sky mote: ``` make <program_name> TARGET=sky ```

* How to upload images in the flocklab web interface? <br>
  1. First login into the flocklab web interface [https://user.flocklab.ethz.ch/user/login.php]
  2. After this go to manage tests section [https://user.flocklab.ethz.ch/user/images.php]
  3. In the manage tests section, click on add new test image.
  4. After that select the image you want to upload(.sky file which is there in our GitHub repo), OS(in which you want to upload-in our case it is Contiki), Platform(in our case it is Tmote) and click on Upload image button. <br>
  5. When you click on upload image then your image will be shown in manage images section with specific ID given to it by flocklab.

* Initially we were not getting any output like requesting hello/world, etc and other messages.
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
```
     Run the client code on our systems
     Run the server code and router code in the flocklab server
     But even by this, we obtained blank output files
```

* How to run the client code on your own system and then perform tunslipping:
1. On the desktop machine type: <br>
  ```  make er-example-client TARGET=minimal-net or make er-example-client TARGET=sky ``` <br>
   ``` sudo ./er-example-client.minimal-net  or sudo ./er-example-client.sky ```  <br>

2. Once the test has started in flocklab, you need to create a tunnel between the Border Router and your 
   desktop. For that you should have the correct Serial Configuration, otherwise, you won't have the permission 
   for connecting to the flocklab node
```
   <serialConf>
      <obsIds>004</obsIds> 
      <port>serial</port> 
      <baudrate>115200</baudrate> 
      <mode>ascii</mode> 
      <remoteIp>YOUR_IP</remoteIp> 
   </serialConf>
```
3. Contiki provides the contiki/tools/tunslip6 tool that we call to connect to the Border Router. This tool 
   converts IP packets to SLIP and vice versa:
   
   ```sudo contiki/tools/tunslip6 -a whymper.ee.ethz.ch -p PORT aaaa::1/64```

   PORT can be calculated based on the id of flocklab observer node: 50100 + NodeID
   aaaa::1/64 defines the prefix that the RPL Border Router uses for distributing global IPv6 addresses among 
   its child nodes

   tunslip6 creates a tun interface (tun0). 

4. In order to be able to communicate with the Border Router and the nodes behind it, we need to fix the routing 
   on our machine. For example, on MAC OS we create the routing for the subnet aaaa:1 to go through tun0:

   ```sudo route add -inet6 -net aaaa::1 -prefixlen 64 -interface tun0```

5. Now we should be able to ping all the nodes behind the Border Router:
   
   ```ping6 aaaa::200:0:0:3```


6. dtls-server: The minimal-net creates a tap device, which should get a subnet assigned, for instance 
   fdfd::1/64

   ```sudo ifconfig tap0 inet6 fdfd::1/64 up```
  
   Make sure you can ping the dtls-server. On some machines, you have to add the routing for tap device:
   
   ```sudo route add -inet6 -net fdfd::1 -prefixlen 64 -interface tap0```

   Now if the local routing is correct, dtls-client from Flocklab can talk to dtls-server on our machine.
 
* In the above we think that client should be able to ping the server, but we need the IP address of server mote which we don't have[we only have port no of it]. 

* If we are able to ping the server from the client running on our system then we think even the coap code will 
  also run perfectly and the hello resource will also get accessed by the server and we will get the desired 
  output. 

