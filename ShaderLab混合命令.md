
//正常（Normal）
Blend SrcAlpha OneMinusSrcAlpha
 
//柔和相加（Soft Addtive）
Blend OneMinusDstAlpha One
 
//正片叠底（Multiply），即相乘
Blend DstColor Zero
 
//两倍相乘（2x Multiply）
Blend DstColor SrcColor
 
//变暗（Darken）
BlendOp Min
Blend One One
 
//变亮（Lighten）
BlendOp Max
Blend One One
 
//滤色（Screen）
Blend OneMinusDstColor One
 
//线性减淡（Linear Dodge）
Blend One One
————————————————
版权声明：本文为CSDN博主「LeeMcXxs」的原创文章，遵循 CC 4.0 BY-SA 版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/LeeXxs/article/details/85112661