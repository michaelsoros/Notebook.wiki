[Source link](https://winscp.net/eng/docs/guide_windows_openssh_server#installing_sftp_ssh_server)

* Install "OpenSSH for Windows" on the server
* Install sshd and ssh-agent services

    ` cd OpenSSH directory `

    `powershell.exe -ExecutionPolicy Bypass -File install-sshd.ps1 `

    `New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH SSH Server' -Enabled True -Direction Inbound -Protocol TCP - 
     Action Allow -LocalPort 22`

* Go to Services and start OpenSSH service
* Use PuttyGen to generate a key pair and paste the public key into the server's ~/.ssh/authorized_keys, make sure it ends up on one line
* ssh-add the private key <ssh-add ~/.ssh/privateKey>
* Add the private key in WinSCP and putty



