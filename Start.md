# Get Start
In order to successfully run the H-Container docker migration experiment, please follow the instructions below. We provided three different experiments. 
1. Pre-requisites (Current Page)
2. [[Hello World Docker| Hello World Docker]]
3. [[Redis Server Docker | Redis Server Docker]]
4. [[Nginx Server Docker | Nginx Server Docker]]

## Pre-requisites

1. Recommended Systems/AMIs: Linux 4.15.0-1043-aws #45-Ubuntu 18.04 LTS **x86_64** and **aarch64**  **Note: For Ubuntu 20.04 LTS user, the pre-requites packege of CRIU-HET is different, please following this** [Here](https://github.com/systems-nuts/criu-het/wiki/CRIUHET-Installation) 

2. Inorder to migrate in AWS machines, both of your machines need to have ssh-keygen setup. Since it is impossible to login to your AWS machine without public key. AWS will give you a public key, but in order to run the script successfully, higtly recomand user to set up ssh-keygen in your machines.
```bash
$ssh-keygen # keep default storage place, just keep click 'return' until done.  
#copy the content of ~/.ssh/id_rsa.pub to another machine ～/.ssh/authorizedi_keys
```

3. **The config.sh script will help you to do all following set-ups, with -i flag, it will compile and install criu.** The Script and more detail you can find in [here](https://github.com/systems-nuts/hcontainer-tutorial/blob/master/config.sh)
```bash
$ ./config.sh 
or
$ ./config.sh -i 
``` 

4. Install Docker (version 18.09). **Note: Docker version in both machine should be identical**
```bash
#x86
sudo add-apt-repository \
		    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   		    $(lsb_release -cs) \
   		    stable"
#ARM
sudo add-apt-repository \
            	    "deb [arch=arm64] https://download.docker.com/linux/ubuntu \
   	   	    $(lsb_release -cs) \
   	            stable"
	    
	    
sudo apt-get update
sudo apt-get install docker-ce=5:18.09.6~3-0~ubuntu-bionic docker-ce-cli=5:18.09.6~3-0~ubuntu-bionic containerd.io -y
```

5. Verify Docker is installed correctly by running the hello-world image. (Offical instruction from Docker).
```bash
$ sudo docker run hello-world 
```

6. Turn on the Docker experimental feature and add the following (if daemon.json file does not exist, create it):
```bash
vim /etc/docker/daemon.json (docker daemon configration file)

{
	"experimental": true
}
```
7. Restart Docker
```bash
service docker restart
```
8. Place/install the following repositories in a different directory on your machine:

	a. CRIU (criu.org)
	
	i. Install CRIU dependendies:
	```bash
	$ sudo apt-get update && sudo apt-get install -y protobuf-c-compiler libprotobuf-c0-dev protobuf-compiler gcc build-essential bsdmainutils python git-core asciidoc make htop git curl supervisor cgroup-lite libapparmor-dev libseccomp-dev libprotobuf-dev libprotobuf-c0-dev protobuf-c-compiler protobuf-compiler python-protobuf libnl-3-dev libcap-dev libaio-dev apparmor libnet1-dev
	```
	ii. Clone the h-containers CRIU fork (version heterogeneous-simplified GitID: 4f92d4ad):
	```bash
	$ git clone https://github.com/systems-nuts/criu-het.git
	```
		
	iii. Move to the heterogeneous-simplified branch 
	```bash
	$ git checkout heterogeneous-simplified
	```
		
	iv: Make CRIU (Please also see the README file inside the criu repository):
	```bash
	cd criu-het # (if not already there)
	make
	make install
	```

	b. *popcorn-compiler* (branch: criu) - If you want to use Popcorn Compiler (harder)
	
	(Please see popcorn-compiler/README for machine prerequisites)
	
	(Please see popcorn-compiler/INSTALL for toolchain installation instructions)
	
	```bash
	$ git clone  https://github.com/systems-nuts/popcorn-compiler.git
	$ git checkout criu
	```

