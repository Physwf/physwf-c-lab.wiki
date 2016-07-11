## 1.Bump/Normal/Parallax/Displacement mapping

### Bump mapping
* Bump mapping通过干扰normal的幅度，从而达到视觉上的凹凸效果。
* Bump map是一张灰度图，一般用8位通道256阶。白色表示最大幅度凸出，黑色表示最大幅度凹陷，中间灰度表示没有凹凸。
* 通过Bump map得到幅度值，用该值乘以normal和一个控制总体幅度的系数(0-1之间),把结果同normal相加，得到干扰之后的normal，并用这个normal来进行光照计算。

```HLSL
float4 bump       = tex2D(bumpMap,Input.TexCoords);
float amp         = (bump.z - 0.5f) * 0.1;
float4 bumpNormal = Input.Normal * (1 + amp);
```
### Normal mapping
* normal map是像素级别的normal信息，从而可以在像素级别上控制反射效果。
* Normal map可以根据物体表面的高度信息或者high resolution的模型表面来计算得到。Normal map存储的normal可以基于模型空间或者基于texture空间。对于不会形变(deform)的物体来说通常是前者，而对骨骼动画之类的deform物体则是后者。
* 由于光照需要基于同一空间进行计算，所以对texture空间的normal map，需要一个新的空间转换。通常，我们将其他空间的信息变换到texture空间，这样可以避免per pixel的normal变换，节省了大量计算。为了变换到texture空间，我们需要在每个顶点建立space basis，通常用顶点normal，binormal和tangent构建这个basis。

```HLSL
   //Vertex Shader
   //transform to view space
   float3 vPosition   = mul ( Input.Position, matView );
   float3 vNormal     = mul ( Input.Normal, matView );//basis x
   float3 vTangent    = mul ( Input.Tangent, matView );//basis y
   float3 vBinormal   = mul ( Input.Binormal, matView );//basis z
   float3 vLightPosition = mul ( fvLightPosition, matView );
   
   //transform to tangent space
   float3 tView  = {0.0f,0.0f,0.0f};
   tView.x       = dot ( -vPosition, vTangent );
   tView.y       = dot ( -vPosition, vBinormal );
   tView.z       = dot ( -vPosition, vNormal );
   float3 tLight = {0.0f,0.0f,0.0f};
   tLight.x      = dot ( vLightPosition, vTangent );
   tLight.y      = dot ( vLightPosition, vBinormal );
   tLight.z      = dot ( vLightPosition, vNormal );
```
```HLSL
   //Pixel Shader
   float3 vNormal   = tex2D( sNormal, Input.Tex ).xyz * 2 - 1.0f;//bais
   vNormal          = normalize (vNormal);
```
### Parallax mapping

* parallax mapping是通过(per-pixel地)干扰texture coords的一种virtual displacement mapping。
* 干扰量根据材质表面的height map和view vector计算得出:u'= u + tanθu × depth(u,v)。
* 干扰之后的texture coords被用来进行color/normal map取样。

```HLSL
   //vertex shader 与 normal mapping一致
   //Pixel Shader
   float  fDepth = tex2D( sDepthMap, Input.Tex ).r;
   float2 deltaTex = fDepth * Input.ViewDir.xy / Input.ViewDir.z  * 0.1f;
   
   float2 palxTex = Input.Tex - deltaTex;
   float4 cColor = tex2D( sColorMap, palxTex );
   float3 vNormal = normalize( tex2D( sNormalMap, palxTex).xyz * 2 - 1.0f);
```

## 2.Diffuse mapping/Specular mapping