Welcome to the Kubernetes-Cluster-Installer-NonHA-CentOS7 wiki!

I'm just using this as an interim spot for a node that runs crio till I figure out how to incorporate it into the repository

# CENTOS 7 SPECIFIC CRIO - K8s installation using kubeadm
rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
yum install -y https://www.elrepo.org/elrepo-release-7.el7.elrepo.noarch.rpm
yum --enablerepo=elrepo-kernel install -y kernel-ml
grub2-set-default 0
grub2-mkconfig -o /boot/grub2/grub.cfg
shutdown -r now
# Common section end

yum update -y
modprobe br_netfilter
lsmod | grep br_netfilter
modprobe overlay

cat <<EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl --system

update-alternatives --set iptables /usr/sbin/iptables-legacy
firewall-cmd --permanent --add-port=6443/tcp
firewall-cmd --permanent --add-port=6783/tcp
firewall-cmd --permanent --add-port=6783-6784/udp
firewall-cmd --permanent --add-port=2379-2380/tcp
firewall-cmd --permanent --add-port=10250-10252/tcp
firewall-cmd --permanent --add-port=30000-32767/tcp
firewall-cmd --reload

# Set up required sysctl params, these persist across reboots.
cat > /etc/sysctl.d/99-kubernetes-cri.conf <<EOF
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

sysctl --system

# Match crio version with your existing k8s cluster version else go with latest
curl -L -o /etc/yum.repos.d/devel:kubic:libcontainers:stable.repo https://download.opensuse.org/repositories/devel:kubic:libcontainers:stable/CentOS_7/devel:kubic:libcontainers:stable.repo
curl -L -o /etc/yum.repos.d/devel:kubic:libcontainers:stable:cri-o:1.16.repo https://download.opensuse.org/repositories/devel:kubic:libcontainers:stable:cri-o:1.16/CentOS_7/devel:kubic:libcontainers:stable:cri-o:1.16.repo

yum install -y cri-o

# Add insecure registries to /etc/containers/registries.conf
systemctl daemon-reload
systemctl enable --now crio

cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-\$basearch
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
exclude=kubelet kubeadm kubectl
EOF

# Set SELinux in permissive mode (effectively disabling it)
setenforce 0
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

#Match versions of three components with existing cluster installation or match it with above crio version
yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes

# In /etc/sysconfig/kubelet
# KUBELET_EXTRA_ARGS=--feature-gates="AllAlpha=false,RunAsGroup=true" --container-runtime=remote --cgroup-driver=systemd --container-runtime-endpoint='unix:///var/run/crio/crio.sock' --runtime-request-timeout=5m --node-labels=containerRuntime=crio

systemctl enable --now kubelet

# Use kubeadm init for master and kubeadm join for worker nodes
# Depending on your network plugin choice you may need to pass args kubeadm init.