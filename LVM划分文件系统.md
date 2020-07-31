### 划分文件系统
**演示案例：**
 - 将一块`50G`硬盘，通过LVM创建一个卷组`smv`，并划分为以下两个逻辑卷
   - `dockerlv`，挂载到`/docker`，大小为`20G`
   - `datalv`，挂载到`/data`，大小为`30G`

**操作步骤如下：**
 - `物理partition`阶段
 - `PV`阶段
 - `VG`阶段
 - `LV`阶段
 - `格式化与挂载`阶段

#### 1.物理partition阶段
```bash
## 查看磁盘
[root@docker ~]# lsblk
  NAME          MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
  sda             8:0    0   64G  0 disk
  ├─sda1          8:1    0    1G  0 part /boot
  └─sda2          8:2    0   63G  0 part
    ├─rhel-root 253:0    0   30G  0 lvm  /
    ├─rhel-swap 253:1    0    2G  0 lvm  [SWAP]
    └─rhel-home 253:2    0   31G  0 lvm  /home
  sdb             8:16   0   50G  0 disk
  sr0            11:0    1 1024M  0 rom

## 创建分区
[root@docker ~]# fdisk /dev/sdb
  欢迎使用 fdisk (util-linux 2.23.2)。
  
  更改将停留在内存中，直到您决定将更改写入磁盘。
  使用写入命令前请三思。
  
  Device does not contain a recognized partition table
  使用磁盘标识符 0x82abadc8 创建新的 DOS 磁盘标签。
  
  The device presents a logical sector size that is smaller than
  the physical sector size. Aligning to a physical sector (or optimal
  I/O) size boundary is recommended, or performance may be impacted.
  
  命令(输入 m 获取帮助)：n
  Partition type:
     p   primary (0 primary, 0 extended, 4 free)
     e   extended
  Select (default p): p
  分区号 (1-4，默认 1)：1
  起始 扇区 (2048-104857599，默认为 2048)：
  将使用默认值 2048
  Last 扇区, +扇区 or +size{K,M,G} (2048-104857599，默认为 104857599)：
  将使用默认值 104857599
  分区 1 已设置为 Linux 类型，大小设为 50 GiB
  
  命令(输入 m 获取帮助)：w
  The partition table has been altered!
  
  Calling ioctl() to re-read partition table.
  正在同步磁盘。

## 在不重新启动机器的情况下系统能够识别这些分区
[root@docker ~]# partprobe

## 修改分区类型为8e，LVM所要求的类型
[root@docker ~]# fdisk /dev/sdb
  The device presents a logical sector size that is smaller than
  the physical sector size. Aligning to a physical sector (or optimal
  I/O) size boundary is recommended, or performance may be impacted.
  欢迎使用 fdisk (util-linux 2.23.2)。
  
  更改将停留在内存中，直到您决定将更改写入磁盘。
  使用写入命令前请三思。
  
  
  命令(输入 m 获取帮助)：t
  已选择分区 1
  Hex 代码(输入 L 列出所有代码)：8e
  已将分区“Linux”的类型更改为“Linux LVM”
  
  命令(输入 m 获取帮助)：p
  
  磁盘 /dev/sdb：53.7 GB, 53687091200 字节，104857600 个扇区
  Units = 扇区 of 1 * 512 = 512 bytes
  扇区大小(逻辑/物理)：512 字节 / 4096 字节
  I/O 大小(最小/最佳)：4096 字节 / 4096 字节
  磁盘标签类型：dos
  磁盘标识符：0x82abadc8
  
     设备 Boot      Start         End      Blocks   Id  System
  /dev/sdb1            2048   104857599    52427776   8e  Linux LVM
  
  命令(输入 m 获取帮助)：w
  The partition table has been altered!
  
  Calling ioctl() to re-read partition table.
  正在同步磁盘。
```

#### 2.PV阶段
```bash
## 创建PV
[root@docker ~]# pvcreate /dev/sdb1
  Physical volume "/dev/sdb1" successfully created.
[root@docker ~]# pvs
  PV         VG   Fmt  Attr PSize   PFree
  /dev/sda2  rhel lvm2 a--  <63.00g   4.00m
  /dev/sdb1       lvm2 ---  <50.00g <50.00g
```

#### 3.VG阶段
```bash
## 创建VG
[root@docker ~]# vgcreate smvvg /dev/sdb1
  Volume group "smvvg" successfully created
[root@docker ~]# vgs
  VG    #PV #LV #SN Attr   VSize   VFree
  rhel    1   3   0 wz--n- <63.00g   4.00m    ## ===> 这个是之前就已经创建好的VG
  smvvg   1   0   0 wz--n- <50.00g <50.00g    ## ===> 这个是我们新创建的VG
```

