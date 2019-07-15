# 实现文档

1. 欢迎页面：

   ![](C:\Users\Administrator\Desktop\web开发作业\实现文档\欢迎页面.png)

   1. 首先大体布局是套用了模板：

      [下载网站]: https://startbootstrap.com/themes/stylish-portfolio/
   
   2. web\img下的图片来源：

      + [百年南开网站]: http://100.nankai.edu.cn/
   
      + ps制作
   
      + 网上搜寻
   
   3. 导航栏的设计：判断登录状态对应不同的显示
   
      ![](C:\Users\Administrator\Desktop\web开发作业\实现文档\导航栏1.png)
   
      ![](C:\Users\Administrator\Desktop\web开发作业\实现文档\导航栏2.png)
   
      
   
   4. 从网上下载一些插件：
   
      ![](C:\Users\Administrator\Desktop\web开发作业\实现文档\倒计时.png)
   
      包括：倒计时插件，生日蛋糕的动态插件
   
      为了能够正确使用，修改了对应的.css .js .scss的文件和模板布局
   
   5. 南开祝福留言功能：
   
      1. ![](C:\Users\Administrator\Desktop\web开发作业\实现文档\祝福留言功能.png)
   
         板式借鉴了百年南开官网的样式
   
         评论的逻辑是：必须要登录才能进行评论，并且展示最新评论的5条留言
      
         数据库
      
         ```sql
         DROP TABLE IF EXISTS `feeds`; 
         CREATE TABLE `feeds` ( 
         `id` int(11) NOT NULL AUTO_INCREMENT, 
         `user_id` int(11) NOT NULL COMMENT '用户id', 
         `content` varchar(255) NOT NULL COMMENT '内容', 
         `created_at` int(11) NOT NULL COMMENT '创建时间', 
         PRIMARY KEY (`id`) 
         ) ENGINE=MyISAM AUTO_INCREMENT=24 DEFAULT CHARSET=utf8 COMMENT='聊天信息表'; 
         ```
         sitecontroller里添加留言添加actionAddFeed  
         对应的models中FeedForm  
         views中就在首页展示，布局写在index中  
      
      2. 后台添加了留言管理功能：  
      这部分的管理功能因为只需要正常的增删改查，逻辑简单，所以只需要借助gii生成对应的MVC部分，增加左侧导航栏的导航按钮即可。  
      ![](C:\Users\Administrator\Desktop\web开发作业\实现文档\后台留言管理.png)
      
      
      
      
      