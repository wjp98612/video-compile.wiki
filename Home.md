**一：FFmpeg基本组成**

   * AVFormat: 包括封装和解封装,MP4、FLV、KV、TS等文件格式, 网络协议: MMS、HTTP、HTTPS、HLS(M3U8)、RTMP、RTP、TCP、UDP，包括本地的file协议
   * AVCodec: 编解码格式（编码、解码）
   * AVFilter: 音频、视频、字幕等滤镜处理框架 : 分为三种滤镜,音频、视频、多媒体滤镜
   * FFmpeg视频图像转换计算模块swscale
   * FFmpeg音频转换计算模块swresample

**二：FFmepeg常用工具**

   * ffmpeg常用命令: 主要用于音视频的编解码
   * ffprobe: 主要用于音视频的内容分析
   * ffplay: 主要用于音视频播放、可视化分析 A MP4文件由许多个Box和FullBox组成。其中每个Box由Header和Data两个部分组成。在MP4文件中描述的moov和mdat存放的位置。 有些时候moov在mdat的前后，如果希望Mp4文件能够快速打开时，需要将moov放在mdat前面。如果放在后面，则需要将mp4完全下载才能播放

**三 FFmpeg转码**

   * 1、编码器预设参数设置 preset A：ultrafast: 最快的编码方式 B：superfast: 超级快的编码方式 C: veryfast: 非常快速的编码方式 D: faster: 稍微快速的编码方式 
   * 2、两个I帧之间形成的一组图片成为GOP

**四：FFmpeg流媒体**

   * 1、Wireshark抓包分析
   * 2、FFmpeg推多路流，早期的FFmpeg在转码之后输出直播流并不支持编码一次输出多路直播流，需要管道方式进行输出。 新版的FFmpeg中已经支持tee文件封装及协议输出,可以使用tee多路流输出。
   * PTS:显示的时间戳。DTS:解码的时间戳
   * I帧（帧内编码帧）:去掉空间维度的冗余信息，解压成一张单独的画面
   * P帧（前向预测编码帧）: 去掉时间维度的冗余信息
   * B帧（双向预测编码帧）: 去掉时间维度的冗余信息。其中P、B都是参考I、P帧完成画面
   * YUV:视频帧的裸数据,PCM音频的裸数据 为了减少文件大小节省大量空间，多使用B帧。其中I帧压缩率为7，P(20),B(50);

**五：OpenGL**

   * 1、SurfaceView和GLSurfaceView： a: GLSurfaceView可以做到让Camera的数据和显示分离，能够在此基础上做一些美颜、滤镜等功能。
   * 2、顶点着色器和片元着色器 a: VerTex Shader(顶点)用来绘制图形的形状 b: Fragment Shader(片元),绘制的图形的颜色和纹理 c: Program，用来绘制一个或多个的 shader
   * 3、离屏渲染(FBO) a: 帧缓冲对象，FBO可以让我们的渲染不渲染到屏幕上，可以渲染到离屏buffer
   * 4、YUV转换RGB a: yuv通过对应的转换矩阵完成的转换.

**六: YUV（y透明度 uv色度）**

   * 1、yuv存储格式 a: 平面格式：先连续存储所有元素点的Y分量，然后U之后V b: 打包模式：Y、U、V连续交替存储。
   * 2、采样格式： a: YUV 4:4:4 b: YUV 4:2:2 c: YUV 4:2:0

**七: 音频格式**

   * 1、无损格式，例如WAV，FLAC，APE，ALAC，WavPack(WV)
   * 2、有损格式，例如MP3，AAC，Ogg Vorbis，Opus

**八: 相机水印**

   * 1、顶点着色器： a: vCameraTexCoord = (mCameraMatrix * aCameraTexCoord).xy; b: vWatermarkTexCoord = (mWatermarkMatrix * aWatermarkTexCoord).xy;
   * 2、片元着色器： a: fragColor = vec4(r, g, b, 1.0);(相机和水印两个纹理的叠加)
   * 3、OpenGl初始化: a: 加载着色器 b: 返回textureId C: CameraTexture中的id返回给Java层，实现Camera预览
   * 4、draw绘制

**九: OpenCV/OpenGL（Computer Vision和Computer Graphics；前者采集到的视觉图像获取信息；后者绘制视觉图像）**

   * 1: OpenGL定义以一个跨编程语言跨平台的应用程序接口的规格。
   * 2: OpenCL类似于另外两个工业标准OpenGL和OpenAL(跨平台音效API),这两个标准用于三维图形和计算机音频。OpenCL扩充了GPU图形生成之外的能力。
   * 3: OpenCV跨平台的计算器视觉库(主要操作的是图像)图像处理、计算器视觉以及模式识别。

**十: OpenGl+OpenCV实现人脸识别且贴纸--人脸检测**

   * 1、常用算法: Dilb、OpenCV、OpenFace、MTCNN 2、OpenCV人脸检测原理 基于Haar特征的cascade分类器
   * 3、官网下载源码包，so库和inlcude放入指定文件夹，配置cmake编译
   * 4、FaceTrack.cpp中seeta::FacialLandmark points[5] 0:左眼 1:右眼 2:鼻头 3:嘴巴左 4:嘴巴右
   * 5、指定人脸的宽高坐标位置
   * 6、根据人脸位置，把贴纸显示在指定位置