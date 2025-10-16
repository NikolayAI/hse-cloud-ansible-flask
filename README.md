# hse-cloud-ansible-flask

1. Install packer on your machine
1. Clone repo
2. Set folder_id in ubuntu-nginx-flask.pkr.hcl
3. Set subnet_id in ubuntu-nginx-flask.pkr.hcl
4. Use command ```cd ./path/to/project/hse-cloud-ansible-flask```
5. Use command ```packer init ubuntu-nginx-flask.pkr.hcl```
6. Use command ```packer build ubuntu-nginx-flask.pkr.hcl```