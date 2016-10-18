- 安装nfs-common

```bash
sudo apt-get install nfs-common
```
- 挂nas

```bash
sudo mount -t nfs -o rw 192.168.200.89:/volume1/LINUXNFS /mnt/nas
```
若报错，重启后继续

- 安装supervisor

```bash
sudo pip install supervisor
若没有pip则：
sudo apt-get install python-pip
sudo pip install -r /mnt/nas/downloader_cluster/test/requirements.txt
mkdir -p ~/supervisor/logs ~/supervisor/conf
cd supervisor/
scp pi@192.168.121.160:~/supervisor/conf/image_convert.ini ~/supervisor/conf/
scp pi@192.168.121.160:~/supervisor/supervisord.conf ~/supervisor/
```

- 启动supervisor

```bash
supervisord
```

- 查看supervisor状态

```bash
supervisorctl status
如下显示：
image_convert                    RUNNING   pid 11114, uptime 0:00:03
```