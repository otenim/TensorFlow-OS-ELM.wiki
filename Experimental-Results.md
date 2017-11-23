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
        <th>units</th>
        <th>loss</th>
        <th>accuracy</th>
        <th>init_time[sec]</th>
        <th>seq_time[sec/batch]</th>
        <th>pred_time[sec/batch]</th>
    </tr>
    <tr>
        <td>512</td>
        <td>0.014468</td>
        <td>0.913440</td>
        <td>0.181186</td>
        <td>0.008582</td>
        <td>0.001656</td>
    </tr>
    <tr>
        <td>1024</td>
        <td>0.011640</td>
        <td>0.936120</td>
        <td>0.871787</td>
        <td>0.037220</td>
        <td>0.003076</td>
    </tr>
    <tr>
        <td>2048</td>
        <td>0.009262</td>
        <td>0.954260</td>
        <td>9.791206</td>
        <td>0.201364</td>
        <td>0.005910</td>
    </tr>
</table>

**batchsize:32**  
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
        <td>0.014439</td>
        <td>0.913390</td>
        <td>0.177662</td>
        <td>0.011106</td>
        <td>0.002328</td>
    </tr>
    <tr>
        <td>1024</td>
        <td>0.011565</td>
        <td>0.937620</td>
        <td>0.857038</td>
        <td>0.044989</td>
        <td>0.004703</td>
    </tr>
    <tr>
        <td>2048</td>
        <td>0.009244</td>
        <td>0.956700</td>
        <td>9.453680</td>
        <td>0.219169</td>
        <td>0.008382</td>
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