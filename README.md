# Android bpf

使用ebpf uprobe 分析运行在容器中的安卓

## Install

```bash
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3 get-pip.py
pip3 install docker

sudo apt-get install -y bpfcc-tools libbpfcc libbpfcc-dev xz-utils linux-headers-$(uname -r)

python3 android-bpfcc -c docker_names -u uid -s android_dlopen_ext
```

## other

关闭限制，解决符号找不到

```bash
echo 0 > /proc/sys/kernel/kptr_restrict

```

查看支持的 trace 函数

```bash
cat /sys/kernel/debug/tracing/available_filter_functions
```

