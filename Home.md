Welcome to the iotrack wiki!

# cgroup io weight test for bfq, blk-iocost, nvme-wrr

## cgroup weight

mkdir /sys/fs/cgroup/test1

mkdir /sys/fs/cgroup/test2

test1.weight : test2.weight = 8 : 1

### blk-iocost weight


\# disable io scheduler

`echo none > /sys/block/nvme1n1/queue/scheduler`

\# configure qos model, which came from the result of iocost_coef_gen.py

`echo "259:0 ctrl=user model=linear rbps=3286476297 rseqiops=547837 rrandiops=793881 wbps=2001272356 wseqiops=482243 wrandiops=483037" > /sys/fs/cgroup/io.cost.model`

\# configure weight

`echo 800 > /sys/fs/cgroup/test1/io.weight`

`echo 100 > /sys/fs/cgroup/test1/io.weight`

