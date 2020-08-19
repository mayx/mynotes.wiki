I've just installed Ubuntu 20.04 Desktop on my new laptop. Here's what I did to run the containerized version of hpcc platform on it.

1. Install docker engine:
`
sudo snap install docker
`
2. Install microk8s:
`
sudo snap install microk8s --classic
`
3. Make microk8s more convenient to use:


`
sudo usermod -a -G microk8s $USER
sudo chown -f -R $USER ~/.kube
su - $USER

`
Add the following to ~/.bashrc
`
alias k="microk8s kubectl"
alias h="microk8s helm"
alias m="microk8s"
`

Then
`
source ~/.bashrc
`

4. Enable needed modules:

`
`