## Evaluation Environment

* CPU: Xeon E5-2623v3 4x2 (8C/16T 3.0GHz peak3.5GHz)
* DRAM: 128GB
* OS: Ubuntu 14.04
* Storage: SSD(RAID1) 480GB

## Mnist

* input units: 28\*28\*1
* output units: 10
* type: classification

**batchsize:8**  
<table>
    <tr>
        <th>units</th>
        <th>loss</th>
        <th>accuracy</th>
        <th>init_time[sec]</th>
        <th>seq_time[sec/batch]</th>
        <th>pred_time[sec/batch]</th>
    </tr>
    <tr>
        <td>512</td>
        <td>0.014500</td>
        <td>0.912500</td>
        <td>0.184280</td>
        <td>0.007870</td>
        <td>0.001336</td>
    </tr>
    <tr>
        <td>1024</td>
        <td>0.011560</td>
        <td>0.936460</td>
        <td>0.881637</td>
        <td>0.035346</td>
        <td>0.002671</td>
    </tr>
    <tr>
        <td>2048</td>
        <td>0.009254</td>
        <td>0.954280</td>
        <td>9.804278</td>
        <td>0.190437</td>
        <td>0.004617</td>
    </tr>
</table>

**batchsize:16**  
<table>
    <tr>
        <th>loss</th>
        <th>accuracy</th>
        <th>init_time[sec]</th>
        <th>seq_time[sec/batch]</th>
        <th>pred_time[sec/batch]</th>
    </tr>
</table>

**batchsize:32**  
<table>
    <tr>
        <th>loss</th>
        <th>accuracy</th>
        <th>init_time[sec]</th>
        <th>seq_time[sec/batch]</th>
        <th>pred_time[sec/batch]</th>
    </tr>
</table>
 
## Fashion Moist

* input units: 28\*28\*1
* output units: 10
* type: classification

## Digits

* input units: 8\*8\*1
* output units: 10
* type: classification

## Boston Housing

* input units: 13
* output units: 1
* type: regression