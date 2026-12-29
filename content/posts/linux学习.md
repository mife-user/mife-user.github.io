---
title: 'Linux学习'
date: 2026-08-17T13:25:04+08:00
lastmod: 2026-12-29T13:25:04+08:00
draft: false
tags: ["linux"]
---

# 命令学习

## 简要

|指令|作用|
|:-:|:-:|
|ls|输出当前目录下的文件名称|
|tail -n 100 文件名|查看文件最后100行|
|tail -n +100 文件名|从第 100 行开始，一直显示到文件末尾|
|ls -l|看文件的基本信息|
|ls -lh|让格式人类易读|
|stat xxx|看xxx文件更多信息|
|tar -czvf xxx.tar.gz xxx|c:创建包，v:显示过程，f:指定输出文件名，z:gzip（均衡）,j:bzip2,J:xz(压缩率高)，x：解压|
|mv xxx/. yyy/ |将xxx下所有内容转移到yyy目录下，用*则不包含隐藏文件|
|free -h|查看当前主机内存。total总内存，used已使用，free空闲|
|ssh-keygen -p -f xxx|重新设置xxx密钥的密码，-p指修改私钥密码|
|ssh-keygen -t ed25519 -f xxx -C "yyy"|生成公钥和私钥，-t后指定密钥算法 -f后指定保存文件 -C备注|
|sshd -t|分析ssh语法（linux服务器上）|
## 程序

### 命令行启动
- 直接启动程序，占用当前终端
```bash
# 使用绝对路径
/path/to/your/program
# 或在程序所在目录下使用
./program
```
- 后台运行（&），终端不会占用
```bash
/path/to/your/program &
```
- 后台运行且不受终端关闭影响（nohup）
输出会重定向到nohup.out文件（默认）
```bash
nohup /path/to/your/program > nohup.out 2>&1 &
```
### 作为系统服务管理（systemd）

- 创建服务文件：在 /etc/systemd/system/ 目录下创建一个 .service 文件
```bash
[Unit]
Description=My Application Service
After=network.target

[Service]
ExecStart=/path/to/your/program
Restart=always
User=yourusername

[Install]
WantedBy=multi-user.target
```
- 启动和管理服务：使用 systemctl 命令来管理
```bash
# 重新加载systemd配置
sudo systemctl daemon-reload
# 设置开机自启
sudo systemctl enable myapp.service
# 立即启动服务
sudo systemctl start myapp.service
# 查看服务状态
sudo systemctl status myapp.service
```

### 停止程序

- 终止前台程序
```bash
ctrl+c
```
- 终止后台或未知PID的程序
```bash
ps aux | grep your_program_name
#或
pgrep -a your_program_name

# 优雅终止 (默认发送SIGTERM信号)
kill <PID>
# 强制终止 (发送SIGKILL信号，当正常kill无效时使用)
kill -9 <PID>

# 直接用名称，它们会匹配并终止所有同名进程
pkill your_program_name
# 强制终止
pkill -9 your_program_name

#终止所有与给定名称完全匹配的进程
killall your_program_name
```

## ls
```text
-rw-r--r-- 1 user group 1.2K Oct 26 10:00 example.txt
```
-rw-r--r--：权限。首字符 - 表示普通文件，d 表示目录。后续9位是所有者、组、其他人的读(r)/写(w)/执行(x)权限。

1：硬链接数。

user：所有者。

group：所属组。

1.2K：文件大小（-h 生效时）。

Oct 26 10:00：最后修改时间。

example.txt：文件名。

## 服务器公钥设置

编写~/.ssh/authorized_keys,粘贴公钥

chmod 700 /root/.ssh 设置权限只有root能进

chmod 700 /root/.ssh/authorized_keys 只有root可以读写

检查配置/etc/ssh/sshd_config

启动PubkeyAuthentication yes(允许使用密钥登录)和AuthorizedKeysFile .ssh/authorized_keys(密钥位置)

sshd -t检查语法

systemctl restart ssh重启

systemctl status sshd检查状态

回到主机

在ssh配置中配置

Host xxx
  HostName 1.111.11.111
  User root
  IdentityFile xxx#密钥路径
  IdentitiesOnly yes#仅使用指定密钥验证

# 底层
## pdf

[pdf文件](/pdfs/zerodeplinuxcpphandbookv3.pdf)

## VFS

虚拟文件系统，linux内核的抽象层，用于用户空间的系统调用与底层具体文件系统之间。用于向上提供统一文件操作接口。向下屏蔽不同存储介质和文件系统差异。无论你操作的是本地硬盘上的 ext4、U 盘上的 FAT32、网络上的 NFS，还是内存里的 proc/sysfs 伪文件系统，甚至是 /dev/ 下的硬件设备节点，用户程序都只需要调用同一套 open()、read()、write()、ioctl() 系统调用——这正是 Unix/Linux“一切皆文件”能够落地的底层基石。

相关类型定义：

