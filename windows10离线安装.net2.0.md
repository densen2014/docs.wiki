解决windows10下无法安装.net framework 3.5，错误代码0x800F081F

1、下载 NET Framework 3.5的安装包netfx3.cab:

<http://download.windowsupdate.com/d/msdownload/update/software/updt/2015/11/microsoft-windows-netfx3-ondemand-package_421a25bf409692045d1cbfab0d99f8def8d95d3f.cab>

或者

<https://file2.app1.es/POS/netfx3.cab>

将下载的文件复制到复制到 C:\Windows 文件夹 后请在“命令提示符（管理员）”中执行下面的命令：

> dism /online /Enable-Feature /FeatureName:NetFx3 /Source:"%windir%"  /LimitAccess

- 备用 或者 加载Windows 10的安装ISO文件到D盘，执行如下操作：

> dism  /online  /enable-feature  /featurename:NetFX3  /All  /Source:D:\sources\sxs  /LimitAccess 
 
![image](https://user-images.githubusercontent.com/8428709/162348036-d7bb2fb1-5278-460a-9cd4-b0f49c9b41b2.png)

2、勾选
 
![image](https://user-images.githubusercontent.com/8428709/162348055-d1e6d58c-5065-4b48-a04d-a951f5e660dd.png)


即可完成安装
