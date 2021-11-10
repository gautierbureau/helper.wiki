``` bash
$> wget http://vault.centos.org/6.10/updates/x86_64/Packages/ca-certificates-2020.2.41-65.1.el6_10.noarch.rpm --no-check-certificate
$> rpm -U ca-certificates-2020.2.41-65.1.el6_10.noarch.rpm

$> docker run -it --cap-add=SYS_PTRACE --security-opt seccomp=unconfined --security-opt apparmor=unconfined 

$> docker run -it -u "$(id -u):$(id -g)" -v 

$> useradd -l -m -d /home/gautier --user-group gautier
$> usermod -u 1111111 gautier
$> groupmod -o -g 1111111 gautier
```