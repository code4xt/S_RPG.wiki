Welcome to the S_RPG wiki!

    这是我的第一个git hub项目，我用这个项目来进行白鹭引擎H5小游戏通用模块的归纳编写。

  现在用H5进行小游戏的制作可以绕过很多问题，而且发布更快，更新更及时，也可以打包成为APK，IPA。实在是进行短周期开发的好帮手。
不过在进行开发之前，我总结了以下模块标准化工作。在实际游戏的编写中可以进行归类，用不着重复开发。

Partition UI and logic model.
* game_exit 退出游戏模块
* game_help 游戏帮助模块
* Loading 加载界面标准化
* login and account 登陆与账户模块标准化
* setting 游戏设置，画质，音效音量调整及开关。
* share 社交分享模块标准化(考虑shareSDK)
* tips  提示模块标准化
***
* error handling  错误异常处理模块（针对网络反馈的处理提示）
* lock screen 长时间无操作，锁屏退出功能标准化（避免别人偷盗账号，此功能可在设置中关闭）
* network communication  通信技术模块标准化
* sound effect 游戏声音，音效模块

现在使用白鹭引擎的EUI进行UI开发已经非常快捷，不过有现成的模版，相信才会有更多人喜欢。