# 第三方组件及源码来源

发行包包含下列未修改的上游组件及其许可证文本。项目自身的发行方式与第三方组件许可证相互独立。各组件权利归其相应权利人所有。

| 组件 | 本发行版本 | 上游源码及发行信息 |
|---|---|---|
| CPython | 3.12.10 | https://www.python.org/downloads/release/python-31210/ |
| rawpy | 0.28.0 | https://pypi.org/project/rawpy/0.28.0/ ，https://github.com/letmaik/rawpy/tree/v0.28.0 |
| LibRaw | 0.22.2 | https://github.com/LibRaw/LibRaw/releases/tag/0.22.2 ，https://www.libraw.org/download |
| NumPy | 2.5.5 | https://pypi.org/project/numpy/2.5.5/ |
| Pillow | 13.0.0 | https://pypi.org/project/Pillow/13.0.0/ |
| tifffile | 2026.11.26 | https://pypi.org/project/tifffile/2026.11.26/ |
| imagecodecs | 2026.11.11 | https://pypi.org/project/imagecodecs/2026.11.11/ |
| ExifTool | 13.68 | https://exiftool.org/ ，https://github.com/exiftool/exiftool |
| PyInstaller | 6.22.3 | https://pypi.org/project/pyinstaller/6.22.3/ ，https://github.com/pyinstaller/pyinstaller |

本发行版选用 LibRaw 的 CDDL 1.0 分发许可，完整的上游 LibRaw 0.22.2 源码归档作为 Release 的独立附件提供，许可全文见 [LICENSE.LibRaw.CDDL.txt](LICENSE.LibRaw.CDDL.txt)。

ExifTool 官方 Windows 发行版中的 Perl 5.32.1 运行时许可文件亦随 EXE 内置。Perl 对应源码见 https://www.cpan.org/src/5.0/perl-5.32.1.tar.gz ，Windows 发行构建见 https://github.com/StrawberryPerl/Perl-Dist-Strawberry 。上游发布页提供对应源码、版本档案和进一步的许可证说明。

如需获得对应第三方组件源码及重新构建所需信息，请通过此仓库 Issues 联系发行者。
