## 2020-06-17 DR2 results for tract 3828

In this entry, I'm reporting on the coadd/multiband processing of the DC2 Run2.2i Y01 data for tract 3828.

I've run the individual pipe tasks underlying the `coaddDriver.py` and `multibandDriver.py` scripts at NERSC on Cori-Haswell in the interactive queue and gathered memory usage and runtime statistics.  The scripts in [PR #6](https://github.com/LSSTDESC/gen3_workflow/pull/6) were used to parallelize the pipe task execution.

The numbers shown below are per patch for all pipe tasks except `makeCoaddTempExp` and `assembleCoadd`.  For `makeCoaddTempExp`, the task can be trivially parallelized over `filter-tract-patch-visit` combinations, so the numbers below reflect that level of parallelization.  For `assembleCoadd`, the runtimes are proportional to the number of visits being combined, so those numbers are divided by the number of visits.

```
pipe task                  mem_max  mem_avg   wall time (min)   cpu time (min)  avg #visits
                             (GB)    (GB)       max     avg       max     avg
makeCoaddTempExp        u     3.6     1.6       8.1     4.0       3.5     2.6       6.2
makeCoaddTempExp        g     3.6     1.4       6.0     3.3       3.3     2.0      10.1
makeCoaddTempExp        r     3.7     1.6       6.5     3.8       3.8     2.5      18.7
makeCoaddTempExp        i     3.7     1.6       6.4     4.0       4.2     2.6      23.6
makeCoaddTempExp        z     3.6     1.4       5.6     3.4       3.7     2.2      16.5
makeCoaddTempExp        y     3.7     1.5       8.0     3.7       4.2     2.4      17.1

assembleCoadd           u     1.2     0.6       1.9     1.5       0.5     0.5       6.2
assembleCoadd           g     1.2     0.6       1.5     1.2       0.5     0.4      10.1
assembleCoadd           r     1.4     0.6       1.7     1.4       0.4     0.4      18.7
assembleCoadd           i     1.5     0.6       2.0     1.6       0.4     0.4      23.6
assembleCoadd           z     1.3     0.6       2.3     1.9       0.4     0.4      16.5
assembleCoadd           y     1.4     0.6       2.3     1.8       0.4     0.4      17.1

detectCoaddSources      u     1.4     0.9       1.8     1.3       1.6     1.2       6.2
detectCoaddSources      g     1.4     0.9       2.1     1.7       2.0     1.6      10.1
detectCoaddSources      r     1.5     1.0       2.7     2.2       2.3     2.0      18.7
detectCoaddSources      i     1.5     1.0       3.2     2.5       2.8     2.3      23.6
detectCoaddSources      z     1.5     1.0       2.4     2.0       2.2     1.7      16.5
detectCoaddSources      y     1.5     1.0       2.5     1.8       2.2     1.7      17.1

mergeCoaddDetections          0.6     0.5       2.3     1.6       2.2     1.5    

deblendCoaddSources     u     0.9     0.7       4.8     3.1       4.6     2.9       6.2
deblendCoaddSources     g     1.0     0.8       7.3     4.9       7.1     4.6      10.1
deblendCoaddSources     r     1.0     0.8      10.9     8.1      10.7     7.9      18.7
deblendCoaddSources     i     1.0     0.8      14.2    10.4      14.0    10.1      23.6
deblendCoaddSources     z     1.0     0.8       8.1     6.6       7.9     6.3      16.5
deblendCoaddSources     y     1.0     0.8       8.5     6.5       8.3     6.2      17.1

measureCoaddSources     u     1.4     1.0      34.3    25.5      34.1    25.1       6.2
measureCoaddSources     g     1.3     1.1      46.3    34.5      45.9    33.9      10.1
measureCoaddSources     r     1.4     1.1      67.7    53.1      67.1    52.2      18.7
measureCoaddSources     i     1.5     1.1      81.9    63.0      81.3    61.9      23.6
measureCoaddSources     z     1.6     1.1      51.1    44.2      50.4    43.4      16.5
measureCoaddSources     y     1.6     1.1      53.6    43.7      52.7    43.0      17.1

mergeCoaddMeasurements        1.4     0.3       3.7     3.0       0.6     0.6    

forcedPhotCoadd         u     1.2     1.1      43.6    29.4      40.8    28.8       6.2
forcedPhotCoadd         g     1.2     1.1      63.6    40.0      60.4    39.4      10.1
forcedPhotCoadd         r     1.3     1.2      89.5    62.4      87.3    61.9      18.7
forcedPhotCoadd         i     1.3     1.2     109.4    76.8     106.9    76.2      23.6
forcedPhotCoadd         z     1.2     1.1      65.9    53.8      64.9    53.3      16.5
forcedPhotCoadd         y     1.2     1.1      76.5    54.9      73.3    54.4      17.1
```
### CPU time scaling with # of visits
The `detectCoaddSources`, `deblendCoaddSources`, `measureCoaddSources`, and `forcePhotCoadd` pipe tasks will have runtimes that will roughly scale with the number of detections, and so those runtimes should also depend on the depth or number of visits in the coadd.   Here are plots of CPU time vs number of visits for the 294 patch-band combinations (= 6 bands x 49 patches) for this tract:
![](https://raw.githubusercontent.com/LSSTDESC/gen3_workflow/460fc1ffd1f05ba48ed4ad75199a41fc7d4560c8/data/figures/gen2_pipe_task_performance/3828_detectCoaddSources_vs_num_visits.png)
![](https://raw.githubusercontent.com/LSSTDESC/gen3_workflow/460fc1ffd1f05ba48ed4ad75199a41fc7d4560c8/data/figures/gen2_pipe_task_performance/3828_deblendCoaddSources_vs_num_visits.png)
![](https://raw.githubusercontent.com/LSSTDESC/gen3_workflow/460fc1ffd1f05ba48ed4ad75199a41fc7d4560c8/data/figures/gen2_pipe_task_performance/3828_measureCoaddSources_vs_num_visits.png)
![](https://raw.githubusercontent.com/LSSTDESC/gen3_workflow/460fc1ffd1f05ba48ed4ad75199a41fc7d4560c8/data/figures/gen2_pipe_task_performance/3828_forcedPhotCoadd_vs_num_visits.png)

Here are exposure time maps for this tract (created with [suprême](https://github.com/LSSTDESC/supreme)):
![](https://raw.githubusercontent.com/LSSTDESC/gen3_workflow/460fc1ffd1f05ba48ed4ad75199a41fc7d4560c8/data/figures/gen2_pipe_task_performance/3828_exptime_sum.png)