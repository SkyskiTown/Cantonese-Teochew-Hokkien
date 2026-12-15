# 跨方言记音校正与逐字对照规则

2026-12-15。根据用户要求：每个用于论证的例字均须提供广州、澄海、汕头、潮州、厦门、泉州、漳州七地对照；同一汉字的义项、文白读、训读分别处理。地名、原始听感或仅属某地的词不强行套入无关语境；但涉及汉字仍可列其各地字音，不能证明整词的实际读法。

## 声母跨方案

下表为方案基本音值，不等于各地所有实际发音。

| IPA | 粤拼 | 潮拼 | 泉漳白话字 POJ（常见） |
| --- | --- | --- | --- |
| p / pʰ / b | b / p / 无对应 | b / p / bh | p / ph / b |
| t / tʰ | d / t | d / t | t / th |
| k / kʰ / ɡ | g / k / 无对应 | g / k / gh | k / kh / g |
| ts / tsʰ | z / c | z / c | ch / chh（台罗 ts / tsh） |
| dz | 无对应 | r | j |
| j | j | 一般作为韵头 i | 一般作为韵头 i |
| ŋ | ng | ng | ng |

漳州 POJ j 与潮拼 r 的基本音值同属 [d͡z]；音典实际记录“人”：澄海 dziŋ2、汕头 dʑiŋ5、潮州 dziŋ5、厦门 lin2、泉州 lin2、漳州 dzin2、广州 jɐn2。汕头 [dʑ] 为原表的实际转写，不抹掉腭化差异。dz 与 d͡z 的连写可表示同一类塞擦音，不能因字母不同认为是两种声母。浊塞音也可能有鼻冠音，按原调查保留。

## 韵母及调号的跨方案

| 音值或音类 | 粤拼 | 潮拼 / 教程 | 白话字 |
| --- | --- | --- | --- |
| [ɐi] / [aːi] | ai / aai | 不直接套写 | 不直接套写 |
| [ɐu] / [aːu] | au / aau | ao（1960方案）/ au（教程）通常 [au] | au |
| [eŋ] / [ɛːŋ] | ing / eng | ing 通常 [iŋ]，êng（教程 eng）为 [eŋ] 类 | 韵母随地方音变化 |
| [ek̚] / [ɛːk̚] | ik / ek | 不得将拼写相同的 ik 直接认成同音 | 同左 |
| 鼻化 ia | 无直接对应 | ian / iaⁿ | iaⁿ |
| 鼻音韵尾 [ŋ] | ng | ng | ng |
| 前鼻音 [n] | n | 部分扩展方案 nd，不能误解为鼻化 n | n |
| [p̚] / [t̚] / [k̚] | p / t / k | 传统 b / d（扩展）/ g，教程 p / t / k | p / t / k |
| 喉塞尾 [ʔ] | 无对应的独立韵尾 | h | h |

原调查资料对元音音值、鼻化范围、舌位有不同记法（如 [iã] 与 [ĩã]），保留原音标，不强改为假定的统一音值。比较时区分宽式音标及具体地方音。调类编号不是调值：音典的每份表有自己的数字和附记（如 7a、-、=）。经核对广州、泉州、漳州原始输入表的表头，`=` 表示文读，`-` 表示白读；已在每字的校订表中显式展开。其他来源的符号须查各自定义，不自动换算成粤拼1–6、潮拼1–8或白话字调号。广州“正音”仍须查正音书籍，不用《广州话音档》取代推荐音。未收字不代表当地无该字，也不得从相邻方言推填。

## 每字强制标注

不仅在通用方案表中说明，凡具体字音出现相同音段不同表记，都须在该字的行内说明：例如“人”粤拼 jan4 的 j 是 IPA [j]（类似英语 y），并非 IPA 元音 [y]；潮拼 ring5 与漳州 POJ jîn 的 r/j 对应 [d͡z] 类声母，汕头原表 [dʑ] 的腭化差别保留。其他如粤拼/潮拼 g 与 POJ k 对应 [k]、潮拼 gh 与 POJ g 对应 [ɡ] 类、潮拼 z 与 POJ ch 对应 [ts] 类，入声 b/g 对应 POJ p/k 等，按各字实际记录分别说明。音值真实不同不写成纯表记差异。

每一读音独立标注文、白、训、俗、变调或来源未标；同一字同音兼具文白用途也须保留。不同资料的标签有冲突时并列，不强制归为同类。不得仅凭一个字有两个音或音值相似便判定文白。最新逐字证据见[全部研究例字的文白层次与记音校正](reading-layers.md)。

