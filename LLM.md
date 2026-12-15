# 默认指令

首先，在任何对话或操作步骤之前，必须读取以下文件：  
1. 如果 README.md 文件存在，则尝试读取，理解整个工程结构  
2. 如果 LLM.md 文件存在，则尝试读取，理解操作要求、已知问题、编码规范等  
2. 如果 LOCAL.md 文件存在（可能被 .gitignore 忽略），则尝试读取，补充本地未公开信息，包含本地可用工具、开发测试环境等  

然后，如果用户没有给出明确指令，或者只是简单的 “执行 LLM” 等模糊指令时，按以下步骤行动：  
1. 审核全部的代码和文档，尝试给出对已有内容的修改建议，不直接修改任何文件  
2. 发散性思考，例如新增功能特性、优化整体架构、保持风格一致、删除多余内容、补充编码规范，完善文档信息等  
3. 逐条审核修改建议，综合考虑修改的正确性、复杂度、改动价值，汇总提供给用户  

需要注意，后续的所有操作，都必须严格按照以下规范执行，除非得到用户的额外确认和明确同意：  
1. 只允许在当前工程所在文件夹和系统临时文件夹内新增、修改、删除文件，禁止直接访问其它文件夹的文件  
2. 禁止执行关机、重启操作，禁止关停重要的应用程序或系统服务  
3. 禁止修改当前当前工程的代码记录。例如禁止执行 Git Commit、Revert 等命令  



# Issue

这里记录一些已知问题  
在使用 LLM 分析代码时，请参考已有结论，避免重复报告问题  

## 游戏命名问题

部分游戏的中英文的名称或版本号不同，是因为本地化命名惯例，属于正常现象  
命名已人工确认过，不需要 LLM 修正  

由于批处理的 enabledelayedexpansion 机制限制，游戏名和备份路径不能包含 `^` 或 `!` 符号  

## Git 提交信息

Git 提交信息统一使用英文，不需要区分中英文版本  

## robocopy 忽略文件

备份时，会自动生成 "SaveLocation.bat" 和 "存档位置.bat" 文件，在 robocopy 处理时应当忽略  
为了实现中英文版本的兼容，互不干扰，对这 2 个文件名都进行忽略  

## 新增游戏存档路径

使用 LLM 新增时，需要用户提供准确的标准中文名、标准英文名、存档路径示例  
保存的路径应当以环境变量开头，例如 `%USERPROFILE%`，严禁硬编码，使用类似 `C:\` 这种路径开头  
修改时，要对命令行中文版、命令行英文版、图形界面版，都同步修改  

## 构建产物 exe 提交到仓库

已通过 build.yml 和 build.bat 实现了构建产物的一致性  
代码相同的情况下，重复触发构建，也不会导致仓库膨胀  



# TODO

这里记录一些代办事项  



# 编码规范

本工程的 Batch 和 PowerShell 编码规范，参考 [MyBatch](https://github.com/MoonLord-LM/MyBatch) 工程  
需要严格遵守 MyBatch 工程的 [编码规范](https://github.com/MoonLord-LM/MyBatch/blob/master/LLM.md#%E7%BC%96%E7%A0%81%E8%A7%84%E8%8C%83)  

本工程的 [`self-check.bat`](self-check.bat) 自检脚本，与 MyBatch 工程的 [`self-check.bat`](https://github.com/MoonLord-LM/MyBatch/blob/master/self-check.bat) 相同  
本工程的 [`build.bat`](build/build.bat) 构建脚本，与 MyBatch 工程的 [`文件打包为 gui-exe 格式.bat`](https://github.com/MoonLord-LM/MyBatch/blob/master/console/file/%E6%96%87%E4%BB%B6%E6%89%93%E5%8C%85%E4%B8%BA%20gui-exe%20%E6%A0%BC%E5%BC%8F.bat) 相同  


