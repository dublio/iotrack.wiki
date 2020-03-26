Welcome to the iotrack wiki!

# cgroup io weight test for bfq, blk-iocost, nvme-wrr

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

# 2. fio test for cgroup test1 and test2

Now we test randread 4KB @numjobs @iodepth



## 2.1 blk-iocost


## 2.2 bfq


## 2.3 nvme-wrr