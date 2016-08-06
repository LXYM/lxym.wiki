
----------NPC 公民----------

/npc create<名字> 创建一个叫 XXX 的NPC (NPC皮肤会根据皮肤站上的名字显示皮肤)

/npc sel <npc 名字> 选定一个NPC(选定NPC之后才能进行删除或者编辑功能)

/npc remove -删除NPC (删除之前请选定NPC)       
 
/npc remove all 删除所有NPC

/npc age 设置NPC年龄(没什么用)         
     
/npc rename 给NPC设置新的名字

/npc vulnerable 切换一个NPC的是否无敌状态（可以打npc  可以碰触npc 是否受伤）

/npc control  提示NPC可以骑和控制(用NPC随意走动) 
/npc mount 控制骑上npc

/NPC help查看帮助

/npc playerlist (-a,r) 设置是否NPC放在玩家TAB列表

/npc text 让NPC对附近的玩家说话 5秒会说一句话 (1.首先输入/npc text  2.输入add 不要带/号 3.话的内容 如:Hi,我是NPC~认识你很高兴 4.输入close 激活语句 不带/      可以添加多种内容)

/npc path [范围] - 设置一个NPC的寻路的范围(如果你输入了/npc path 就会进入编辑NPC寻路系统，左键打一下地面，就会设置第一个寻路点，打第二个就会设置第二个寻路点，右键点地面就会取消上一次的寻路点，设置完成后输入/npc path 退出编辑)

/npc equip 可以给NPC穿装备支持任何能穿的装备(首先输入/npc equip 然后手里拿着装备,右键NPC即可,卸下装备是用手右键点击NPC，就会脱掉所有装备 编辑完成后输入/npc equip 退出编辑)

/npc tp 传送到NPC的身边

/npc tphere  让NPC传送到你的身边

/npc pose 变化/NPC的头部(暂时不清楚)

/npc list NPC列表

/npc moveto 将NPC固定到你站在的位置

/npc respawn 设置一个Npc的死后重生的地点

/npc create 名字 创建一个npc

/npc spawn <NPC名字> 产生一个现有的NPC(如NPC死了,你想让他迅速复活,就输入这个命令)

/npc size 召唤所有NPC

/npc 显示基本的NPC信息

/npc zombiemod  设置一个僵尸类型的PNC

/npc horse  设置一个马类型的NPC

/npc power 设置一个爬行者类型的NPC

/npc ocelot 设置一个豹猫类型的NPC

/npc wolf    设置一个狼类型的NPC

/npc id 将所选NPC的ID发送给发送者

/npc profession/prof  设置一个NPC的职业(暂时不清楚)

