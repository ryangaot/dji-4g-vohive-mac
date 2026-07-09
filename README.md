# dji-4g-vohive-mac
大疆一代4G模块魔改eSIM智能短信网关指南
# 大疆一代4G模块搭建eSIM智能短信网关全栈指南

大疆一代4G模块内部搭载移远 EG25-G 芯片 。通过重写其 USB 标识（VID/PID），可将其变更为标准的移远官方 EC25 身份 。配合 Mac (Apple Silicon) 运行 QEMU 虚拟机部署 Ubuntu 环境及 VoHive 短信网关服务 ，可实现免插卡的 eSIM 实体转接卡（如 5ber、Estk.me）短信网关托管与自动化接收通知。

---

## 一、 准备工作

### 1. 硬件要求

* 
**宿主机：** Mac 电脑（Apple Silicon 芯片） 。


* 
**通信模块：** 大疆1代4G模块（USB-A 接口）及连接线 。


* **SIM卡：** 已写入 Profile 的 eSIM 实体转接卡。

### 2. 环境依赖安装

在 Mac 本地终端执行以下命令，安装 QEMU 虚拟机组件与密码加密依赖 ：

```bash
brew install qemu
pip3 install bcrypt

```

### 3. 下载系统镜像

获取官方 Ubuntu 24.04 ARM64 Live Server 镜像 ：

```bash
curl -Lo ~/Downloads/ubuntu-24.04.4-live-server-arm64.iso \
https://cdimage.ubuntu.com/releases/24.04/release/ubuntu-24.04.4-live-server-arm64.iso

```

---

## 二、 虚拟机无人值守安装 (Cloud-init)

### 1. 生成密码哈希

在 Mac 终端运行以下命令，生成系统用户的加密密码哈希（此处以密码 `dji` 为例） ：

```bash
python3 -c "import bcrypt; h=bcrypt.hashpw(b'dji',bcrypt.gensalt(12)); print(h.decode())"

```

预期输出哈希字符串：`$2b$12$8dI6TJkoUW7jWtsTiwe0eeBkl04POpXbKIhrYQUKacc7vA1mI7qYu` 

### 2. 创建自动化配置文件

在 Mac 本地创建临时目录，并写入严格对齐的 cloud-init 元数据与用户数据配置（采用标准 2 空格缩进） ：

```bash
mkdir -p /tmp/cidata

# 1. 写入元数据 (meta-data)
cat > /tmp/cidata/meta-data << 'EOF'
instance-id: dji-server-vm
local-hostname: dji-vm
EOF

# 2. 写入用户配置 (user-data)，请将下面的 authorized-keys 替换为您真实的 Mac 公钥
cat > /tmp/cidata/user-data << 'USERDATA'
#cloud-config
autoinstall:
  version: 1
  identity:
    hostname: dji-vm
    username: dji
    password: "$2b$12$8dI6TJkoUW7jWtsTiwe0eeBkl04POpXbKIhrYQUKacc7vA1mI7qYu"
  ssh:
    install-server: true
    allow-pw: true
    authorized-keys:
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILpIFeS7yNF97Ur1Ddd7snt+EgAkpVYBLvTS1rv2mIFp ubuntu-vm
  storage:
    layout:
      name: lvm
  late-commands:
    - echo 'dji ALL=(ALL) NOPASSWD:ALL' > /target/etc/sudoers.d/dji
    - sed -i 's/^PasswordAuthentication.*/PasswordAuthentication yes/' /target/etc/ssh/sshd_config
USERDATA

```

(注：上述配置中，系统主机名、登录用户名均设置为 `dji` ；并通过 `late-commands` 在安装后期自动写入免密 sudo 权限并开启 SSH 密码认证 。)

### 3. 压制配置镜像并引导安装

将配置目录打包为卷标为 `CIDATA` 的 ISO 镜像 ，创建虚拟磁盘 ，并引导 QEMU 启动 （内存配置调整为高效的 1G）：

