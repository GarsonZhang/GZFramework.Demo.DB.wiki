# 说明，采用SQLServer2008数据库+SQL Source Control

1. 安装SQLServer(跳过)
2. 安装SQL Source Control(跳过) 推荐版本>5.6
3. 从github下载数据库版本到本地<br/>
   ` $ git clone https://github.com/GarsonZhang/GZFramework.Demo.DB.git `
4. 创建数据库` test_System `
5. 设置` test_System `数据库的`Link SQL Source LINKS`
   * 右键`test_System`数据库选择`Link database to source control`
   * 选择`Link to my source control system` 然后点击Next按钮
   * 选择`Git`然后点击Next按钮
   * 选择文件夹，第3步下载到本地的文件夹` [GZFramework.Demo.DB]/GZFrameworkDemo.System ` 然后点击Link按钮
6. 完成第5步以后，右键`test_System`数据库，选择Get latest changes from source control
   * 弹出窗体中全选，然后点击Apply changes按钮
7. 重复4-6步骤，添加并还原test_Business数据库
8. 初始化一个系统账号：
   * 运行`test_System`数据库中的存储过程`_DataInitialization`初始化一个管理员账号：admin  密码：888888

8. 更新数据库
   * 更新git仓库版本 ~$ git pull~
   * 按照第6步选择要更新的数据库


