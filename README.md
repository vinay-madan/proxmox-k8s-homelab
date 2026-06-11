Kubernetes on Proxmox — Setup Guide
1. Prep your network
Reserve a static IP range on your router. Keep DHCP to a low range (e.g. 192.168.1.2–99) so you can statically assign IPs like 192.168.1.100+ to your VMs.

2. Create 3 VMs in Proxmox
Download Ubuntu Server 26.04 LTS ISO into Proxmox, then create VMs via the shell:
Master node (more resources):
bash qm create 191 \
  --name k8s-master \
  --agent 1 --balloon 0 \
  --cores 4 --sockets 1 --cpu host \
  --memory 4096 --numa 0 \
  --scsihw virtio-scsi-single \
  --net0 virtio,bridge=vmbr0,firewall=1 \
  --ide2 local:iso/ubuntu-26.04-live-server-amd64.iso,media=cdrom \
  --boot "order=scsi0;ide2;net0" \
  --scsi0 local-lvm:50,discard=on,iothread=1,ssd=1
Worker nodes (repeat for 192/k8s-worker1 and 193/k8s-worker2, using --cores 2 --memory 2048).

3. Install Ubuntu on each VM
Start each VM, go through the Ubuntu installer, set a hostname and static IP for each one.

4. Initial setup on all 3 nodes
Use tmux with synchronize-panes to run commands on all 3 simultaneously:
bash sudo apt update && sudo apt upgrade -y
sudo reboot
sudo apt install qemu-guest-agent -y
Disable swap (required for kubelet):
bash sudo swapoff -a
sudo nano /etc/fstab   # comment out the swap.img line

5. Load kernel modules on all nodes
bash cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
Set sysctl params:
bash cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system

6. Install containerd on all nodes
bash sudo apt install containerd -y
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd

7. Install Kubernetes components on all nodes
bash sudo apt update && sudo apt install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
Optional reboot before initialising:
bash sudo reboot

8. Initialise the cluster — master node only
bash sudo kubeadm init --pod-network-cidr=10.244.0.0/16
Configure kubectl for your user:
bash mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
Install Flannel CNI:
bash kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml

9. Join worker nodes
Copy the kubeadm join command output from step 8 and run it on each worker:
bash sudo kubeadm join <master-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
If the token expires (24h limit), regenerate it on master:
bash kubeadm token create --print-join-command
Verify all nodes are up on master:
bash kubectl get nodes

10. Add MetalLB for LoadBalancer support (optional but recommended)
bash kubectl edit configmap -n kube-system kube-proxy
####set strictARP: true under ipvs section

kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.9/config/manifests/metallb-native.yaml
kubectl get pods -n metallb-system
Create proxmox-ip-pool.yaml and apply it (adjust IPs to your network):
yaml apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: my-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.1.240-192.168.1.245
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: layer2-advert
  namespace: metallb-system
spec:
  ipAddressPools:
  - my-pool
bash kubectl apply -f proxmox-ip-pool.yaml

11. Test with nginx
bash kubectl apply -f nginx-test.yaml
kubectl get svc nginx-service
Visit the external IP in your browser — you should see the nginx welcome page. Your cluster is ready. 🎉