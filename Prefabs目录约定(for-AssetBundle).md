# 打包AssetBundle


***

[Unity5新的AssetBundle系统使用心得](http://blog.csdn.net/langresser_king/article/details/44208585)
[Unity5的AssetBundle的一点使用心得  ](http://liweizhaolili.blog.163.com/blog/static/162307442015282017852/)

***
这里介绍的是如何决定哪些资源将会被打包成AssetBundle.
会打包成**Assetbundle**的资源会有一个对应**Assetbundle Name**,
Unity根据设置的**Assetbundle Name**，进行打包。
**Assetbundle Name**一般是开发者手动设置，这里我们通过脚本和目录规则自动生成**Assetbundle Name**

原则上只有在Prefabs目录里面的 **.prefab** 会被打包，
我们根据目录结构自动生成AssetBundle Name 如上链接介绍

根据功能划分摆放资源
* Prefabs
  * Charactor
  * Effects
  * Scene
  * UI

打包Assetbundle时一般来只会将 **.prefab** 打包成AssetBundle

如果子目录名为Textures or Materials
则会将**.png .jpg**图片和**.mat**材质打包成assetbundle
目的是share资源，比如ui界面通用的纹理

* Prefabs
  * UI
    * Windows
      * Login
        * test.prefab
        * test.png 
    * Texutres
      * common.png 

_**test.prefab** 打包成**UI/Windows/Login/test.ab**_
_**test.png** **不会**单独打包成**Assetbundle**_
                      _根据引用需要打包到不同的**prefab**，比如上面的**test.prefab**_
                      _假设**test.prefab**引用了**test.png,test.png**的副本就会存在于**test.ab**_

_**common.png** 会单独打包成**Assetbundle**, **UI/Textures/common.ab**_

**共享文件放在共用目录，其他的放在自己的目录，如果共用文件引用数量不多，可以做多个副本**
**只有资源会被打包成**assetbundle**，该资源才会被共享，否者会打包到**Prefabs**作为副本**