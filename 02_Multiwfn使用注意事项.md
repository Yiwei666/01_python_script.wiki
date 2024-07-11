注意：Multiwfn相关手册位于 `D:\onedrive\计算化学公社` 目录下  

[Multiwfn_3.7 Software Manual](http://sobereva.com/multiwfn/misc/Multiwfn_3.7.pdf)

[Multiwfn_3.8_dev Software Manual](http://sobereva.com/multiwfn/misc/Multiwfn_3.8_dev.pdf)

# 1. 注意事项   

1. Multiwfn波函数分析没有考虑`K点采样`，因此cp2k计算时推荐采用`gamma点`计算，单胞的尺寸要足够大来避免K点采样的需求。具体参考手册3.8版本的p51页。  


2. 一些波函数分析方法，如`Mayer键级分析、Mulliken键级分析`等，不能够采用含有`弥散函数`（diffuse functions）的基组，否则计算结果不准确。`DZVP-GTH-PBE`不推荐采用，可以采用`MOLOPT-SR-GTH`系列基组。具体参考手册3.8版本的p51页，即带有SR的。     


3. 如果要使用的波函数分析实函数依赖于基函数信息，则不推荐CP2K中设置使用全电子基组，因为与代表核电子基函数相关的重叠积分无法基于均匀网格进行良好评估（见上文）。具体参考手册3.8版本的p51页。   


4. 通常molden文件中没有像wfn或者fch文件那样记录核电荷（nuclear charges），因此依赖于核电荷的波函数分析，如静电势，在采用赝势进行计算时会出现问题。通过在molden文件的开头插入[Nval]小节来确定各元素的价电子能够解决该问题。具体参考手册3.8版本的2.5小节输入文件和波函数类型，p16页。   


5. Multiwfn支持的实空间函数可以参考手册3.8版本的p6。Multiwfn引用信息参考p8。Multiwfn在windows下的使用参考p12。Multiwfn的并行计算参考p13，2.4小节。关于实空间函数的具体定义可以参考2.6小节，p20页。用户自定义的实空间函数可以参考2.7小节，p32。关于图的类型和尺寸设置可以参考2.8小节，p47页。关于周期性体系的波函数分析可以参考2.9小节，p47页。     

6. pdf文件的页数=手册的页数+20   


7. 关于态密度曲线绘制可以参考3.12小节，p125。由于采用OT算法输出的molden文件里只有占据轨道信息，对于原子电荷计算、Mayer键级计算、IRI/IGMH分析等只依赖于占据轨道信息的分析是足够的，但没法用于涉及到空轨道的分析，如电子激发分析、空轨道图形可视化、绘制DOS（涉及费米能级以上区域时）等。相关解决方案可参考[http://sobereva.com/651。](http://sobereva.com/651%E3%80%82)   


8. 使用Multiwfn批量处理任务，可以参考手册5.2和5.3小节，p1017，以及博客http://sobereva.com/612    

9. cp2k中一般常用的基组文件位于 `cp2k-master\data\BASIS_MOLOPT` 文件中。  


10. 双击启动 Multiwfn 软件，或者在cmd命令行窗口输入`multiwfn`同样能够启动。按`Enter`键可以在GUI窗口中选择载入的文件。按`o`可以重载上次使用的文件。


# 2. molden文件

1. 关于cp2k输出molden文件的关键词设置以及molden文件的修改（添加晶格信息和价电子信息），可以参考2.9小节，p49页。相关博客可以参考 `http://sobereva.com/651`

2. 在载入cp2k产生的.molden文件时，注意需要先修改其格式。在原有格式中需要插入效核电荷数和晶格参数，如下。 


```
 [Molden Format]
 [Cell] 
 16.581 16.581 16.581 90 90 90 
 [Nval] 
 Si 4
 P  5
 [Atoms] AU
 Si       1      14      24.236605       3.683180      24.676909
```
推荐修改后的molden文件重命名，参考命名modify-SiTiB410-MOS.molden

💎 赝势简化后的价层电子数参考：https://github.com/Yiwei666/cp2k/blob/master/data/BASIS_MOLOPT
 
3. 注意使用cp2k的OT算法输出的molden文件中没有轨道能级信息（Ene=0），全都为0。需要用对角化方法才行。  

4. cp2k的inp文件设置输出molden文件的关键词

```
The .molden file exported by CP2K can be used as input file of Multiwfn. In order to generate it, you should add the following content in the $DFT section of input file

&PRINT
    &MO_MOLDEN
         NDIGITS 9
         GTO_KIND SPHERICAL
    &END MO_MOLDEN
&END PRINT

After calculation, you will obtain a .molden file in current folder.
```
