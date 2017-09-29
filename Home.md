This project helps to create an environment for experiments with Ansible.
The vagrant script in this project will start 2 virtual machines master and slave.
One can connect to master with ssh and experiment, controlling the slave.


1. install vagrant if not installed
2. start the virtual machines master, slave: <br> 
`vagrant up`
3. connect to master via ssh. Password is "vagrant" <br>
`vagrant ssh master`
4. control master from master <br>
`ansible local -m ping -u vagrant`
5. control slave from master <br>
`ansible slave -m ping -u vagrant`
6. control all machines <br>
`ansible all -m ping -u vagrant`


