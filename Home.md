Welcome to the iotrack wiki!

# cgroup io weight test for bfq, blk-iocost, nvme-wrr

## cgroup weight

mkdir /sys/fs/cgroup/test1
mkdir /sys/fs/cgroup/test2

test1.weight : test2.weight = 8 : 1

### blk-iocost weight

`
echo "259:0 ctrl=user model=linear rbps=3286476297 rseqiops=547837 rrandiops=793881 wbps=2001272356 wseqiops=482243 wrandiops=483037" > /sys/fs/cgroup/io.cost.model
`
