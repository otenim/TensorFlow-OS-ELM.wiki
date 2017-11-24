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
        <td>0.014411</td>
        <td>0.913810</td>
        <td>0.195205</td>
        <td>0.007701</td>
        <td>0.001367</td>
    </tr>
    <tr>
        <td>1024</td>
        <td>0.011623</td>
        <td>0.937060</td>
        <td>0.860414</td>
        <td>0.035277</td>
        <td>0.002509</td>
    </tr>
    <tr>
        <td>2048</td>
        <td>0.009275</td>
        <td>0.953920</td>
        <td>9.958976</td>
        <td>0.190832</td>
        <td>0.004538</td>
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
        <td>0.014507</td>
        <td>0.912640</td>
        <td>0.180003</td>
        <td>0.008781</td>
        <td>0.001949</td>
    </tr>
    <tr>
        <td>1024</td>
        <td>0.011572</td>
        <td>0.936850</td>
        <td>0.899266</td>
        <td>0.038499</td>
        <td>0.003344</td>
    </tr>
    <tr>
        <td>2048</td>
        <td>0.009272</td>
        <td>0.954150</td>
        <td>10.044132</td>
        <td>0.200786</td>
        <td>0.006146</td>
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
        <td>0.014462</td>
        <td>0.913230</td>
        <td>0.182708</td>
        <td>0.011161</td>
        <td>0.002356</td>
    </tr>
    <tr>
        <td>1024</td>
        <td>0.011599</td>
        <td>0.937150</td>
        <td>0.882378</td>
        <td>0.044032</td>
        <td>0.004510</td>
    </tr>
    <tr>
        <td>2048</td>
        <td>0.009279</td>
        <td>0.954230</td>
        <td>10.036862</td>
        <td>0.221784</td>
        <td>0.009178</td>
    </tr>
</table>

## Digits

* input units: 8\*8\*1
* output units: 10
* type: classification

## Boston Housing

* input units: 13
* output units: 1
* type: regression