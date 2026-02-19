encrypt
C:\Projects\ansible>docker run --rm -it -v C:\Projects\ansible:/workspace -w /workspace oowy/ansible:latest ansible-vault encrypt /workspace/create_file.yml

decrypt
C:\Projects\ansible>docker run --rm -it -v C:\Projects\ansible:/workspace -w /workspace oowy/ansible:latest ansible-vault decrypt /workspace/create_file.yml

tags
docker run --rm -it -v C:\Projects\ansible:/workspace -w /workspace oowy/ansible:latest ansible-playbook -i  /workspace/hosts.ini /workspace/create_file.yml --tags create

template
docker run --rm -it -v C:\Projects\ansible:/workspace -w /workspace oowy/ansible:latest ansible-playbook -i  /workspace/hosts.ini /workspace/template_example.yml

setup		
docker run --rm -it -v C:\Projects\ansible:/workspace -w /workspace oowy/ansible:latest ansible all -i /workspace/hosts.ini -m setup

ping
docker run --rm -it -v C:\Projects\ansible:/workspace -w /workspace oowy/ansible:latest ansible all -i /workspace/hosts.ini -m ping

list host
docker run --rm -it -v C:\Projects\ansible:/workspace -w /workspace oowy/ansible:latest ansible all -i /workspace/hosts.ini --list-hosts

inventory
docker run --rm -it -v C:\Projects\ansible:/workspace -w /workspace oowy/ansible:latest ansible-inventory all -i /workspace/hosts.ini --list

//folder myrole created
docker run --rm -it -v C:\Projects\ansible:/workspace -w /workspace oowy/ansible:latest ansible-galaxy init /workspace/myrole

//roles let you write modular, reusable automation
// calls the main.yml under the folder C:\Projects\ansible\myrole\defaults
docker run --rm -it -v C:\Projects\ansible:/workspace -w /workspace oowy/ansible:latest ansible-playbook /workspace/role_test.yml