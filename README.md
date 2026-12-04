# CXLockScreen

九宫格手势锁学习示例。

## 功能与定位

记录手指经过的九个按钮，用 UIBezierPath 连线，并演示设置和匹配手势的流程。

## 获取与运行

```sh
git clone https://github.com/wcxdell/CXLockScreen.git
cd CXLockScreen
open CXLockScreenDemo.xcodeproj
```

需要 macOS、Xcode 和 iOS UIKit 环境。带演示工程的仓库可选择模拟器运行；真机需要配置自己的签名团队。工程保留历史 SDK 设置，现代 Xcode 可能要求调整部署版本、签名和第三方依赖。仓库未发布可直接承诺兼容的 Swift Package 或 CocoaPods 安装版本。

## 接入示例

```objc
CXLockViewController *screen = [[CXLockViewController alloc] init];
screen.mode = LockModeSet; // 匹配已保存手势时使用 LockModeUnlock
[self.navigationController pushViewController:screen animated:YES];
```
直接使用 CXLockView 时设置 mode 和 delegate。`setPasswordFinished` 表示设置完成，`isPasswordMatch:` 通知匹配结果，包括失败。

## 代码结构

CXLockView 将固定按钮集合与当前选中路径分开管理；CXLockViewController 处理示例导航及结果。接入需同时复制代码和 circle_grey、circle_yellow 图片资源。

## 本轮维护

修正代理方法返回类型；避免任意子视图影响按钮布局；小尺寸下调整按钮大小；增加手势取消清理和空路径保护；删除明文手势日志。

## 使用边界

当前示例仍将路径保存在 NSUserDefaults 的 password 键中，不加密，没有失败次数限制、二次确认或系统级访问控制。仅适合学习，不应作为真实账号、隐私数据或支付功能的安全边界。产品接入应使用系统认证能力，并设计独立凭据存储服务。

UIKit 操作应在主线程执行。本轮按维护要求没有运行测试、构建或运行验证，因此未声明对当前 Xcode/iOS 的兼容性验收结果。

## 贡献与授权

欢迎通过 Issue 提交操作步骤、系统版本、期望与实际表现，通过 Pull Request 提交改进。请保留源文件及第三方组件的原有版权声明。公开仓库不自动授予任意使用授权；对外分发或商用前应确认仓库和依赖的适用许可证。
