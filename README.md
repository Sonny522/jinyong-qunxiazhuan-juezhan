# 金庸群侠传（决战）

借鉴《小朋友齐打交》的纵深走位和组合键出招玩法，在少林寺前操控乔峰、段誉或虚竹，练习连招、单挑切磋，或参加 3 对 3 群雄会战。

![少林寺会战](battle0.png)

下载并解压 [Jinyong-Juezhan.zip](Jinyong-Juezhan.zip)，内含全部源码、素材、脚本与测试。

## Windows 源码运行

安装 Python 3.13（含 Tkinter），在工程根目录执行以下命令。

~~~bat
python -m pip install -r requirements.txt
python src/client.py
~~~

装好依赖后也可以双击 play.bat。局域网主机运行 scripts/host.bat，其他玩家运行 scripts/join.bat。

## 操作

方向键选人，Enter 确认。WASD 走位，J 普攻，K 跳跃，L 格挡，按住 C 回气。按 F1 查看当前角色的武学谱。以乔峰为例，依次按 L、D、J 向右发掌，换成 L、A、J 则向左发掌。

P 暂停，R 重开，Esc 返回。详细出招表及便携版说明见 README.txt。
