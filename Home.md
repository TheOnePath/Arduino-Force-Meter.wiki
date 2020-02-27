<html>
<body>
<h1> Welcome to the Official Arduino Force Meter Wiki! </h1>

This module provides a Real-Time serial data stream, read-only, from an Arduino that's connected via COMs port.<br>

<b>NOTE:</b> <i>This module is in beta stages and redevelopment will be necessary for improved efficiency later on.</i><br>
<b>CREDIT:</b> <i>created by Ethan Smith-Coss</i>

<p>The baurate of the Arduino must be set at 9600 and if the COMs port stored does not match the Arduino then
this module will reconnect to the correct port and store the new COM port. If the connection to Arduino is
lost then the script will try and reconnect to the Arduino on the same port every 10 seconds. If this is
unsuccessful then a new port is searched for, becoming the new COMs port and stored, however if the Arduino
is found on the same port and baurate then the connection is re-established and the program starts over again.</p>

<hr />

Some important classes and methods of this module.
<ul><code><h4>class Connect&nbsp;&nbsp;&nbsp;&nbsp;flags: flush '-f', reset '-r':</h4></code>
<ul>This is the main class of the whole application and should be the primary reference point when
calling the module externally. This class does not take any parameters and initialises some
important global variables as followed:
<ul><code>self.port</code>&nbsp;&nbsp;|&nbsp;&nbsp;the main COMs port that is used to create a serial link to the Arduino.</p><br>
<code>self.bps</code>&nbsp;&nbsp;|&nbsp;&nbsp;the baurate of the Arduino that's used in conjunction with self.port.<br>
<code>self.ports_list</code> &nbsp;&nbsp;|&nbsp;&nbsp; a list of the currently available COMs ports<br>
<code>self.app</code> &nbsp;&nbsp;|&nbsp;&nbsp;an object variable of the class Main. To access variables and methods
within Main, this variable should be</ul></ul></ul>
</body>
</html>