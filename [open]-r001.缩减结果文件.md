[open] r001.缩减结果文件
日期：2022-03-23

## 1. 问题
+ rnaseq, atac, cnr, chip等pipeline保存的中间占用过高的磁盘空间

## 2. 解决方案 

- [ ] 删除unmap reads；*unmap.[12].fastq, *.mate[12]   
- [ ] 删除*tab, 计算bam相关性的中间文件   
- [ ] 删除*mat.gz, *.npz 计算genebody coverage的中间文件  
- [ ] 删除 *raw.bam 文件；chip, atac, cnr等  
- [ ] 删除*.sam 文件； align 等  
- [ ] 删除 pipeline 中，align目录下的bam文件  
- [ ] 调整bigWig的binsize为 50bp  
- [ ] 压缩BAM文件为 CRAM; !! 待定  
- [ ] 