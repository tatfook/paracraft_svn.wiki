- Create folder **BuildParacraftFullPkg**
- CD **BuildParacraftFullPkg** and Clone https://github.com/tatfook/paracraft_svn
```
git clone https://github.com/tatfook/paracraft_svn .
```
- Download paracraft_full.zip（免安装板） from https://www.paracraft.cn/download
![image](https://user-images.githubusercontent.com/5885941/105260679-31621e00-5bc9-11eb-9295-741c8e2f885f.png)
- Unzip paracraft_full.zip and run ParaCraft.exe, update to latest version
- Click Offline and create a world which name is: test

![image](https://user-images.githubusercontent.com/5885941/105267306-6459e100-5bcc-11eb-855f-f747767f935e.png)
![image](https://user-images.githubusercontent.com/5885941/105268056-94a17f80-5bcc-11eb-9846-62d2f18855a8.png)
![image](https://user-images.githubusercontent.com/5885941/105268139-a125d800-5bcc-11eb-9490-38e4cbc33236.png)
![image](https://user-images.githubusercontent.com/5885941/105268213-bef33d00-5bcc-11eb-8ae2-52ec2decd2e5.png)

- Close paracraft
- Delete all *.pkg

![image](https://user-images.githubusercontent.com/5885941/105268380-14c7e500-5bcd-11eb-805f-8284aef13bd4.png)

- Copy **paracraft_full** to **BuildParacraftFullPkg**
- Create file BuildParacraftFullPkg/bin/RunCI.bat, the content is:
```
@echo off
start %CD%/../ParaEngineClient.exe mc="true" world="worlds/DesignHouse/test" open_ci="true"
```
- Run RunCI.bat and click "编译main_full.pkg", wait a moment

![image](https://user-images.githubusercontent.com/5885941/105269435-e21eec00-5bce-11eb-92a6-e1a7787c7845.png)
![image](https://user-images.githubusercontent.com/5885941/105269721-76894e80-5bcf-11eb-8bbe-91b79fd44ff8.png)
![image](https://user-images.githubusercontent.com/5885941/105269741-7f7a2000-5bcf-11eb-93b8-eb0a9dccef83.png)
![image](https://user-images.githubusercontent.com/5885941/105269762-89038800-5bcf-11eb-9443-aea763580cba.png)

- Change main_complete.pkg to main_full.pkg