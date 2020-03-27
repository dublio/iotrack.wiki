Welcome to the iotrack wiki!

# cgroup io weight test for bfq, blk-iocost, nvme-wrr

* kernel code: [https://github.com/dublio/linux/tree/wrr-v5-iotrack-v2](https://github.com/dublio/linux/tree/wrr-v5-iotrack-v2)
* test script: [https://github.com/dublio/tools/blob/master/shell/fio_script/test.sh](https://github.com/dublio/tools/blob/master/shell/fio_script/test.sh)
* iotrack: [https://github.com/dublio/iotrack](https://github.com/dublio/iotrack)


## 0. SDD spec P4510 2TB

[https://ark.intel.com/content/www/us/en/ark/products/122580/intel-ssd-dc-p4510-series-2-0tb-2-5in-pcie-3-1-x4-3d2-tlc.html](https://ark.intel.com/content/www/us/en/ark/products/122580/intel-ssd-dc-p4510-series-2-0tb-2-5in-pcie-3-1-x4-3d2-tlc.html)

	Sequential Read (up to)		3200 MB/s
	Sequential Write (up to)	2000 MB/s
	Random Read (100% Span)		637000 IOPS
	Random Write (100% Span)	81500 IOPS

## 1. cgroup weight

mkdir /sys/fs/cgroup/test1

mkdir /sys/fs/cgroup/test2

test1.weight : test2.weight = 8 : 1

### 1.1 blk-iocost weight


\# disable io scheduler and bfq weight

	echo none > /sys/block/nvme1n1/queue/scheduler

\# configure qos model, which came from the result of iocost_coef_gen.py

	echo "`cat /sys/block/nvme1n1/dev` ctrl=user model=linear rbps=3286476297 rseqiops=547837 rrandiops=793881 wbps=2001272356 wseqiops=482243 wrandiops=483037" > /sys/fs/cgroup/io.cost.model

	# Actually, from ssd specification, we can see there are little difference from these parameters


\# configure weight

	echo 800 > /sys/fs/cgroup/test1/io.weight
	echo 100 > /sys/fs/cgroup/test2/io.weight


\# clear nvme-wrr weight if set

	echo "`cat /sys/block/nvme1n1/dev` none" > /sys/fs/cgroup/test1/io.wrr
	echo "`cat /sys/block/nvme1n1/dev` none" > /sys/fs/cgroup/test2/io.wrr


### 1.2 bfq weight

\# enable ioscheduler and bfq weight

	echo bfq > /sys/block/nvme1n1/queue/scheduler

\# configure weight

	echo 800 > /sys/fs/cgroup/test1/io.bfq.weight
	echo 100 > /sys/fs/cgroup/test2/io.bfq.weight

\# clear blk-iocost if set

	echo 100 > /sys/fs/cgroup/test1/io.weight

\# clear nvme-wrr weight if set

	echo "`cat /sys/block/nvme1n1/dev` none" > /sys/fs/cgroup/test1/io.wrr
	echo "`cat /sys/block/nvme1n1/dev` none" > /sys/fs/cgroup/test2/io.wrr


### 1.3 nvme-wrr weight
\# enable high and low queue

	# If you have port nvme-wrr patch
	modprobe -r nvme
	modprobe nvme wrr_high_queues=20 wrr_low_queues=20

\# disable io scheduler

	echo none > /sys/block/nvme1n1/queue/scheduler

\# clear blk-iocost and bfq weight

	echo 100 > /sys/fs/cgroup/test1/io.bfq.weight
	echo 100 > /sys/fs/cgroup/test1/io.weight

\# configure nvme weight

	h=64;m=32;l=8;ab=0;
	nvme set-feature /dev/nvme1n1 -f 1 -v $(printf "0x%x\n" $(($ab<<0|$l<<8|$m<<16|$h<<24)))

	echo "`cat /sys/block/nvme1n1/dev` high" > /sys/fs/cgroup/test1/io.wrr
	echo "`cat /sys/block/nvme1n1/dev` low" > /sys/fs/cgroup/test2/io.wrr

# 2. fio test result(fio & iotrack) for cgroup

Now we test randread 4KB @numjobs @iodepth

Test script: [https://github.com/dublio/tools/blob/master/shell/fio_script/test.sh
](https://github.com/dublio/tools/blob/master/shell/fio_script/test.sh)

* iotrack result

## 2.1 blk-iocost

	sh test.sh iocost rr 8 32

	Time                     Device           rrqm/s   wrqm/s   r/s      w/s      rMB/s    wMB/s    avgrqkb  avgqu-sz await    r_await  w_await  svctm    %util    conc
	2020-03-27 14:18:07.714  nvme1n1          0        0        753021   0        2941.49  0.00     4.00     102.92   0.68     0.68     0.00     0.00     100.10   102.81

	Time                     Device           io/s     MB/s     %io      %byte    %tm      %dtm     %d2c     ad2c     aq2c     %hit0    %hit1    %hit2    %hit3    %hit4    %hit5    %hit6    %hit7    cgroup
	2020-03-27 14:18:07.714  nvme1n1          753019   2941.48  100.00   100.00   100.00   100.00   99.91    0.68     0.68     0.00     0.00     0.06     6.67     86.78    99.60    100.00   100.00   /
	2020-03-27 14:18:07.714  nvme1n1          376926   1472.37  50.06    50.06    50.02    50.02    99.91    0.67     0.68     0.00     0.00     0.06     6.77     86.69    99.63    100.00   100.00   /test1
	2020-03-27 14:18:07.714  nvme1n1          376079   1469.06  49.94    49.94    49.99    49.99    99.91    0.68     0.68     0.00     0.00     0.05     6.58     86.86    99.58    100.00   100.00   /test2


## 2.2 bfq

	sh test.sh bfq rr 8 32

	Time                     Device           rrqm/s   wrqm/s   r/s      w/s      rMB/s    wMB/s    avgrqkb  avgqu-sz await    r_await  w_await  svctm    %util    conc
	2020-03-27 14:19:34.867  nvme1n1          0        0        210583   0        822.59   0.00     4.00     418.52   2.08     2.08     0.00     0.00     100.10   418.11

	Time                     Device           io/s     MB/s     %io      %byte    %tm      %dtm     %d2c     ad2c     aq2c     %hit0    %hit1    %hit2    %hit3    %hit4    %hit5    %hit6    %hit7    cgroup
	2020-03-27 14:19:34.867  nvme1n1          210580   822.58   100.00   100.00   100.00   100.00   4.49     0.09     2.08     25.11    63.33    89.33    97.94    99.86    99.86    99.86    99.86    /
	2020-03-27 14:19:34.867  nvme1n1          193686   756.59   91.98    91.98    52.37    84.79    7.27     0.09     1.19     27.28    65.72    91.29    98.54    99.87    99.87    99.87    99.87    /test1
	2020-03-27 14:19:34.867  nvme1n1          16894    65.99    8.02     8.02     47.63    15.20    1.43     0.18     12.37    0.28     35.88    66.86    91.10    99.81    99.81    99.81    99.81    /test2


## 2.3 nvme-wrr

	sh test.sh wrr rr 8 32

	Time                     Device           rrqm/s   wrqm/s   r/s      w/s      rMB/s    wMB/s    avgrqkb  avgqu-sz await    r_await  w_await  svctm    %util    conc
	2020-03-27 14:21:25.137  nvme1n1          0        0        760193   0        2969.50  0.00     4.00     234.77   0.67     0.67     0.00     0.00     100.20   234.30

	Time                     Device           io/s     MB/s     %io      %byte    %tm      %dtm     %d2c     ad2c     aq2c     %hit0    %hit1    %hit2    %hit3    %hit4    %hit5    %hit6    %hit7    cgroup
	2020-03-27 14:21:25.137  nvme1n1          760185   2969.47  100.00   100.00   100.00   100.00   99.91    0.67     0.67     0.15     3.38     24.57    57.84    84.83    91.95    99.66    100.00   /
	2020-03-27 14:21:25.137  nvme1n1          667725   2608.30  87.84    87.84    49.46    49.43    99.85    0.37     0.38     0.17     3.86     27.97    65.84    96.58    99.92    100.00   100.00   /test1
	2020-03-27 14:21:25.137  nvme1n1          92460    361.17   12.16    12.16    50.54    50.58    99.98    2.77     2.77     0.00     0.00     0.00     0.00     0.00     34.42    97.18    100.00   /test2

## 2.4 summary (fio output)

	test case         bw         iops       rd_avg_lat   wr_avg_lat   rd_p99_lat   wr_p99_lat
	=======================================================================================
	bfq_test1         767226     191806     1333.30      0.00         536.00       0.00
	bfq_test2         94607      23651      10816.06     0.00         610.00       0.00
	iocost_test1      1457718    364429     701.76       0.00         1630.00      0.00
	iocost_test2      1466337    366584     697.62       0.00         1613.00      0.00
	wrr_test1         2635391    658847     387.94       0.00         1236.00      0.00
	wrr_test2         365428     91357      2801.00      0.00         5537.00      0.00
