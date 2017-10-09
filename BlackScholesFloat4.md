This sample do exactly the same computations than the [[BlackScholes]] but it uses float4 instead of float.
The only difference is that a thread now works on 4 options at the same time. The usage of float4 reduces the compute time because memory operations are performed by 128 bits (wide load) that have a better bandwidth than 32 bits loads/store. At the same time, it introduces Instruction Level Parallelism (ILP), which improve performance especially on architectures such as Kepler where number of compute units (6) is larger than number of instruction dispatch units (4).  

**Black Scholes float4 :**  
![float4](https://github.com/altimesh/hybridizer-basic-samples/blob/master/HybridizerBasicSamples/4.Finance/BlackScholesFloat4/BlackScholesFloat4/wide_loads.png "float4 size128") 
 
**Blach Scholes float :**  
![float](https://github.com/altimesh/hybridizer-basic-samples/blob/master/HybridizerBasicSamples/4.Finance/BlackScholesFloat4/BlackScholesFloat4/32bits_loads.png "float size32")  

You'll need just some minor changes to use float4 instead of float. For every arithmetic operation, we just repeat it for the four (x,y,z,w) vector components:  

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