```bash
# 打包配置镜像（大小写敏感）
hdiutil makehybrid -iso -joliet -iso-volume-name CIDATA -joliet-volume-name CIDATA -default-volume-name CIDATA -o /tmp/cidata.iso /tmp/cidata/

# 创建 20G 磁盘空间
qemu-img create -f qcow2 ~/VM/vohive-vm/disk.qcow2 20G

# 查找 Mac 本地环境中的 UEFI 固件路径
UEFI=$(find /opt/homebrew /Applications/UTM.app -name "edk2-aarch64-code.fd" | head -1)

# 引导自动安装
OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES qemu-system-aarch64 \
-M virt,highmem=on -cpu host -accel hvf \
-smp 2 -m 1G -bios "$UEFI" \
-drive file=~/VM/vohive-vm/disk.qcow2,if=virtio,format=qcow2,id=system \
-drive file=~/Downloads/ubuntu-24.04.4-live-server-arm64.iso,if=virtio,format=raw,media=cdrom,id=install \
-drive file=/tmp/cidata.iso,if=virtio,format=raw,media=cdrom,id=cidata \
-nic user,model=virtio-net-pci \
-device virtio-gpu-pci -device virtio-rng-pci \
-nographic

```

> 
> **安装备注：** 终端界面若提示 `Continue with autoinstall?`，输入 `yes` 并回车 。安装全自动化进行，完成后按下快捷键 `Ctrl + A` 再按 `X` 退出当前 QEMU 窗口 。
> 
> 

---

## 三、 正常引导与虚拟环境配置

### 1. 正常启动虚拟机（卸载安装盘镜像，保持 1G 内存）

在此阶段，必须移除安装系统的 Ubuntu 镜像及 cidata 镜像驱动 ，同时将虚拟机的 SSH 22 端口和 Web 7575 端口静态映射至 Mac 宿主机本地 ：

```bash
qemu-system-aarch64 \
-M virt,highmem=on -cpu host -accel hvf \
-smp 2 -m 1G -bios "$UEFI" \
-drive file=~/VM/vohive-vm/disk.qcow2,if=virtio,format=qcow2,id=system \
-nic user,model=virtio-net-pci,hostfwd=tcp::2222-:22,hostfwd=tcp::7575-:7575 \
-device virtio-gpu-pci -device virtio-rng-pci \
-display none -daemonize

```

### 2. 连接虚拟机并安装环境依赖包

通过 Mac 本地映射的 2222 端口建立 SSH 连接 ：

```bash
ssh -p 2222 dji@localhost

```

成功登录虚拟机后，更新系统软件源并打包安装依赖包 ：

```bash
# 修复并确保 SSH 配置文件权限正确
sudo sed -i 's/^#*PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config
sudo sed -i 's/^#*PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
sudo systemctl restart ssh

# 安装工具链与运行环境
sudo apt-get update
sudo apt-get install -y qemu-guest-agent net-tools curl p7zip-full screen minicom usbutils socat git make golang-go nodejs npm upx-ucl

```

---

## 四、 USB 硬件直通与通信模块身份改写

### 1. 识别大疆模块的原始参数

将大疆 4G 模块通过转接线接入 Mac，在 Mac 宿主机终端中查看其 USB 硬件参数 ：

```bash
system_profiler SPUSBDataType | grep -A10 "EG25|BAIWANG"

```

原始大疆身份标识对应的参数通常为：`vendorid=0x2ca3, productid=0x4006` 。

### 2. 在 QEMU 中配置硬件直通

关闭虚拟机，在 QEMU 启动参数中追加 USB 直通挂载（注意：`qemu-xhci` 的声明顺序必须在 `usb-host` 之前） ：

```text
-device qemu-xhci,id=xhci \
-device usb-host,bus=xhci.0,vendorid=0x2ca3,productid=0x4006

```

### 3. 向模块串口发送 AT 指令变更底层配置

重新启动虚拟机并建立 SSH 连接，通过虚拟机内的串口向模块发送 AT 指令 ：

