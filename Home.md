<html>
<body>
<h1> Welcome to the Official Arduino Force Meter Wiki! </h1>

This module provides a Real-Time serial data stream, read-only, from an Arduino that's connected via <code>COM</code>s port.<br>

<b>NOTE:</b><i>This module is in beta stages and redevelopment will be necessary for improved efficiency later on.</i><br>
<b>CREDIT:</b><i>created by Ethan Smith-Coss</i>

<p>The baurate of the Arduino must be set at 9600 and if the <code>COM</code>s port stored does not match the Arduino then
this module will reconnect to the correct port and store the new <code>COM</code> port. If the connection to Arduino is
lost then the script will try and reconnect to the Arduino on the same port every 10 seconds. If this is
unsuccessful then a new port is searched for, becoming the new <code>COM</code>s port and stored, however if the Arduino
is found on the same port and baurate then the connection is re-established and the program starts over again.</p>

<hr />

<p>Some important classes and methods of this module.<p>
<div>
<ul><code><h4>class Connect&nbsp;&nbsp;&nbsp;&nbsp;flags: flush '-f', reset '-r':</h4></code>
<ul><p>This is the main class of the whole application and should be the primary reference point when
calling the module externally. This class does not take any parameters and initialises some
important global variables as followed:</p>
<ul><code>self.port</code>&nbsp;&nbsp;|&nbsp;&nbsp;the main <code>COM</code>s port that is used to create a serial link to the Arduino.</p><br>
<code>self.bps</code>&nbsp;&nbsp;|&nbsp;&nbsp;the baurate of the Arduino that's used in conjunction with <code>self.port</code>.<br>
<code>self.ports_list</code> &nbsp;&nbsp;|&nbsp;&nbsp; a list of the currently available <code>COM</code>s ports<br>
<code>self.app</code> &nbsp;&nbsp;|&nbsp;&nbsp;an object variable of the <code>class Main</code>. To access variables and methods
within Main, this variable should be</ul></ul></ul>
</div>
<div>
<ul>
<code><h4>function connect()&nbsp;&nbsp;&nbsp;&nbsp;parameters | self&nbsp;&nbsp;&nbsp;&nbsp;belongs to | Connect:</h4></code>
<ul><p>This function is responsible for initialising the serial connection to the Arduino on the defined
ports in class Connect. If the connection is not established then the program will search for another
available port and reconnect on that port or re-establish the same connection - both occur after 10 seconds.
<br>
If the connection to the Arduino is lost whilst reading the serial data stream, then this function is too responsible for reconnecting the serial data stream.</p>
<p>Some notable global variables within this function accessed through <code>class Connect</code>:</p>
<ul><code>self.arduino</code>&nbsp;&nbsp;|&nbsp;&nbsp;this is the main variable that holds a link to the arduino and is reads the serial data stream forever. If the connection to the Arduino is lost this variable loses its link and raises the exception <code>serial.SerialException()</code> in function <code>main()</code><br>
<code>self.connection_lost</code>&nbsp;&nbsp;|&nbsp;&nbsp;responsible for determining when the connection to the Arduino is lost and re-established during conditional verification.
</ul></ul></ul>
</div>
<div>
<ul>
<code><h4>function flags()&nbsp;&nbsp;&nbsp;&nbsp;parameters | self, flag_list&nbsp;&nbsp;&nbsp;&nbsp;belongs to | Connect:</h4></code>
<ul><p>This function interprets flags passed to <code>class Connect</code> through the CLI on program execute.<br>
The valid flags are as followed:</p>
<code>flags</code>:
<ul><code>flush '-f'</code>&nbsp;&nbsp;|&nbsp;&nbsp;delete all CSV files generated from events. Files are unlinked and are not retrievable. NOTE: files stored in <code>results</code> are not filtered to CSV only, beware of additional files stored in this directory as they too are deleted!<br>
<code>reset '-r'</code>&nbsp;&nbsp;|&nbsp;&nbsp;reset variables in the <code>setup.ini</code> file. Notable defaults are <code>count</code> under <code>[SETUP]</code> to reset the default naming convention for CSV files of recorded events.
</ul></ul></ul></ul>
</div>
<div>
<ul>
<code><h4>class Main&nbsp;&nbsp;&nbsp;&nbsp;parameter | tk.Tk:</h4></code>
<ul>This is the main class that creates the tkinter framework window for the real-time serial data stream. Here, 3 variable labels are created, Force, Newtons and Time, each of which changes in-response to the incoming data stream.<br>
Some important variables are as followed:
<ul><code>self.force</code>&nbsp;&nbsp;|&nbsp;&nbsp;the variable label that changes depending on the level of force read from the incoming serial data stream.<br>
<code>self.newton</code>&nbsp;&nbsp;|&nbsp;&nbsp;the variable label that changes depending on the calculated newton force read from the incoming serial data stream.<br>
<code>self.time</code>&nbsp;&nbsp;|&nbsp;&nbsp;the variable label that changes according to the internal elapsed time of the Arduino read from the incoming serial data stream.
</ul></ul></ul>
</div>
<div>
<ul>
<code><h4>class PortsMenu()&nbsp;&nbsp;&nbsp;&nbsp;parameters | tk.Tk</h4></code>
<ul>This class is a second window using the <code>Tkinter</code> framework to allow the change of the selected <code>COM</code> port and is responsible for allowing the user to set the port if the default stored in <code>setup.ini</code>, <code>port</code> under <code>[SETUP]</code> if the port is different. All variables are local to this class.
</ul></ul>
</div>
<div>
<ul>
<code><h4>function update_ports_list()&nbsp;&nbsp;&nbsp;&nbsp;parameters | self&nbsp;&nbsp;&nbsp;&nbsp;belongs to | PortsMenu</h4></code>
<ul>This functions get a list of all the avaiblable <code>COM</code> ports that is found by the system. If this list is empty then the user is notified, a device should then be plugged into the system via USB and the window closed and reopened. If one or multiple <code>COM</code> ports are found then they are added to a list for <code>Tkinter OptionMenu()</code> widget, a selectable drop down list menu. <br>Function is called by <code>optionmenu_onchange()</code>
</ul></ul>
</div>
</body>
</html>