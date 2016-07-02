# V1.0
* 修改手机测试方法封装类，基类改为MobileAdapter，该类用于封装不同手机平台的基本操作
* 手机平台的封装将扩展MobileAdapter类，例如IosAdapter、AndroidAdapter，由这些子类实现具体的操作
* 简化配置方式，只按照平台和设备类型进行分类，平台包括ios、android和dummy^*，设备类型为模拟器和真机，不针对不同的平台版本再进行划分
* 增加dummy平台类型，选择dummy类型时将直接使用MobileAdapter的方法定义，使用dummy平台可以不需要连接Appium服务，但依然可以执行所需的测试，便于测试人员调试测试代码