# 2026-12-09 · 小学单位换算数位表

用 TikZ 绘制的小学单位换算数位表，A4 纵向单页，黑白线框，中文使用 **Noto Serif CJK SC**。

![成品预览](preview_final.png)

## 文件

| 文件 | 说明 |
| --- | --- |
| [小学单位换算数位表.pdf](小学单位换算数位表.pdf) | A4 纵向成品 PDF，字体已嵌入 |
| unit_conversion_place_value_table.tex | TikZ 源码 |
| preview_final.png | 最终预览图 |
| fonts/ | Noto Serif CJK SC Regular / SemiBold 字体及 OFL 许可 |

## 内容

- **十进制**（进率 10，每级 1 格）：元/角/分、米/分米/厘米、分米/厘米/毫米
- **百进制**（进率 100，每级 2 格）：平方米/平方分米/平方厘米、平方分米/平方厘米/平方毫米
- **土地面积序列**：平方千米/公顷/平方米，标注进率 100、10000；公顷到平方米按特殊进率 10000 占 4 格
- **千进制**（进率 1000，每级 3 格）：吨/千克/克、千米/米/毫米、立方米/立方分米/立方厘米/立方毫米、升/毫升

版面规则：上排单位由大到小排列，高级单位后点小数点；下排高级单位画长横线，低级单位按进率占方格，方格数等于该级小数位数。吨行示例按“一格一数字”填 **79 / 3 7 2 / 5 6 4**，其余方格留空。时、分、秒不属十进制小数位体系，未纳入。

## 编译

字体已放在 fonts/，源码使用相对路径引用，请保持目录结构。使用 XeLaTeX：

~~~bash
xelatex unit_conversion_place_value_table.tex
xelatex unit_conversion_place_value_table.tex
~~~

或使用 Tectonic：

~~~bash
tectonic unit_conversion_place_value_table.tex
~~~

## 字体许可

fonts/ 中的 Noto Serif CJK SC 字体采用 SIL Open Font License 1.1，许可全文见 [fonts/OFL.txt](fonts/OFL.txt)。
