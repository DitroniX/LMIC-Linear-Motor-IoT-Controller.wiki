The <strong>LMIC</strong> board contains principally a L6205 DMOS Full Bridge DC Motor Driver and Hardware Safety Circuit, controlled from an ESP8266.

The Hardware Safety Circuit on the LMIC board, continually monitoring the L6205 for an over-load (Linear Motor Jam for example) , shorted output, thermal trip, cross conduction protection, voltage lockout.  Upon a fault, the SFLAG net is pulled HIGH.

&nbsp;

<em>L6205 Block Diagram example.</em>

<a href="https://ditronix.net/wp-content/uploads/2023/01/L6205-Block-Diagram.jpg"><img class="aligncenter wp-image-3088 size-full" src="https://ditronix.net/wp-content/uploads/2023/01/L6205-Block-Diagram.jpg" alt="" width="697" height="459" /></a>

<em>Safety and Driver Output Schematic Extract<em>

![](https://ditronix.net/wp-content/uploads/2023/01/LMIC-Safety-and-Output-Driver.jpg)

<em>Photo Normal boot display example.</em>

<a href="https://ditronix.net/wp-content/uploads/2023/01/LMIC-ESP8266-SDK-v1-2211-105-OLED-LMIC.jpg"><img class="aligncenter size-medium wp-image-3078" src="https://ditronix.net/wp-content/uploads/2023/01/LMIC-ESP8266-SDK-v1-2211-105-OLED-LMIC-300x243.jpg" alt="" width=50% /></a>

&nbsp;
***


All <strong>LMIC</strong> boards are tested, as part of production, using the below code which can be found in the <a href="https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller">GitHub</a> repository.  'LMIC-1_Test_Code_Bring_Up_Hardware_Test'
<ul>
 	<li>The Motor Driver is capable of controlling DC motors with up-to 6A total load current, spread across the three output terminals.</li>
 	<li>The <strong>LMIC</strong> Board has a SMT 6A (Time Delay/Slow Blow) fuse, on the board (BEL 0685T6000-01 1206)</li>
 	<li>The Safety Hardware Circuit will pull the SFLAG HIGH, upon a detected fault.  It is up to the code, to determine what to do with it.
<ul>
 	<li>SFLAG is connected to the ESP8266 GPIO12 and this should be monitored.</li>
</ul>
</li>
</ul>
In the 'LMIC-1_Test_Code_Bring_Up_Hardware_Test' code, you will see a function which is used for a custom delay timer (<em>DelayFaultCheck</em>), which in turn calls every millis, the hardware monitor (<em>FaultConditionCheck</em>).  The reason for this fast safety checking is to catch an error very quickly, so not to damage either the LMIC board, or what-ever the DC Linear Motor is connected too.
<br><br>
<em>Note: The example code could be updated and the SFLAG GPIO14 monitored using an <a href="https://lastminuteengineers.com/handling-esp8266-gpio-interrupts-tutorial/">interrupt</a>. This could be external or pin change, using example</em>
<pre><em><code><span class="func">attachInterrupt</span>(14, ISR, Mode);</code></em></pre>
&nbsp;

The <em>DelayFaultCheck</em> routine simply cycles, based on millis (1000 millis per second), to derive a required time period in seconds.  So <em>DelayFaultCheck(2); </em> will simply delay for 2 seconds.  However, throughout the 2 seconds, on every millis, the code will call <em>FaultConditionCheck</em>.

The <em>FaultConditionCheck</em> routine monitors the Safety Circuit SFLAG net on GPIO14.  If it is LOW, will continue as normal.  If it is HIGH , then the code will essentially:
<ul>
 	<li>Set a pause, to reset the WDT (Watch Dog Timer)</li>
 	<li>Force the Motor Driver IC to be disabled.  Both outputs are set LOW - Motor stops!</li>
 	<li>Status LED flashes 20 time as an alert</li>
 	<li>OLED and Serial Output message updated</li>
 	<li>Restart the ESP8266</li>
 	<li>Cycle repeats</li>
</ul>
Two important options are included in the <em>FaultConditionCheck </em>routine.  This pertains to 'Check EN_1':.
<ul>
 	<li>If HIGH, the board will restart on a fault,  upon a automatically Soft or manual Hard Reset.</li>
 	<li>If LOW, the board will LATCH on a fault and the <span style="text-decoration: underline;">only way to Enable the Motor Driver, is a Power Cycle or Hard Reset</span>.</li>
</ul>
The OLED has been setup to demonstrate the fault.

&nbsp;

<em>Photo OLED examples displaying normal running and cycling of the Motor Driver output.</em>
<p style="text-align: center;"><a href="https://ditronix.net/wp-content/uploads/2023/01/LMIC-ESP8266-SDK-v1-2211-105-OLED-1B-HIGH.jpg"><img class="alignleft wp-image-3080" src="https://ditronix.net/wp-content/uploads/2023/01/LMIC-ESP8266-SDK-v1-2211-105-OLED-1B-HIGH-300x229.jpg" alt="" width=33% /></a> <a href="https://ditronix.net/wp-content/uploads/2023/01/LMIC-ESP8266-SDK-v1-2211-105-OLED-1A-HIGH.jpg"><img class="alignleft wp-image-3079" src="https://ditronix.net/wp-content/uploads/2023/01/LMIC-ESP8266-SDK-v1-2211-105-OLED-1A-HIGH-300x230.jpg" alt="" width=33% /></a></p>
&nbsp;

<em>Photo OLED examples displaying a hardware Safety Fault.  The right display, shown the Latched option enabled.</em>
<p style="text-align: left;"><a href="https://ditronix.net/wp-content/uploads/2023/01/LMIC-ESP8266-SDK-v1-2211-105-OLED-CHECK-FAULT.jpg">
<img class="alignleft wp-image-3075" src="https://ditronix.net/wp-content/uploads/2023/01/LMIC-ESP8266-SDK-v1-2211-105-OLED-CHECK-FAULT-300x212.jpg" alt="" width=33% /></a> <a href="https://ditronix.net/wp-content/uploads/2023/01/LMIC-ESP8266-SDK-v1-2211-105-OLED-LATCHED.jpg"><img class="alignnone wp-image-3077" src="https://ditronix.net/wp-content/uploads/2023/01/LMIC-ESP8266-SDK-v1-2211-105-OLED-LATCHED-300x237.jpg" alt="" width=33% /></a></p>
&nbsp;

The [test example code](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/tree/main/Code) will in either option, force an automatic soft reboot of the ESP8266.  You can decide what to do after, as you develop the code for your application.