## 引用资料

- [香港语言学学会粤拼方案](https://jyutping.org/jyutping/)。
- [潮语拼音方案〔澄海音〕](https://kahaani.github.io/gatian/appendix1/tenghai.html)。
- [潮汕方言白话字辞典·拼音方案简表](https://pujdict.sourceforge.io/doc/pinyin.html)（含潮拼 r、白话字 j、IPA dz 对照）。
- [泉州话罗马字（白话字）](https://limkianhui.wordpress.com/2007/04/19/tstsss/)（漳州 j 对应 dz）。
- [漢字音典 MCPDict](https://github.com/osfans/MCPDict)；[字表来源及地点元数据](https://github.com/osfans/MCPDict/blob/master/tools/info.geojson)。本仓库摘录所涉及汉字的字音事实及简短义项标签，不转载完整字表。字表为数字化整理的调查资料，不声称已逐页核验原始书籍。

- 广州（音档）：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E5%BB%A3%E5%B7%9E.tsv)；blob SHA `39e7436cdce05c97b9730d26cbb1b72b9ccb06c7`。《广州话音档》；整理者 syami
- 澄海：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E6%BE%84%E6%B5%B7.tsv)；blob SHA `815198510841e6333132886d462a7a0a3719e1e8`。《广东省澄海方言同音字汇》；整理者 syami
- 汕头：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E6%B1%95%E9%A0%AD.tsv)；blob SHA `2ec68ca91b41d06e214e0d90945862c54281221b`。母语者制表；参考潮州音字典网站；录入 Kiattan
- 潮州（音典）：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E6%BD%AE%E5%B7%9E.tsv)；blob SHA `2aa503364102f317147cc9099cf86b304d746201`。参考潮州音字典网站；录入 Kiattan；音典地点仅标广东/潮州，不据此冒称每条均为特定府城街道实测
- 厦门：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E5%8E%A6%E9%96%80.tsv)；blob SHA `0844fe32140cb7e62566b9a966616f0c039c8f8e`。《厦门方言同音字汇》；参考《厦门话音档》；录入 前锋、syami
- 泉州：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E6%B3%89%E5%B7%9E.tsv)；blob SHA `312ef1267aa2e3f8e6cedfd41967f41aaf1f694b`。《泉州方言与文化》；参考《泉州市方言志》；录入 syami
- 漳州：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E6%BC%B3%E5%B7%9E.tsv)；blob SHA `171b997a314f26ef483e3e06c4849595d3cab447`。《漳州市志·方言》；参考《闽南话漳腔辞典》；录入 syami
- 台山台城：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E5%8F%B0%E5%B1%B1.tsv)；blob SHA `75e191095361fd22caa2843c96226d665518cfb5`。《台山方音字典》、语保工程及田调；音典地名标为台城
- 揭阳：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E6%8F%AD%E9%99%BD.tsv)；blob SHA `694cacc717d6b9d99825215db62c6efd36ccb0f6`。以音典文件标示的地点为准，具体原始调查书目尚待核实。
- 潮阳：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E6%BD%AE%E9%99%BD.tsv)；blob SHA `e5554fcb923d9cedcf05cdc36d6bd9f9639ca088`。以音典文件标示的地点为准，具体原始调查书目尚待核实。
- 新兴：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E6%96%B0%E8%88%88.tsv)；blob SHA `ea90de89738abc18c233682be366543cf8a737f1`。以音典文件标示的地点为准，具体原始调查书目尚待核实。
- 云浮富林：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E9%9B%B2%E6%B5%AE%E5%AF%8C%E6%9E%97.tsv)；blob SHA `d5f2a4634f77bc75f4a23086060cb39cd37a0f50`。以音典文件标示的地点为准，具体原始调查书目尚待核实。
- 中山（音典）：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E4%B8%AD%E5%B1%B1.tsv)；blob SHA `06d9dda6d964575b83dc7a5d09510e5a519fffe0`。以音典文件标示的地点为准，具体原始调查书目尚待核实。
- 澳门（音典）：[字音表](https://github.com/osfans/MCPDict/blob/master/tools/tables/output/%E6%BE%B3%E9%96%80.tsv)；blob SHA `f4e2bb75f999933d65f3d1a3c73285f3e661f5f8`。以音典文件标示的地点为准，具体原始调查书目尚待核实。

