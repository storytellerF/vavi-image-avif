[![Release](https://img.shields.io/maven-central/v/io.github.storytellerf/image-avif)](https://central.sonatype.com/artifact/io.github.storytellerf/image-avif)
[![Test CI](https://github.com/storytellerF/vavi-image-avif/actions/workflows/test.yml/badge.svg)](https://github.com/storytellerF/vavi-image-avif/actions/workflows/test.yml)

# vavi-image-avif

通过 JNA 封装 [libavif](https://github.com/AOMediaCodec/libavif)，为 Java ImageIO 提供 AVIF 解码器和编码器。

<img alt="avif logo" src="https://upload.wikimedia.org/wikipedia/commons/4/45/Avif-logo-rgb.svg" width="200"/><sub>© <a href="https://aomedia.org/av1/">AOM</a></sub>

## 安装

1. 使用 Java 17 或更新版本，从 [Maven Central](https://central.sonatype.com/artifact/io.github.storytellerf/image-avif) 添加依赖 `io.github.storytellerf:image-avif`。
2. 安装与 JVM 架构匹配的 libavif 1.0.3 或更新版本。macOS 上可使用 `brew install libavif`。
3. 如果 JNA 无法找到 libavif，设置 JVM 参数 `-Djna.library.path=<原生库所在目录>`。例如，使用 Apple 芯片上默认路径安装的 Homebrew 时，可设置 `-Djna.library.path=/opt/homebrew/lib`。

## 使用

将依赖加入应用的类路径后，ImageIO 会发现 AVIF 读写器。写入时使用 `BufferedImage.TYPE_4BYTE_ABGR`。本插件解码得到的图像已使用该类型。

```java
import java.awt.image.BufferedImage;
import java.io.File;
import java.io.IOException;
import javax.imageio.ImageIO;

class AvifExample {
    public static void main(String[] args) throws IOException {
        BufferedImage image = ImageIO.read(new File("input.avif"));
        if (image == null) {
            throw new IOException("无法解码 input.avif");
        }
        if (!ImageIO.write(image, "AVIF", new File("output.avif"))) {
            throw new IOException("没有可用的 AVIF 编码器");
        }
    }
}
```

## 开发与参考

- [构建、测试和发布](DEVELOPMENT.md)
- [实现基础](https://github.com/AOMediaCodec/libavif/tree/main/android_jni)