```bash
# 强制加载 option 驱动并绑定大疆原始 PID/VID
sudo modprobe option
echo 2ca3 4006 | sudo tee /sys/bus/usb-serial/drivers/option1/new_id

# 向 AT 串口发送身份转换配置指令（将身份转换为移远官方标准的 2c7c:0125）
echo 'AT+QCFG="usbcfg",0x2C7C,0x0125,1,1,1,1,1,0,0' | sudo socat - /dev/ttyUSB2,crnl
# 重启 4G 模块使其物理生效
echo 'AT+CFUN=1,1' | sudo socat - /dev/ttyUSB2,crnl

```

修改完成后，该硬件在任何设备上均会被识别为移远 EC25 。彻底关闭虚拟机，将 QEMU 启动参数中的直通标识更新为新参数并重新开机 ：

```text
-device usb-host,bus=xhci.0,vendorid=0x2c7c,productid=0x0125

```

(注：如日后需恢复大疆原始身份，可在相同串口发送：`echo 'AT+QCFG="usbcfg",0x2CA3,0x4006,1,1,1,1,1,0,0' | sudo socat - /dev/ttyUSB2,crnl` )

---

## 五、 源码编译与部署 VoHive 服务

### 1. 克隆源码并构建前端工程

```bash
# 克隆源码并切换至工作目录
git clone https://github.com/wlzh/vohive.git /tmp/vohive-build
cd /tmp/vohive-build

# 编译打包前端 Web 静态资源
cd web && npm ci && npm run build && cd ..
rm -rf internal/web/dist && mkdir -p internal/web
cp -R web/dist internal/web/dist

```

### 2. 修复私有库依赖并执行 Go 编译

由于依赖库 `vowifi-go` 的限制，解绑并在 `go.mod` 中执行 `replace` 动态替换 ：

```bash
rm -f go.work
echo -e '\nreplace github.com/iniwex5/vowifi-go => /tmp/vowifi-go-stub' >> go.mod

# 编译适用于本地 Linux ARM64 架构的二进制文件
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 \
go build -trimpath -buildvcs=false \
-tags 'with_utls nomsgpack' \
-ldflags '-s -w' \
-o /tmp/vohive_arm64 ./cmd/vohive

```

### 3. 规范化部署与配置 Systemd 守护进程

```bash
# 移动程序文件至系统指定可执行路径
sudo mkdir -p /opt/vohive/{bin,config,data,logs}
sudo mv /tmp/vohive_arm64 /opt/vohive/bin/vohive
sudo chmod +x /opt/vohive/bin/vohive

# 创建配置文件（注意：当前版本 Web 前端鉴权仅支持明文存储）
sudo tee /opt/vohive/config/config.yaml << 'EOF'
server:
  port: ':7575'
web:
  username: 'admin'
  password: 'admin'
EOF

# 写入 Systemd 自动化服务描述文件
sudo tee /etc/systemd/system/vohive.service << 'EOF'
[Unit]
Description=VoHive Service
After=network-online.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/vohive
ExecStart=/opt/vohive/bin/vohive -c /opt/vohive/config/config.yaml
Restart=always
RestartSec=3
LimitNOFILE=1048576

[Install]
WantedBy=multi-user.target
EOF

# 重新加载配置并激活开机自启
sudo systemctl daemon-reload && sudo systemctl enable vohive && sudo systemctl start vohive

```

---

## 六、 进阶自动化：Telegram 短信转发守护进程

为了更优雅地实现后台监听，避免进程因终端关闭而退出，我们将 Python 转发脚本直接写成标准的 systemd 服务。

### 1. 建立脚本外置目录并写入源码

在虚拟机内创建 `/opt/vohive-forwarder` 目录：

```bash
sudo mkdir -p /opt/vohive-forwarder

```

使用 `sudo nano /opt/vohive-forwarder/forwarder.py` 建立文件并写入以下代码：

