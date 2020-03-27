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

	rmmod nvme
	insmod wrr_high_queues=20 wrr_low_queues=20 nvme.ko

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
	2020-03-26 21:57:48.134  nvme1n1          0        0        752290   0        2938.63  0.00     4.00     125.13   0.68     0.68     0.00     0.00     100.70   124.26

	Time                     Device           io/s     MB/s     %io      %MB      %tm      %dtm     %d2c     await    %hit0    %hit1    %hit2    %hit3    %hit4    %hit5    %hit6    %hit7    cgroup
	2020-03-26 21:57:48.134  nvme1n1          752291   2938.64  100.00   100.00   100.00   100.00   99.90    0.68     0.00     0.00     0.60     25.72    83.62    99.81    100.00   100.00   /
	2020-03-26 21:57:48.134  nvme1n1          407105   1590.25  54.12    54.12    49.98    49.97    99.89    0.62     0.00     0.00     0.66     29.75    87.36    99.86    100.00   100.00   /test1
	2020-03-26 21:57:48.134  nvme1n1          345162   1348.29  45.88    45.88    50.02    50.02    99.91    0.74     0.00     0.00     0.53     20.99    79.22    99.75    100.00   100.00   /test2


## 2.2 bfq

	sh test.sh bfq rr 8 32

	Time                     Device           rrqm/s   wrqm/s   r/s      w/s      rMB/s    wMB/s    avgrqkb  avgqu-sz await    r_await  w_await  svctm    %util    conc
	2020-03-26 22:29:07.501  nvme1n1          0        0        233307   0        911.36   0.00     4.00     546.81   2.44     2.44     0.00     0.00     100.20   545.72

	Time                     Device           io/s     MB/s     %io      %MB      %tm      %dtm     %d2c     await    %hit0    %hit1    %hit2    %hit3    %hit4    %hit5    %hit6    %hit7    cgroup
	2020-03-26 22:29:07.501  nvme1n1          233312   911.38   100.00   100.00   100.00   100.00   3.79     2.44     21.51    60.41    90.85    99.18    99.88    99.88    99.88    99.88    /
	2020-03-26 22:29:07.501  nvme1n1          180691   705.82   77.45    77.45    46.01    69.74    5.74     1.45     27.82    65.23    92.19    99.25    99.88    99.88    99.88    99.88    /test1
	2020-03-26 22:29:07.501  nvme1n1          52551    205.28   22.52    22.52    53.98    30.09    2.11     5.84     0.12     44.13    86.39    98.95    99.88    99.88    99.88    99.88    /test2


## 2.3 nvme-wrr

	sh test.sh wrr rr 8 32

	Time                     Device           rrqm/s   wrqm/s   r/s      w/s      rMB/s    wMB/s    avgrqkb  avgqu-sz await    r_await  w_await  svctm    %util    conc
	2020-03-26 21:44:42.286  nvme1n1          0        0        765674   0        2990.92  0.00     4.00     224.64   0.66     0.66     0.00     0.00     100.30   223.97

	Time                     Device           io/s     MB/s     %io      %MB      %tm      %dtm     %d2c     await    %hit0    %hit1    %hit2    %hit3    %hit4    %hit5    %hit6    %hit7    cgroup
	2020-03-26 21:44:42.286  nvme1n1          765675   2990.92  100.00   100.00   100.00   100.00   99.91    0.66     0.01     0.62     16.76    57.90    86.12    92.07    99.76    100.00   /
	2020-03-26 21:44:42.286  nvme1n1          672514   2627.01  87.83    87.83    49.69    49.66    99.85    0.38     0.02     0.70     19.07    65.92    98.05    99.97    100.00   100.00   /test1
	2020-03-26 21:44:42.286  nvme1n1          93138    363.82   12.16    12.16    50.31    50.34    99.97    2.75     0.00     0.00     0.00     0.00     0.00     35.00    98.01    100.00   /test2

## 2.4 summary (fio output)

	test case     bw         iops       rd_avg_lat   wr_avg_lat   rd_p99_lat   wr_p99_lat
	=======================================================================================
	iocost_test1  1550478    387619     659.76       0.00         1662.00      0.00
	iocost_test2  1399761    349940     730.83       0.00         1712.00      0.00
	wrr_test1     2618185    654546     390.59       0.00         1187.00      0.00
	wrr_test2     362613     90653      2822.62      0.00         4358.00      0.00
	bfq_test1     714127     178531     1432.43      0.00         489.00       0.00
	bfq_test2     178821     44705      5721.76      0.00         552.00       0.00
