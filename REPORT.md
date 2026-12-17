# 实践课1：Pi Agent 安装与使用

- 姓名：马轩
- GitHub：RoxyMax1173
- 课程版：Pi Agent 1.5.2
- 日期：2026-12

## 1. 本地安装与启动

在 Windows 上安装 Pi 客户端后，进入项目目录启动 Pi。启动界面显示 Pi 1.5.2，并能识别当前项目目录。

![Pi 启动](images/01-start.png)

## 2. 模型配置与会话

使用 DeepSeek 模型配置并完成一次会话。Pi 使用当前模型进行请求，界面底部显示当前模型和思考级别。

![模型配置与会话](images/02-session.png)

## 3. 模型与思考级别切换

使用命令行参数切换模型和思考级别，验证当前配置能够正常返回内容：

```text
--provider deepseek --model deepseek-flash:high
```

![模型切换](images/07-thinking.png)

底部状态栏显示当前模型和 `high` 思考级别。

## 4. @ 引用代码文件

在项目目录创建 `hello.py`，使用 `@hello.py` 引用文件并要求 Pi 解释，不修改文件。

![引用代码文件](images/04-at-file.png)

实际返回：`add(a, b)` 返回两个参数之和，`print(add(2, 3))` 输出 `5`。

## 5. 图片输入

使用 `@red-circle.png` 引用图片，选择支持图片输入的 `deepseek-flash` 模型，要求模型描述图片颜色和形状。

![图片输入](images/05-image.png)

实际返回：白色背景中央有一个纯红色的实心圆形。

## 6. 安装并使用 Pi Package

在项目目录安装 `npm:pi-web-access`，并使用项目级配置加载该 Package。`pi list --approve` 显示已安装的包及其本地路径。

![Pi Package](images/06-plugin.png)

## 7. 小结

完成了 Pi 客户端启动、DeepSeek 模型配置、会话、模型/思考级别切换、@ 文件引用、图片输入和 Pi Package 加载。通过本次实验理解了 Pi 的模型配置、资源加载和扩展机制。
