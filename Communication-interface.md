# Write own communication interface

[[New Way]]
[[Deprecated Way]]

To write an own communication interface you have to extend the MARSClient.java interface.

MARS will "lookup" for all MARSClients and instantiate them.

For this reason you have to add an ServiceProvider to your MARSClient implementation.
<pre><code class="java">
@ServiceProvider(service=MARSClient.class)
</code></pre>

A very simple implementation, with no outside communication, is provided in MARSClientTest.java

For incoming data (from MARS, i.e. sensors) you have to override the 
<pre><code class="java">
public void onNewData(MARSClientEvent e) 
</code></pre>
method. Here you will get all sensory data like from the pressure sensor.

For outgoing data you will need the AUV_Manager object. You will need to override the
<pre><code class="java">
public void setAUVManager(AUV_Manager auvManager)
</code></pre>
method. With the help of the AUV_Manager you can search for AUVs and PhysicalExchangers(Actuators,...) and work with them.