
* Copy
  $ ansible atlanta -m copy -a "src=/etc/hosts dest=/tmp/hosts"

* File handling
  $ ansible webservers -m file -a "dest=/srv/foo/a.txt mode=600"
  $ ansible webservers -m file -a "dest=/srv/foo/b.txt mode=600 owner=mdehaan group=mdehaan"
  $ ansible webservers -m file -a "dest=/path/to/c mode=755 owner=mdehaan group=mdehaan state=directory"

* delete directories (recursively) and delete files:
  $ ansible webservers -m file -a "dest=/path/to/c state=absent"

* Sudo 권한으로 설치
  ansible webservers -m yum -a "name=git state=present" -b

* git clone from github
  ansible webservers -m git -a "repo=https://github.com/SungchulKm/Hello-World.git dest=/home/ec2-user/myapp version=HEAD"

* Windows Setup
  1. Winrm 설치
     sudo pip install "pywinrm>=0.1.1"
     
     또는
     sudo apt-get install python-winrm

     

  2. Active Directory Support
     sudo yum -y install python-devel krb5-devel krb5-libs krb5-workstation
     sudo pip install kerberos requests_kerberos
     => gcc가 설치 안되어 있는 경우,
        sudo yum install gcc

     /etc/krb5.conf 에 도메인 추가
     [realms]

     MY.DOMAIN.COM = {
      kdc = domain-controller1.my.domain.com
      kdc = domain-controller2.my.domain.com
    }
