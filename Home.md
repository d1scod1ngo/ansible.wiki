# Welcome to the ansible wiki!

## Example CMD

Command can be run as a user with sudo rights
`ansible-playbook updateubuntu.yml --ask-sudo-pass`

By adding the -k the users ssh password will be promoted for. Use if SSH keys are not set up
`ansible-playbook -k updateubuntu.yml --ask-sudo-pass`

List hosts 
`ansible all --list-hosts`