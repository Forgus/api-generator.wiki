## 配置项
插件默认保存分类为api_generator，可以在配置项中修改默认分类，
Preferences → Other Settings → Api Generator Setting → YApi Setting → Default save category，如图所示：
![](images/default_category_config.png)
如果勾选了选项“Classify API automatically”，则插件会自动从类注释里抽取分类名，自动创建并保存。效果如下：
![](images/auto_category.png)
![](images/category_name.png)
![](images/category_name_2.png)
备注：每个项目只需配置一次，插件会自动持久化配置项，下次打开无需再次配置。