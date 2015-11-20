# Deploy


##Tools

- Fabric 
	- [Fabric 1.4 documentation](http://docs.fabfile.org/en/1.4.0/index.html)
	- [Fabric 中文版文档](http://fabric-docs-cn.readthedocs.org/zh_CN/latest/index.html)
- pexpect
	- [pexpect 2.4 documentation](http://www.bx.psu.edu/~nate/pexpect/pexpect.html)
- execnet
	- [execnet: Distributed Python deployment and communication](http://codespeak.net/execnet/index.html)

- Paramiko
	- [A Python implementation of SSHv2.](http://docs.paramiko.org/en/1.16/index.html)
- pssh
	- [pssh 2.3.2](https://pypi.python.org/pypi/pssh/2.3.1)



## pexpect

Platform: *nix



###Problems

1. Can't ensure command execute completely






>paramiko 提供了基本的ssh操作。
fabric 封装了paramiko以后提供了更多的高级功能，加入host管理等。用来做自动化管理很方便。
pexpect 是expect的一个ptython实现，提供了交互式的操作方式。

>paramiko没用过，应该不如fabric好用。pexpect用了一些，可能跟我的侧重点不一样感觉很奇怪。

>如果做大批量机器的管理。我觉得还是用puppet比较好。ssh操作还是蛮危险的。

