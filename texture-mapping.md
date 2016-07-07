## 1.Bump/Parallax/Normal/Displacement mapping

### Bump mapping
* Bump mapping通过干扰normal的幅度，从而达到视觉上的凹凸效果。
* Bump map是一张灰度图，一般用8位通道256阶。白色表示最大幅度凸出，黑色表示最大幅度凹陷，中间灰度表示没有凹凸。
* 通过Bump map得到幅度值，用该值乘以normal和一个控制总体幅度的系数(0-1之间),把结果同normal相加，得到干扰之后的normal，并用这个normal来进行光照计算。

```HLSL
float4 bump       = tex2D(bumpMap,Input.TexCoords);
float amp         = (bump.z - 0.5f) * 0.1;
float4 bumpNormal += Input.Normal * (1 + amp);
```