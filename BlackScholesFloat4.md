This sample do exactly the same computations than the [[BlackScholes]] but it uses float4 instead of float.
The only difference is that a thread now works on 4 options at the same time. The usage of float4 reduces the compute time because memory operations are performed by 128 bits (wide load) that have a better bandwidth than 32 bits loads/store. At the same time, it introduces Instruction Level Parallelism (ILP), which hide latency of some arithmetic operations, such as divisions.  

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

You'll need just some minor changes to use float4 instead of float. Now where you use a float array you'll need to compute the x, y ,z ,w attribute of each element like the following example.  

**Before** 
```C#
  float K = 1.0f / (1.0f + 0.2316419f * fabsf(f));
```

**After**
```C#
  float4 K;
  K.x =  __fdividef(1.0F, 1.0f + 0.2316419f * fabsf(f.x));
  K.y =  __fdividef(1.0F, 1.0f + 0.2316419f * fabsf(f.y));
  K.z =  __fdividef(1.0F, 1.0f + 0.2316419f * fabsf(f.z));
  K.w = __fdividef(1.0F, 1.0f + 0.2316419f * fabsf(f.w));
```

<p> </p>  

<table ><tr><td width="230px">[[BlackScholes]]</td><td width="230px" align="center">[[Home]]</td><td width="230px" align="right">[[Matrix Cusparse]]</td></tr></table>