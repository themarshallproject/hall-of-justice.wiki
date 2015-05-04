Deploying to Amazon EC2 using unusable is a new world for me, but since this project has Vagrant/Ansible for development, the playbooks should be usable for deployment. 


## Pointers & Guides

Follow the [Ansible Amazon Web Services Guide](http://docs.ansible.com/guide_aws.html).

Probably use the [ec2.py](https://raw.githubusercontent.com/ansible/ansible/devel/plugins/inventory/ec2.py), the EC2 external inventory script, and [ec2.ini](https://raw.githubusercontent.com/ansible/ansible/devel/plugins/inventory/ec2.ini) to create a dynamic inventory.

Could use [Vault](http://docs.ansible.com/playbooks_vault.html) to create encrypted deploy playbook that could be shared (not in Github).

## Project notes

The project consists of 3 machines, the `db`, `search`, and `site`. In production, we will probably have existing resources for the database and search appliances, so the `site` is probably the only thing we need to provision.

  - RDS for db: **don't use** Ansible
  - existing Elasticsearch box for search: **don't use** Ansible
  - site: **use Ansible**