#### 4.LV阶段
```bash
## 创建dockerlv，大小为20G
[root@docker ~]# lvcreate -L +20G -n dockerlv smvvg
  Logical volume "dockerlv" created.

## 创建dockerlv，大小为30G，结果提示空间不足了，只有7679个PE
[root@docker ~]# lvcreate -L +30G -n datalv smvvg
  Volume group "smvvg" has insufficient free space (7679 extents): 7680 required.

## 调整下参数，将剩余所有的PE都分给datalv
[root@docker ~]# lvcreate -l 7679 -n datalv smvvg
  Logical volume "datalv" created.
[root@docker ~]# lvs
  LV       VG    Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  home     rhel  -wi-ao----  30.99g
  root     rhel  -wi-ao----  30.00g
  swap     rhel  -wi-ao----   2.00g
  datalv   smvvg -wi-a----- <30.00g
  dockerlv smvvg -wi-a-----  20.00g

## 查看smvvg的分配情况
[root@docker ~]# vgdisplay
  --- Volume group ---
  VG Name               smvvg
  System ID
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  5
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                2
  Open LV               0
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <50.00 GiB
  PE Size               4.00 MiB
  Total PE              12799
  Alloc PE / Size       12799 / <50.00 GiB
  Free  PE / Size       0 / 0                                         ## ===> 剩余的PE已经没有了
  VG UUID               Q61SBH-CAsl-fHCv-dxIc-DpyP-smR6-Pzv4S8

  --- Volume group ---
  VG Name               rhel
  System ID
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  4
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                3
  Open LV               3
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <63.00 GiB
  PE Size               4.00 MiB
  Total PE              16127
  Alloc PE / Size       16126 / 62.99 GiB
  Free  PE / Size       1 / 4.00 MiB
  VG UUID               jg3xnD-V9A6-0cnt-M4Nq-kkPt-Agc4-fqKMQE
```

#### 5.格式化与挂载阶段
```bash
## 创建挂载点
[root@docker ~]# mkdir /docker
[root@docker ~]# mkdir /data
## 格式化文件系统，格式为ext4
[root@docker ~]# mkfs.ext4 /dev/smvvg/dockerlv
  mke2fs 1.42.9 (28-Dec-2013)
  文件系统标签=
  OS type: Linux
  块大小=4096 (log=2)
  分块大小=4096 (log=2)
  Stride=0 blocks, Stripe width=0 blocks
  1310720 inodes, 5242880 blocks
  262144 blocks (5.00%) reserved for the super user
  第一个数据块=0
  Maximum filesystem blocks=2153775104
  160 block groups
  32768 blocks per group, 32768 fragments per group
  8192 inodes per group
  Superblock backups stored on blocks:
  	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208,
  	4096000
  
  Allocating group tables: 完成
  正在写入inode表: 完成
  Creating journal (32768 blocks): 完成
  Writing superblocks and filesystem accounting information: 完成

[root@docker ~]# mkfs.ext4 /dev/smvvg/datalv
  mke2fs 1.42.9 (28-Dec-2013)
  文件系统标签=
  OS type: Linux
  块大小=4096 (log=2)
  分块大小=4096 (log=2)
  Stride=0 blocks, Stripe width=0 blocks
  1966080 inodes, 7863296 blocks
  393164 blocks (5.00%) reserved for the super user
  第一个数据块=0
  Maximum filesystem blocks=2155872256
  240 block groups
  32768 blocks per group, 32768 fragments per group
  8192 inodes per group
  Superblock backups stored on blocks:
  	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208,
  	4096000
  
  Allocating group tables: 完成
  正在写入inode表: 完成
  Creating journal (32768 blocks): 完成
  Writing superblocks and filesystem accounting information: 完成

## 挂载文件系统
[root@docker ~]# mount /dev/smvvg/dockerlv /docker/
[root@docker ~]# mount /dev/smvvg/datalv /data/

## 查看文件系统
[root@docker ~]# df -hl
  文件系统                    容量  已用  可用 已用% 挂载点
  /dev/mapper/rhel-root        30G  917M   30G    3% /
  devtmpfs                    908M     0  908M    0% /dev
  tmpfs                       918M     0  918M    0% /dev/shm
  tmpfs                       918M  8.5M  910M    1% /run
  tmpfs                       918M     0  918M    0% /sys/fs/cgroup
  /dev/sda1                  1014M  142M  873M   14% /boot
  /dev/mapper/rhel-home        31G   33M   31G    1% /home
  tmpfs                       184M     0  184M    0% /run/user/0
  /dev/mapper/smvvg-dockerlv   20G   45M   19G    1% /docker         ## ===> 新创建的文件系统
  /dev/mapper/smvvg-datalv     30G   45M   28G    1% /data           ## ===> 新创建的文件系统
[root@docker ~]# lsblk -f
  NAME               FSTYPE      LABEL UUID                                   MOUNTPOINT
  sda
  ├─sda1             xfs               89585070-cdd9-43e4-8686-3b8615bb6e35   /boot
  └─sda2             LVM2_member       Zd6tQD-UBa5-rUfI-1vLM-doLZ-sGd5-ncTKCR
    ├─rhel-root      xfs               b278c5c2-d16d-4cad-8806-758a1de40066   /
    ├─rhel-swap      swap              4917e592-fdc8-4bb4-bafe-5802974c2a8b   [SWAP]
    └─rhel-home      xfs               901677fa-2cd2-43c5-b136-6a8cc6363afa   /home
  sdb
  └─sdb1             LVM2_member       9rSDOl-V6MB-XM7V-UMMR-mCRB-ougf-FN7Uht
    ├─smvvg-dockerlv ext4              a95097e5-401d-4751-a973-d711473a77db   /docker    ## ===> 格式为ext4
    └─smvvg-datalv   ext4              b566c28f-e3eb-44f5-9c01-a0a0f11aec06   /data      ## ===> 格式为ext4
  sr0
```