主要的核心代码在 [ImageHandler][]

步骤如下:
1. 根据 channel 入参创建 Bitmap
1. 在bitmap上根据选项修改bitmap
1. 将结果编码为jpeg或png返回

[ImageHandler]: https://github.com/fluttercandies/flutter_image_editor/blob/main/image_editor_common/android/src/main/kotlin/com/fluttercandies/image_editor/core/ImageHandler.kt