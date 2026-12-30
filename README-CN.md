# wang-jsonc

[English](README.md) | 简体中文

有界 JSONC 预处理：字符串外 // 行注释（CR/LF）、/* */ 块注释、合法非空成员/元素后的单个尾逗号。以空格替换，保留 UTF-8 字节位置/换行，不拼接 token。未闭合注释/字符串、空/重复逗号及非法 JSON 拒绝。CleanLimited 返回 Ok/Text/Error/At（源字节错误下标，超限 -1）；Clean/StripComments/StripTrailingCommas 失败/合法空均为空，StripTrailingCommas 应用于已去注释文本。ParseLimited 委托严格 WangJson 整数 DOM，精确 Unicode/控制转义及 int64，拒绝重复解码键、非法语法及超限。默认1MiB、显式最多8MiB、64层、默认65536 token/最多262144、每对象4096键。Stringify/Limit 委托严格 writer，不支持浮点/指数、完整 JSON5 或配置执行。

消费者依赖/导入名 JsonCCodec；发行包名及 Git 来源保留，WangJson 精确锁 773cb30ac82968053c8108b3193bffce6f522b84。main 0.2.0，旧标签不变。CWANG=0 19f26890 严格 root/test 与 4/4 VM 通过，无新增原生证明。