|对象|结构体|作用|
|:--:|:--:|:--:|
|超级块|struct super_block|代表一个已挂载的文件系统实例（如某个 ext4 分区），记录块大小、总容量、挂载标志等全局元数据。|
|索引节点|struct inode|代表一个具体的文件实体，保存文件大小、权限、时间戳、数据块指针等元信息（注意：不包含文件名）。|
|目录项|struct dentry|代表路径中的一个组成部分（目录名或文件名），负责将文件名映射到对应的 inode，并缓存在内存中加速路径查找（dcache）。通过 d_parent 和 d_subdirs 构成内存中的目录树|
|文件对象|struct file|代表进程打开的一个文件实例，记录当前的读写偏移量（f_pos）、打开模式（只读/读写）以及操作函数表指针。|
|地址空间|struct address_space|随 inode 存在	VFS 与内存管理（Page Cache）的桥梁。inode->i_mapping 指向它，内部通过基数树（现代 Linux 4.20+ 内核已演进为 XArray i_pages）索引该文件缓存在内存中的所有物理页（struct page / folio）。|

![VFS-struct](/images/VFSj-stuct.webp)

简要讲解：

file相当于对文件的一个实例，保存相关处理信息，如路径，偏移量等，也许可以类似理解为go中openfile返回的对象。

VFS实现“多态”：

Linux的内核用的C，没有对象的类和继承，通过结构体嵌套**函数指针表**实现

调用ioctl或read等函数时：

1. 根据当前进程的文件描述符表，用fd找到对应的 struct file。
2. 取出其中的 file->f_op 指针。
3. 直接调用 file->f_op->unlocked_ioctl(...) 或 file->f_op->read(...)，把执行权交给底层驱动。

多态表：

1. struct super_operations（挂载在 super_block->s_op）
  - 负责文件系统级别的全局操作：分配/销毁 inode（alloc_inode）、将脏 inode 写回磁盘（write_inode）、同步整个文件系统（sync_fs）、获取文件系统状态（statfs）。

2. struct inode_operations（挂载在 inode->i_op）
  - 负责元数据与目录结构操作：在目录下查找文件（lookup）、创建文件（create）、建目录（mkdir）、创建硬/软链接（link/symlink）、重命名（rename）、修改属性（setattr）。

3. struct dentry_operations（挂载在 dentry->d_op）
  - 负责目录项的特殊行为：如网络文件系统（NFS）需要自定义 d_revalidate 检查缓存的路径在远端是否已失效，或者 FAT32 需要自定义大小写不敏感的 d_compare。

4. struct file_operations（挂载在 file->f_op）
  - 负责针对已打开文件的 I/O 与控制操作：open、release、read_iter、write_iter、llseek、mmap、poll、unlocked_ioctl。
  - 这也是设备驱动（如 /dev/fb0、/dev/dri/card0）接入 VFS 的核心入口：打开设备节点时，VFS 会把 file->f_op 替换成驱动注册的 file_operations，后续的 ioctl 和 mmap 就直接落入驱动代码



对指定路径文件进行读写：

```c
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int main(void) {
    const char *path = "/tmp/demo.txt";
    const char *msg = "Hello, VFS!\n";

    // 1. 改为 O_RDWR（可读可写）
    int fd = open(path, O_RDWR | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) {
        perror("open");
        return 1;
    }

    // 2. 写入数据（写完后，内核中 struct file 的偏移量 f_pos 停在文件末尾）
    if (write(fd, msg, strlen(msg)) == -1) {
        perror("write");
        close(fd);
        return 1;
    }

    // 3. 将偏移量 f_pos 重置到文件开头，否则 read() 会直接读到 EOF（返回 0）
    if (lseek(fd, 0, SEEK_SET) == -1) {
        perror("lseek");
        close(fd);
        return 1;
    }

    // 4. 读取数据（预留 1 字节给字符串结束符 '\0'）
    char buf[64];
    ssize_t n = read(fd, buf, sizeof(buf) - 1);
    if (n == -1) {
        perror("read");
        close(fd);
        return 1;
    }
    buf[n] = '\0'; // read() 只读原始字节，不会自动补 '\0'

    printf("读出 %zd 字节: %s", n, buf);

    // 5. 关闭文件描述符
    close(fd);
    return 0;
}
```
这样看就明白go语言的os相关函数了😋

文件系统：

ext4，XFS，NFS

伪文件系统：

proc，sysfs，tmpfs

设备驱动...

## Dcache and Page Cache

显然，如果每次open和read都去读磁盘，系统性能会很糟糕。VFS深度依赖两级内核缓存：

dcache（目录项缓存）和Page Cache（页缓存）

dacache将解析过的路径名和dentry缓存在哈希表中，其负缓存（Negative Dentry）--如果程序反复open一个不存在的文件，VFS会创建一个d_inode == NULL的负dentry缓存起来。（类似redis对缓存穿透）

Page Cache，其普通文件的read和write默认并不直接操作磁盘，而是通过inode->i_mapping读写Page Cache，读命中时直接copy_to_user()返回：写则先写入内存页并标记为Dirty（脏页），由内核回写线程异步刷盘（除非打开文件时指定了 O_DIRECT 绕过页缓存，或调用 fsync() 强制落盘）。