```python
import time
import requests
import logging

# ================= 配置区域 =================
VOHIVE_BASE_URL = "http://localhost:7575"  
VOHIVE_USER = "admin"                      
VOHIVE_PASS = "admin"                      

TG_BOT_TOKEN = "YOUR_TELEGRAM_BOT_TOKEN"   
TG_CHAT_ID = "YOUR_TELEGRAM_CHAT_ID"       
POLL_INTERVAL = 5                          
# ============================================

logging.basicConfig(level=logging.INFO, format="%(asctime)s - %(levelname)s - %(message)s")

class VoHiveForwarder:
    def __init__(self):
        self.session = requests.Session()
        self.already_forwarded = set()
        self.is_first_run = True

    def login(self):
        self.session.auth = (VOHIVE_USER, VOHIVE_PASS)

    def fetch_sms_list(self):
        url = f"{VOHIVE_BASE_URL}/api/sms"
        try:
            response = self.session.get(url, timeout=5)
            if response.status_code == 200:
                return response.json()
            return None
        except Exception as e:
            logging.error(f"连接 VoHive 失败: {e}")
            return None

    def send_to_telegram(self, sender, content, time_str):
        url = f"https://api.telegram.org/bot{TG_BOT_TOKEN}/sendMessage"
        text = (
            f"📩 **【eSIM 新短信】**\n"
            f"👤 **发件人:** `{sender}`\n"
            f"🕒 **时间:** {time_str}\n"
            f"📝 **内容:**\n"
            f"```{content}```"
        )
        payload = {"chat_id": TG_CHAT_ID, "text": text, "parse_mode": "MarkdownV2"}
        try:
            requests.post(url, json=payload, timeout=5)
        except Exception as e:
            logging.error(f"转发 TG 失败: {e}")

    def start_polling(self):
        self.login()
        while True:
            data = self.fetch_sms_list()
            sms_list = data.get("data", []) if isinstance(data, dict) else (data or [])
            if sms_list:
                for sms in reversed(sms_list):
                    sms_id = sms.get("id") or f"{sms.get('time')}_{sms.get('content')}"
                    if sms_id not in self.already_forwarded:
                        self.already_forwarded.add(sms_id)
                        if not self.is_first_run:
                            self.send_to_telegram(
                                sender=sms.get("sender", "未知"),
                                content=sms.get("content", ""),
                                time_str=sms.get("time", "未知")
                            )
            if self.is_first_run:
                self.is_first_run = False
            time.sleep(POLL_INTERVAL)

if __name__ == "__main__":
    VoHiveForwarder().start_polling()

```

### 2. 配置并运行转发服务守护进程

创建服务单元文件并注册启用：

```bash
sudo tee /etc/systemd/system/vohive-forwarder.service << 'EOF'
[Unit]
Description=VoHive Telegram Forwarder Service
After=vohive.service

[Service]
Type=simple
User=root
ExecStart=/usr/bin/python3 /opt/vohive-forwarder/forwarder.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

# 激活并运行转发服务
sudo systemctl daemon-reload && sudo systemctl enable vohive-forwarder && sudo systemctl start vohive-forwarder

```

---

## 七、 系统校验清单与安全策略

### 1. 最终状态联调校验

* 
**Web 可访问性校验：** 在 Mac 宿主机浏览器中访问 `http://localhost:7575` ，应能正常进入 VoHive 登录控制面板。


* **硬件搜网校验：** 控制面板主页中的 `wwan0` 网卡接口状态应显示为“在线”，并能正确显示当前的蜂窝网络运营商及实时信号强度（dBm）。

### 2. 生产环境安全建议

由于当前版本 Web 前端鉴权仅支持明文存储 ，**严禁将 QEMU 映射出的 7575 端口直接通过 frp、DDNS 或公网 IP 暴露至不安全的公网环境**。如需执行跨网络远程查看，请务必在宿主机前端挂载带外部 Auth 加密的反向代理（如 Nginx），或通过建立异地组网私有通道（如 Tailscale、WireGuard）进行安全的局域网内回源访问。


---

## 鸣谢与参考资料

本方案在搭建与测试过程中，核心思路及技术细节主要参考了以下开源项目与视频教程，特此鸣谢：

* **开源项目：** [wlzh/dji-4g-vohive-mac](https://github.com/wlzh/dji-4g-vohive-mac) —— 提供了大疆4G模块在 macOS 环境下部署 VoHive 的核心技术方案。
* **视频教程：** [YouTube 实操教程](https://www.youtube.com/watch?v=PZRkoggXFco) —— 详细演示了 QEMU 虚拟机硬件直通与模块身份改写的完整流程。
