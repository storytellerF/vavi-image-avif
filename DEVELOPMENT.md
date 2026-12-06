# 开发指南

## 构建与测试

安装 JDK 17 和 [libavif](README.md#安装)，然后在仓库根目录运行 Gradle Wrapper。Linux CI 使用 `libavif-dev` 软件包提供原生库。

```sh
./gradlew build
./gradlew test
```

在 Windows 上使用 `.\gradlew.bat` 调用相同任务。构建会运行测试，单独执行 `test` 后可在 `build/reports/tests/test/index.html` 查看测试报告。

测试任务在 Apple 芯片 macOS、Intel macOS 和 x86-64 Linux 上分别使用 `/opt/homebrew/lib`、`/usr/local/lib` 和 `/usr/lib/x86_64-linux-gnu` 作为 JNA 原生库搜索路径。在其他平台上，可向 Gradle 传入 `-Djna.library.path=<原生库所在目录>`，测试任务会将该属性传给测试 JVM。

## 发布

[发布工作流](.github/workflows/release.yml)在 GitHub Release 发布时触发。对于使用 `v` 开头标签的 Release，工作流去掉标签的 `v` 前缀，以剩余部分作为版本号，签名并发布到 Maven Central（Sonatype Central Portal）。

发布需要 GitHub Actions Secrets `CENTRAL_USERNAME`、`CENTRAL_PASSWORD`、`GPG_PRIVATE_KEY` 和 `GPG_PASSPHRASE`。
