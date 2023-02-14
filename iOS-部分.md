iOS部分的核心代码集中在 [EditorUIImageHandler][]

主要步骤如下
1. 先根据channel的入参创建 UIImage
1. 然后将UIImage画入CGContext中
1. 最后，根据传入的选项来处理图片
1. 编码为结果传出

[EditorUIImageHandler]: https://github.com/fluttercandies/flutter_image_editor/blob/main/image_editor_common/ios/Classes/EditorUIImageHandler.m