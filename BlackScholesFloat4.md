This sample do exactly the same compute than the previous but it uses float4 instead of float.
The only thing is a thread works now on 4 option instead of one. The using of float4 reduce the compute time because it store and load data in size128 that have a better bandwith than the float with size32.  

**Black Scholes float4 :**  
![float4](https://img4.hostingpics.net/pics/713811Blackscholesloadstore128.jpg "float4 size128") 
 
**Blach Scholes float :**  
![float](https://img4.hostingpics.net/pics/815821Blackscholesloadstore32.jpg "float size32")  

We can see this fact when we analyze the bandwith, we have an improvement with float4


<table style="border : none;"><tr><td width="345px" align="center"><strong>Black Scholes float4 :</strong>  </td>
                                  <td width="345px" align="center"><strong>Black Scholes float :</strong></td></tr>
                              <tr><td align="center"><img alt="float4 bandwith" src="https://img4.hostingpics.net/pics/142741Blackscholesbandwith128.jpg"></td>
                                  <td align="center"><img alt="float4 bandwith" src="https://img4.hostingpics.net/pics/754056Blackscholesbandwith32.jpg"></td></tr></table>  







<p> </p>  

<table ><tr><td width="230px">[[BlackScholes]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Matrix Cusparse]]</td></tr></table>