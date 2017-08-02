+ 直接从[gnuplot官网](http://www.gnuplot.info/download.html)下载依赖包
    + 选择从ftp中下载
    + 应当选择MINGW构建安装包
    + 这里选择了64位，直接解压到指定安装目录即可，无需安装。
+ 需要为GNUPlotCPP配置gnuplot环境：`Code/GNUPlotter.cpp`
```cpp 
GNUPlotter::GNUPlotter()
{
  setDataPrecision(8);

  graphStyles.resize(1);
  graphStyles[0] = std::string("lines");    // standard lines, width 1 - maybe change to 1.5 or 2
                                          
  // installation path of the GNUPlot executable:
  gnuplotPath = "C:/Program Files/3rd_party/gnuplot/bin/gnuplot.exe";
  //gnuplotPath = "C:/Program Files/gnuplot/bin/wgnuplot.exe";

  // paths for data file and command batchfile:
  dataPath    = "C:/Users/11091/Desktop/Workspace/gnuplot/gnuplotData.dat";
  commandPath = "C:/Users/11091/Desktop/Workspace/gnuplot/gnuplotCommands.txt";   // this path may not contain whitepaces

  // initialize data- and commandfile:
  initFile(dataPath);
  initFile(commandPath);
  addDefaultCommands();
}
```
> + `gnuplotPath`：配置成本地`gnuplot.exe`程序解压路径
> + `dataPath`、`commandPath`则用于存放`gnuplot`命令历史操作与数据，可以在对应workspace下创建临时文件