Script here.
相较于SAC新增的特性。

1. 支持HM-SMR
   - 基于libzbc开发，其调用ioctl()将IO直接下发至 SCSI generic driver. 
   - ARS与partial RMW结合，进一步减小GC代价。
   - 在partial RMW的假设下，zone的选择条件将是cars，而不再是ars。因为ars的选择方式仅仅是在full RMW条件下cars的退化版本。
      - 论文该从哪个角度写？从ars升级到cars，还是直接讲cars。
      - 如果在partialRMW假设下，仍然使用ars，那么相比cars，性能如何？
   - write性能指标更新。重点是sum of the RMW size.(原来的版本是sum of the RMW count)


2. 模型常规升级
   - DM的写流程增加了选择性的write-through。
   - 代价模型升级
        - partial RMW的代价随partial size呈线性
        - 分条件讨论
   - 取消了cycle-driven。将hm和dm的淘汰逻辑统一。

3. 更丰富的测评
   - 新的workload。验证了SNIA提供的systor17的traces。
   - 添加了LRU-Zone对比算法
   - RW混合模式下，添加了与“固定读写缓存空间”的对比试验。
   - 追踪了CZS的工作过程
   - 追踪了CGS的工作过程。对不同的workload有不同的表现结果。

4. 开源lib。方便调用。


3. future work
   - 考虑是否要验证在精准识别ARS block下的效果。
   - ARS识别本身也是一个课题。


  