/npc tpto [player name/npc id [player name]npc id -传送一个NPC或玩家到另一个NPC或玩家

/npc owner 【name】 设置一个NPC的主人

/npc gravity 切换NPC重力(是普通重力或者渐渐漂浮重力)

/npc look 让NPC的视线跟随着你，一直看着你

/npc targetable 切换野怪是否打NPC

/npc type <物种> 设置NPC的物种

有以下物种:player玩家 Pig猪 Cow牛 Sheep羊 Horse马 Mooshroom哞菇  IronGolem铁傀儡  Snowman雪傀儡   Squid鱿鱼wolf狼  Ocelot猫 Villager村民 Bat蝙蝠  Zombie僵尸 PigZombie僵尸猪人  Skeleton骷髅 Creeper爬行者 Spider蜘蛛 CaveSpider洞穴蜘蛛 Giant巨人  MagmaCube岩浆怪 Silverfish蠹虫 Slime史莱姆 Blaze烈焰人 Wither凋零 Enderman末影人 Witch女巫 ghast恶魂 Chicken鸡   Wither凋零    EnderDragon末影龙

/npc rename 重命名

/npc speak 使用npc进行说话(有时候不太稳定)

/npc leashable 切换可滤去

/npc anchor 更改/保存/NPC的位置

/npc despawn <NPC名字> 取消复活

/npc copy 复制npc

/npc speed <速度值> 改变NPC的行走速度  (0.1~10)

/npc gamemode <模式> 改变NPC的模式 (0-1)

---------- 哨 兵 ----------

[好吧这个教程也包含citizens的 基本上是一条龙..]

列出所有NPC  /npc list

选中一个NPC[代码用上面那个看]  /npc select NPC代码


于是我们用/npc create 名字 来创建一个人形NPC。关于皮肤~  皮肤是随玩家ID而改变的，如有需要可以用skinme的
于是我创建了一个wataro [NPC生成位置就是你的位置]  



因为是刚创建的，所以自动选中了，就无需再select了~

然后嘛，先来两件装备再说~  输入/npc equip 打开装备编辑器

拿好要给他的装备，直接右键就好 [表示同时自己也会穿上orz]
  
PS：如果不想要了，就空手右键 于是会有一堆节♂操掉出来~


Q：NPC呆呆的怎么破..    A：输入/npc look 他就会自动看向旁边的人了~

Q：还不是呆呆的站在那里！   A：baka~ 继续往下看吧


于是我们输入/npc path 来设置一下他的移动诡迹orz  

[baka：出来一串红字怎么破QAQ     A：装备编辑器都还没退出！再输入一次/npc equip ]
  

于是出来一堆英文 ， 关键的大概就是：

左键新增路径点，右键取消路径点

于是我依次点击这几个萤石，他就会巡逻了233

终于到了sentry的部分了orz

好了我们输入 /trait sentry  先激活功能  [没变化就对了，表着急]

然后我们先激活他的打怪功能。

先来学会两条命令：添加敌对目标 /sentry target add 参数添加忽略目标 /sentry ignore add 参数


[baka：参数是神马能吃么？   A：看下面咯~]

下面是全部支持的攻击识别参数，可以自行调配~填到上面的命令里就行了

entity:all	全部实体. (不包括忽略的)

entity:owner	Sentry NPC的所有者

entity:TYPE	任何类型的怪物 [TYPE 写上怪物类型]

entity:monster	全部怪物

entity:player	全部真实玩家

player:Name	特定玩家 [Name 写上名字]

entity:npc	全部NPC

NPC:Name	特定NPC [Name 写上名字]

group:Name	指定权限组名称 [Name 写上名字，你没看错就是ess那个权限组]

team:Name	特定计分板团队 [Name 写上名字]

town:Name	特定城镇的全部成员 [Name 写上名字，Towny插件支持]

nation:Name	特定国家的全部成员 [Name 写上名字，Towny插件支持]

nationenemies:Name	特定国家的敌人 [Name 写上名字，此项不能作为忽略添加]

faction:Name	特定派别的全部成员 [Name 写上名字，Factions插件支持]

factionenemies:Name	特定派别的敌人 [Name 写上名字，Factions插件支持]

warteam:Name	特定队伍的全部成员 [Name 写上名字，War插件支持]

event:PvP	NPC会自动攻击范围内的其他玩家

event:PvE	NPC会自动攻击范围内杀死动物或怪物的其他玩家

event:PvNPC	NPC会自动攻击范围内攻击其他任何NPC的玩家

event:PvSentry	NPC会自动攻击范围内攻击其他SentryNPC的玩家


举个栗子，我要让NPC打其他人 但是不会打一个叫miroto的人 [也可以理解为队友]，于是：添加敌对目标 /sentry target add entity:player
添加忽略目标 /sentry ignore add player:miroto


打野神马的就更简单了~直接entity:monster

[baka：输错了怎么破   A：把命令里的add换成remove 就可以移除参数了~]


补充：
列出敌对参数  /sentry target list

列出忽略参数  /sentry ignore list

清空敌对参数  /sentry target clear

清空忽略参数  /sentry ignore clear

撒花，最麻烦的部分完了~  [到这里各位看官应该已经脑补分阵营和队伍了]



上面有个打招呼的功能，这里说一下： 

（citizens 自带的talk的对话功能，如果不要求发出警告 可以用talk，相对这个简单些）
当玩家走近时可以设置NPC发送警告消息和打招呼的消息， 会告知玩家NPC是否是友好的。（默认关闭）
打开警告需要WARNINGRANGE 的值大于0。（废话）

PS~ WARNINGRANGE的值是叠加在RANGE之上的，
例如RANGE是10，WARNINGRANGE是5的话，玩家在10-15的方块会被警告。

（这样应该好理解些..  WARNINGRANGE就是在RANGE识别范围之外的警告区域，
因为一旦进入了RANGE，NPC就会有所动作了orz）

补充：
信息中可以用<PLAYER>来表示玩家的名字，
例如 Hello,<PLAYER>；在游戏里就会变成 Hello, 我的名字。

也可以用<NPC>来表示NPC的名字~

<baka：怎么删除信息？  A：文本改为       " "（空无一物）就好了>

如下 设置信息：
/sentry warning '警告信息文本'
/sentry greeting '问候信息文本'

暂时告一段落

NPC太渣，怎么设置血和攻击呢？于是 又一个表 _(:з」∠)_
参数
默认值
可控范围
备注
health	20	1-2000000	生命值，MC默认20点。

armor	0	0-2000000	护甲，减少（吸收）所受伤害。 [10点护甲就将会变得非常肉， 这个和装备无关] [PS~举个栗子，钻石剑7点伤害，我设置2，那实际受到只有5点]

strength	1	0-2000000	攻击力~，每次攻击所造成的伤害点数， 与武器和对象无关。 [PS：1点=半格血]

range	10	1-100	范围，这是NPC所能够识别目标的范围。过高容易影响服务器性能。它与射击范围一类的无关。

speed	1.0	0.0-1.5	移动速度~ 使用命令 /npc speed 来设置 [PS：玩家默认速度是1，过高影响服务器性能，官方推荐0.7，适中0.8-0.9]

attackrate	2.0	0.0-30.0	每次射击间隔，对近战武器无效。最高效果为 0.5 (一秒两次).

healrate	0.0	0.0-300.0	自动治疗点数，少于1还勉强可以接受。设置为0关闭。

nightvision	16	0-16	夜视，在黑暗中观察目标的效率。默认值16 就已经意味着他的夜视效率很高了。以此类，越低就越夜盲. 如果玩家偷偷的过去(shift？)，那么会更难被发现。

respawn	10	-1-2000000	死亡自动复活秒数，设置为0会阻碍正常复活，设置为-1则不会复活。 [PS：不知为何我这边默认的是-1，而且也会自动复活，而且感觉不是以秒计算的（更长），欢迎反馈]

warningrange	0	0-50	NPC自动警告/打招呼的范围，不能超越 range 的范围。 设置0禁用。
follow	4	0-32	保镖NPC的跟随距离。

参数有了，怎么用？ 看下面

设置方法：/sentry 参数 值

查看当前值并显示相关帮助：/sentry 参数
显示各方面的详情：/sentry info

举个栗子，设置NPC一次可以打我2格血：/sentry strength 4
附表（是 / 否  =  true / false）
参数
默认值
备注

drops	false		是否掉落身着物品 和 少量经验。

killdrops	true		NPC击杀怪物后，怪物是否掉落物品和经验

invincible	false		开启此项NPC将进入无敌模式（无限血）， 被攻击会回击、同时显示被攻击动画。

retaliate	true		开启此项 NPC会对任何攻击他的实体 进行回击。如果他作为保镖，但是他人主人攻击了他，他仍然会去攻击主人。

criticals	true		控制NPC是否能暴击和躲避（miss），设置为false 代表仅运用普通伤害。

mount	false		骑乘控制。 具体请看mount条目（待译）

targetable	true		设置NPC是否会被周围的怪物生物攻击。

这里的东西一样是通过上面那条命令來设置~举个栗子，设置NPC一次可以掉落：/sentry drops true

战斗职业
使得NPC可以参与PVP、PVE甚至PVNPC（NPC手持的物品决定NPC的职业    （比如剑是远程 弓是近战 <误orz>（这里还给出了另外一种装备方法/sentry equip [item|none]    并不实用故不做介绍_(:з」∠)_（懒），  /npc equip替代即可）

什么！？ 你以为只有近战/远程之分？ 且往下看    （勿吐槽职业名字~）（此处的职业可在配置文件中自定义）
默认手持物品
职业类型
备注

BOW （弓箭）	Archer
（弓箭手）	拥有上古长弓和刽子神箭的第14届鹰眼射手传承人！ 误）拥有能够在五十米外瞄准并射中一只鸡的技术  <官方是真的这么写= =>
REDSTONE_TORCH_ON

（红石火把）	Pyromancer I
（纵火新人）	第27届FFF大赛的入门级选手 挥舞手中的魔法长杖喷射火球（瞎bb中，下同
TORCH 
（火把）	Pyromancer II
（职业纵火）	燃烧吧！ 27届FFF大赛的精英选手 喷射能引燃大地的飓火

BLAZE_ROD
（烈焰棒）	Pyromancer III
（纵火专家）	低调 低调.. 这个在27届FFF大赛上鲜为人知的人物已经掌握了霹雳の神火球  真是极其厉害的

SNOW_BALL 
（雪球）	Ice Magi
（冰雪牧师）	第88届雪人魔法传承人 自称与寒冰为兄弟，能够在25米外投掷雪球并减缓敌人速度

EGG 
（蛋）	Bombardiers
（炸弹人）	来自轰炸第3旅的新兵。 传说中深藏不露的一只巨大的 身着西装的鸡... 误） 大约25的射程

POTION 
（药水）	Witch Doctor
（巫医）	连自己都不敢喝自己配出來的东西 第九届巫医传承者能够配置各种组合的药水。 无论装备的是什么药水 他投掷出的总是随机的，射程约25

PAPER 
（纸）	Stormcaller I
（暴风学徒）	需要将魔法咒语写在卷轴上來记忆的第99届暴风召唤师传承人能够使用某科学的暴风螺栓攻击单一的敌人！

BOOK 
（书）	Stormcaller II
（暴风召唤师）	第99届暴风召唤师传承人中的精英！可以唤起史诗般强大的闪电从天空击杀多个敌人。这闪电的伤害由天气掌控 因此和NPC的攻击力无关。

BOOK_AND_QUILL
（书与笔）	Stormcaller III
（暴风掌控者）	很少有人敢直呼其名的第三强大的暴风召唤师。 他那强大的螺栓能够发出立即杀死任何生物的暴风电极，无论是否接触、无论有多少血或者有什么装备;  特别要小心！

ENDER_PEARL
（末影珍珠）	Warlock I
（初阶术士）	第667届术士传承人中的最低能者。通过灌输他们的终结魔法水晶动能的力量 将目标投抛到天空中！

SKULL_ITEM
（骷髅头颅）	Warlock II
（高阶术士）	中阶的术士，拥有能够施放爆炸凋零魔法的颅骨。

Anything else
（其他物品）	Brawler
（民兵）	所有的军队都需要他们。全能人物！ 无论是栅栏、花甚至是鱼都能被他够胜任地使用。误）
