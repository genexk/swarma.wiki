# Welcome to the swarmA wiki!

This project provides the ability to manage multiple Docker Swarm clusters with a central management tool. Unlike Docker Enterprise, Kubernates, or Openshift, which are centralized Container platforms for a single cluster, swarmA attempts to be a solution for those who want to remotely deploy smaller satellite clusters on IoT (Internet of Things) devices.

## Current status
```
Not ready
```
The project is at early experimental stage. The section will be updated once it is usable.

## Architecture of this project:
HTML/Javascript front end <-> API/Django REST framework <-> Ansible Playbooks/Swarm module <-> Docker Swarm clusters

## Core Features currently being worked on:
- [ ] WebUI
- [ ] simple logging
- [ ] Dynamic inventory
    - [ ] add and remove clusters/nodes
    - [ ] store cluster information: 
        - [x] roles: manager, worker, inactive(not in any Swarm cluster)
        - [ ] status: active/inactive, locked, down, some basic health info
        - [ ] tokens: manager/worker join-token, manager remote_addrs, unlock token
     - [ ] import inventory: CSV, etc.
- [x] Docker environment setup
- [x] get information from nodes/clusters (docker.swarm.info or docker node ls)
- [x] initialize Swarm: 
    - [x] user/ansible provided advertise_addr (always eth0 on GCE?) 
    - [x] best effort determination of advertise_addr
- [x] add/remove master/worker nodes
- [ ] promote/demote nodes
- [ ] lock/unlock nodes
- [ ] create/remove network (overlay)
- [ ] Application deployment
    - [ ] run/start/stop containers
    - [ ] run/start/stop services
    - [ ] scale, update

## Future goals:
- [ ] Git integration
- [ ] registry deployment
- [ ] authentication:
    - [ ] htpasswd, LDAP, AD, SSO
- [ ] Monitoring
    - [ ] determining KPIs
    - [ ] health status
    - [ ] real time/historical data

***
