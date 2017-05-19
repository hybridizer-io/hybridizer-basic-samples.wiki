This sample do exactly the same compute than the previous but it uses float4 instead of float.
The only thing is a thread works now on 4 option instead of one. The using of float4 reduce the compute time because it store and load data in size128 that have a better bandwidth than the float with size32.  

**Black Scholes float4 :**  
![float4](https://img4.hostingpics.net/pics/713811Blackscholesloadstore128.jpg "float4 size128") 
 
**Blach Scholes float :**  
![float](https://img4.hostingpics.net/pics/815821Blackscholesloadstore32.jpg "float size32")  

We can see this fact when we analyze the bandwidth, we have an improvement with float4


<table><tr><td width="345px" align="center"><strong>Black Scholes float4 </strong>  </td>
           <td width="345px" align="center"><strong>Black Scholes float </strong></td></tr>
       <tr><td align="center"><img alt="float4 bandwidth" src="https://img4.hostingpics.net/pics/142741Blackscholesbandwith128.jpg"></td>
           <td align="center"><img alt="float4 bandwidth" src="https://img4.hostingpics.net/pics/754056Blackscholesbandwith32.jpg"></td></tr></table>  

With float I have on my device a bandwidth of 27.24 Gb/s and with float4 I have a bandwidth of 28.33 Gb/s, it's an improvment of 3.67% and we are very near the max capability of the device (approximately 94%).





<p> </p>  

<table ><tr><td width="230px">[[BlackScholes]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Matrix Cusparse]]</td></tr></table>