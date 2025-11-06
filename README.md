# foundation

## 项目概述

本项目包含两个核心组件：
- **trans-agent**: 代理服务，负责处理AI模型推送请求
- **trans-core**: 核心传输服务，基于RDMA技术实现高性能数据传输

## 部署说明

### 1. 前置要求

- Linux操作系统（推荐CentOS 7+或Ubuntu 18.04+）
- RDMA网卡（如Mellanox ConnectX系列）
- systemd服务管理器
- 足够的磁盘空间用于模型存储

### 2. 文件部署

#### trans-agent 部署
```bash
# 复制可执行文件
sudo cp agent/trans-agent /usr/bin/
sudo chmod +x /usr/bin/trans-agent

# 创建配置目录
sudo mkdir -p /etc/trans-agent

# 复制配置文件
sudo cp agent/agent.yaml /etc/trans-agent/

# 复制systemd服务文件
sudo cp agent/trans-agent.service /etc/systemd/system/
```

#### trans-core 部署
```bash
# 复制可执行文件
sudo cp server/trans_core /usr/bin/
sudo chmod +x /usr/bin/trans_core

# 创建配置目录
sudo mkdir -p /etc/trans-core

# 复制配置文件
sudo cp server/server.yaml /etc/trans-core/

# 复制systemd服务文件
sudo cp server/trans-core.service /etc/systemd/system/
```

### 3. 配置说明

#### trans-agent 配置 (agent.yaml)
```yaml
local_url: /ai-model/push_req    # 监听路径
local_port: 18888                # 监听端口
notify_url: http://10.208.63.11:8888/api/v1/transcore/notify  # 通知URL
log_path: /var/log/trans/trans-agent.log  # 日志路径
auth: 0                          # 身份认证开关 (0=关闭, 1=开启)
```

#### trans-core 配置 (server.yaml)
```yaml
WorkMode: 2                      # 工作模式 (2=全双工)
Auth: 0                          # 身份认证开关
Interface: mlx5_2                # RDMA网卡接口
LocalMgmtPort: 18500             # 本地管理端口
RemoteLinkPort: 18505            # 建链端口
Gidx: 3                          # RDMA GID索引
IbPort: 1                        # InfiniBand端口
MTU: 4096                        # MTU大小
BlockSize: 64M                   # 块大小
SavePath: /data                  # 模型保存路径
LogPath: /var/log/trans/trans-core.log  # 日志路径
```

### 4. 目录和权限设置

```bash
# 创建日志目录
sudo mkdir -p /var/log/trans

# 创建数据存储目录
sudo mkdir -p /data

# 设置目录权限
sudo chown -R root:root /var/log/trans
sudo chown -R root:root /data
```

### 5. systemctl 服务初始化

#### 重新加载systemd配置
```bash
sudo systemctl daemon-reload
```

#### 启动服务
```bash
# 启动trans-agent服务
sudo systemctl start trans-agent

# 启动trans-core服务
sudo systemctl start trans-core
```

#### 设置开机自启
```bash
sudo systemctl enable trans-agent
sudo systemctl enable trans-core
```

#### 检查服务状态
```bash
sudo systemctl status trans-agent
sudo systemctl status trans-core
```

### 6. 服务管理命令

#### 查看服务状态
```bash
sudo systemctl status trans-agent
sudo systemctl status trans-core
```

#### 重启服务
```bash
sudo systemctl restart trans-agent
sudo systemctl restart trans-core
```

#### 停止服务
```bash
sudo systemctl stop trans-agent
sudo systemctl stop trans-core
```

#### 查看服务日志
```bash
# 查看trans-agent日志
sudo journalctl -u trans-agent -f

# 查看trans-core日志
sudo journalctl -u trans-core -f

# 查看文件日志
sudo tail -f /var/log/trans/trans-agent.log
sudo tail -f /var/log/trans/trans-core.log
```

### 7. 验证部署

#### 检查进程是否运行
```bash
ps aux | grep trans-agent
ps aux | grep trans_core
```

#### 检查端口监听
```bash
# 检查trans-agent端口
netstat -tlnp | grep 18888

# 检查trans-core端口
netstat -tlnp | grep 18500
netstat -tlnp | grep 18505
```

### 8. 故障排除

#### 常见问题
1. **服务启动失败**: 检查配置文件路径和权限
2. **端口被占用**: 修改配置文件中的端口号
3. **RDMA网卡问题**: 确认网卡驱动和配置正确
4. **权限问题**: 确保所有文件和目录有正确的所有权和权限

#### 日志检查
如果服务无法启动，首先检查日志文件：
```bash
sudo tail -100 /var/log/trans/trans-agent.log
sudo tail -100 /var/log/trans/trans-core.log
```

## 注意事项

1. 确保RDMA网卡正确配置并启用
2. 根据实际网络环境调整配置文件中的IP地址和端口
3. 定期检查日志文件以监控服务运行状态
4. 确保有足够的磁盘空间用于模型存储
5. 在生产环境中建议启用身份认证功能
