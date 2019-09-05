# Here Is Coin Installation Script

## Linux Server Install Ubuntu & Centos

### Download Source
`wget https://github.com/globalsmartasset/globalsmartasset/releases/download/3.1.0.0/Linux.zip`

### Install unzip package
`apt install unzip -y` 
`yum install unzip -y`

### Unzip File
`unzip Linux.zip`

### Permission Your Wallet
`chmod +x Linux/bin/*`

### Move your binary into bin folder
`mv Linux/bin/* /usr/local/bin`

### Remove Installation files
`rm -rf Linux*`

### Configure
`mkdir ~/.globalsmartasset`
`touch ~/.globalsmartasset/globalsmartasset.conf`

Now Write file With Your Favorite  Editor
`rpcuser=******`
`rpcpassword=**************`
`addnode=45.76.5.27`
`addnode=104.248.184.178`
`addnode=108.61.82.20`
`addnode=144.202.6.109`
`addnode=209.151.196.116`
`addnode=144.202.6.109`

### Now Run the daemon
`globalsmartassetd -daemon`
