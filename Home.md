# bilibili-live-tools

1.使用说明:
------
    第一种:
         自行按照百度配置python运行环境（要把那个PATH的勾上!）,并安装所需第三方库(pip install -r requirements.txt),最后执行python run.py
    第二种:
         下载release中的exe版本,双击运行
    第三种:
         推荐使用ios pythonsta 工具（http://omz-software.com/pythonista/）
         （yjqiang没收广告费）
         备注：由于yjqiang开发者使用ios pythonista，所以优先适配ios，但是其他平台的适配也会加入 
2.配置文件说明:
------
    用户可修改的文件为user.conf和bilibili.conf
    user.conf:
        其中[platform]参数默认为others,如改为ios_pythonsta，并且在ios系统下使用pythonista工具运行脚本时，会将弹幕打印为彩色的(同时还要开启弹幕输出功能)
        [gift]为自动送到期礼物功能，on/off那里使用 0 和 1 来控制关和开，send_to_room 填入你想要赠送的房间号
        [coin]为银瓜子兑换硬币功能，目前每天能够兑换两个硬币，同样使用 0 1 控制关开
        [auto-gift]的作用是 自动赠送满当前佩戴勋章亲密度，默认不送b坷垃和喵娘
        [doublegain_coin2silver]为硬币兑换银瓜子功能，1=900/1000
        [print_control]为弹幕打印控制，若想打印出监听房间弹幕，将False改为True即可
    bilibili.conf:
        [normal]中可配置项为roomid，此为弹幕服务器监听的房间，默认使用官方的3号音乐台
        其余参数请自行研究，附上一个大佬博客(https://www.hiczp.com/post-145.html)
        [account]中可配置项为username和password，如果第一次登录时输错密码了，可以在此处修改
3.更新说明:
------

3.21:
        
    实物抽奖为实验性功能，只过滤了“测试”关键字，功能默认开启，风险在pull requests中有说明,
    如不想打开本功能，请用记事本编辑OnlineHeart.py文件的最后几行，将“self.draw_lottery()“这行删掉即可

3.22:
        
>   在[Shadow-D](https://github.com/Shadow-D)大佬的指导下，重新写了父类，实现了输入一次账密通用cookie的功能，
    同时加上了获取pc端抽奖结果的功能
    
3.23:

    紧急修复部分账号PC端参与小电视抽奖异常的bug
    修复邮箱登录异常的bug
    过滤重复抽奖，一定程度上避免ban ip
3.24:
>  今天[yjqiang](https://github.com/yjqiang)大佬更新了一大堆的东西,格式更加美观了,还发现了一个bug(有空就修了(flag))(见鬼,大佬们都不睡觉的吗.jpg)
   
>  特别提醒：
        最近b站在检测脚本挂机,请慎重考虑是否继续使用该软件,因使用脚本造成封号黑号的请自行承担后果。


3.25:

    美化输出，设定延迟，加入查询功能，采用一定措施防止被封。
    
3.2x:

    记不住了修的bug太多了。
    然后插播一条重要消息，因为代码进行了比较大的变动，导致打包成exe后无法连接到弹幕服务器(玄学)，所以暂时停止release的发布，请尝试搭建python环境
    
3.28:
    
    加入20倍节奏风暴自动领取功能

3.29:
>  感谢[yjqiang](https://github.com/yjqiang)大佬再次重构
   恢复exe版本的提供

>  实现从user.conf中读取账号密码,并默认记住账号密码

>  增加获取总督开通奖励功能

>  重构printer 修复重连时的报错

3.30:
   
    增加一个防钓鱼措施
4.1:

    活动名称显示，总督奖励领取修复，修改结构
4.2:

    添加自动清空快到期礼物的功能，添加银瓜子兑换硬币功能
    on/off 的配置选项：1代表on,0代表off
4.3:

    摸鱼
4.4:

    调整架构，加入获取验证码的功能
4.5:

    Dawnnnnnn出去吃香辣虾(=・ω・=)
    yjqiang重温了那些年，哭得生活不能自理，也没怎么干活
4.6:

    加入新功能，输入1即可查询参与抽奖的总轮次了~
    云端登录验证码识别，成功率90%左右
    加入勋章显示，加强统计功能，可以支持礼物统计
    又（嗯，是又）调整了架构，分离了utils和statistics

4.7:

    架构调整
    输入help查看控制台指令
    
4.8

    enhance console(控制台错误指令处理bug fixed)

4.9


    架构细微调整，函数收缩
    发现性能瓶颈，理论最高可提升17%速度，而且对cpu占用也会有优化

4.10


    bilibili调整，统一接口

4.11
 

    修复一个reset的古老实现bug
    实现第二天凌晨0时唤醒某task
    增加根据当前佩戴勋章亲密度送礼物功能

4.13


    重实现connect模块，心跳的错误不会影响弹幕主逻辑的执行，会等他完成后正常退出。退出后立刻返回，不需要轮询了。
    可以从控制台修改roomid了，切换逻辑与connect一致，等主程序执行完再退出重连（代号11）

4.14


    一些逻辑的小改动
    分离了函数
    printer加强，加入线程锁
    加入动态控制参数，目前的弹幕开关可以认为是个demo

4.15

 
    引入aiohttp，提高网络请求效率
    逻辑的小调整

4.16


    加快并列的请求，非堵塞弹幕处理基本雏型了
    修复console

4.17


    加了一堆小破玩意儿
    加了1024信息处理
    提示信息改动

