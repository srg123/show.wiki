THREE.PMREMGenerator

为了避免立方体贴图接缝，我在每个脸周围创建一个额外的像素。这样，当立方体贴图进行采样，由应用程序后（小心一点，被采样的纹理的中心），额外的1缘像素确保没有接缝的文物现状。这完美的作品cubeuv格式以及在6面可以安排在任何方式。在片段着色器的主要功能开始代码对于一个给定的分辨率做这项工作。运行示例目录中scene_pmrem_test.html看到采样的这类生成的立方体中

参数分别为： 
资源纹理 sourceTexture 
分辨率   resolution 
级别  samplesPerLevel


目标渲染器
WebGL的
的V-Ray
通用（WebGL和V-Ray）


MeshStandardMaterial

基于物理的标准材料，使用金属粗糙度工作流程。

基于物理的渲染（PBR）最近成为许多3D应用程序（如 Unity， Unreal和 3D Studio Max）的标准。

这种方法与旧方法的不同之处在于，使用物理上正确的模型而不是使用近似方式来与光线与表面相互作用的方式。这个想法是，而不是调整材料在特定的照明下看起来不错，可以创建一个材料，在所有的照明场景下“正确”反应。

实际上，这比MeshLambertMaterial 或者更精确和逼真的结果MeshPhongMaterial，代价是计算量更大。使用Phong着色模型， 

以与MeshPhongMaterial相同的方式计算着色。这将计算每个像素的着色（例如，在片段着色器，AKA像素着色器中），这会以比MeshLambertMaterial所使用的Gouraud模型更精确的结果为 代价，但要牺牲某些性能。 请注意，为了获得最佳效果，您应该在使用此材质时始终指定环境贴图。 有关PBR概念的非技术性介绍以及如何设置PBR材料，请查阅mar猴人员的这些文章


