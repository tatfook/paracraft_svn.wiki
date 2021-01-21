## First building steps
- Create folder **BuildParacraftFullPkg**
- CD **BuildParacraftFullPkg** and Clone https://github.com/tatfook/paracraft_svn
```
git clone https://github.com/tatfook/paracraft_svn .
```
- Download paracraft_full.zip（免安装板） from https://www.paracraft.cn/download
![image](https://user-images.githubusercontent.com/5885941/105260679-31621e00-5bc9-11eb-9295-741c8e2f885f.png)
- Unzip paracraft_full.zip and run ParaCraft.exe, update to latest version

![image](https://user-images.githubusercontent.com/5885941/105269985-f2839680-5bcf-11eb-908c-15693e60a8eb.png)
- Run Paracraft.exe

![image](https://user-images.githubusercontent.com/5885941/105270204-5a39e180-5bd0-11eb-810a-38dd37e4a444.png)

- Click Offline and create a world which name is: **test**

![image](https://user-images.githubusercontent.com/5885941/105270255-70e03880-5bd0-11eb-8789-cf9f1d202325.png)
![image](https://user-images.githubusercontent.com/5885941/105270277-7a69a080-5bd0-11eb-975e-9361757b8701.png)
![image](https://user-images.githubusercontent.com/5885941/105270304-85bccc00-5bd0-11eb-8ddd-a3481e852b94.png)
![image](https://user-images.githubusercontent.com/5885941/105270362-99683280-5bd0-11eb-825d-30978d685dd7.png)

- Close paracraft
- Delete all *.pkg

![image](https://user-images.githubusercontent.com/5885941/105268380-14c7e500-5bcd-11eb-805f-8284aef13bd4.png)

- Copy **paracraft_full/**** to **BuildParacraftFullPkg/****

![image](https://user-images.githubusercontent.com/5885941/105270949-9883d080-5bd1-11eb-8c2d-3fac2684d755.png)

- Create file **BuildParacraftFullPkg/bin/RunCI.bat**, the content is:
```
@echo off
start %CD%/../ParaEngineClient.exe mc="true" world="worlds/DesignHouse/test" open_ci="true"
```
- Run RunCI.bat and click "编译main_full.pkg", wait a moment

![image](https://user-images.githubusercontent.com/5885941/105269435-e21eec00-5bce-11eb-92a6-e1a7787c7845.png)
![image](https://user-images.githubusercontent.com/5885941/105269721-76894e80-5bcf-11eb-8bbe-91b79fd44ff8.png)
![image](https://user-images.githubusercontent.com/5885941/105269741-7f7a2000-5bcf-11eb-93b8-eb0a9dccef83.png)
![image](https://user-images.githubusercontent.com/5885941/105269762-89038800-5bcf-11eb-9443-aea763580cba.png)

- Change the name of main_complete.pkg to main_full.pkg

![image](https://user-images.githubusercontent.com/5885941/105271271-2bbd0600-5bd2-11eb-9cd9-0b7a37c8a1d1.png)

## Build main_full.pkg again if paracraft_svn source is updated
- CD **BuildParacraftFullPkg** and git pull
```
git pull
```
- Run RunCI.bat