### Generate Heap dump
- `jmap -dump:live,file=<file-path> <pid>`
- [Generate Heap Dump](https://blog.gceasy.io/2015/08/14/how-to-capture-heap-dump-jmap/)

### Analyse Heap dump
- `jhat -J-Xmx16g -port 7001 <file-path>`
- [Analyse heap dump](https://blog.gceasy.io/2015/08/28/jhat-heap-dump-analysis/)
- [Eclipse Memory Analyzer](https://www.eclipse.org/mat/downloads.php)

### Generate Thread dump
- `jstack -l  <pid> > <file-path>`
- [Generate Thread dump](https://dzone.com/articles/how-to-take-thread-dumps-7-options)

### top command
- [Undertand top command output](https://linuxaria.com/howto/understanding-the-top-command-on-linux)

### top %cpu greater than 100
On multi-core systems, you can see percentages of CPU usage are greater than 100%. You can toggle this behavior by hitting Shift + i while top is running to show the overall percentage of available CPUs in use. 
[top %cpu greater than 100](https://askubuntu.com/questions/707203/top-command-on-ubuntu-multicore-cpu-shows-cpu-usage-100)