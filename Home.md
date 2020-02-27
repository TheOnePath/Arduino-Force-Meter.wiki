<html>
<body>
<h1> Welcome to the Official Arduino Force Meter Wiki! </h1>

This module provides a Real-Time serial data stream, read-only, from an Arduino that's connected via COMs port.<br>

<b>NOTE:</b><i>This module is in beta stages and redevelopment will be necessary for improved efficiency later on.</i><br>
<b>CREDIT:</b><i>created by Ethan Smith-Coss</i>

<p>The baurate of the Arduino must be set at 9600 and if the COMs port stored does not match the Arduino then
this module will reconnect to the correct port and store the new COM port. If the connection to Arduino is
lost then the script will try and reconnect to the Arduino on the same port every 10 seconds. If this is
unsuccessful then a new port is searched for, becoming the new COMs port and stored, however if the Arduino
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
<ul><code>flags</code>:
<ul><code>flush '-f'</code>&nbsp;&nbsp;|&nbsp;&nbsp;delete all CSV files generated from events. Files are unlinked and are not retrievable. NOTE: files stored in <code>results</code> are not filtered to CSV only, beware of additional files stored in this directory as they too are deleted!<br>
<code>reset '-r'</code>&nbsp;&nbsp;|&nbsp;&nbsp;reset variables in the <code>setup.ini</code> file. Notable defaults are <code>count</code> under <code>[SETUP]</code> to reset the default naming convention for CSV files of recorded events.
</ul></ul></ul></ul></ul>
</div>
</body>
</html>