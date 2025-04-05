# Installation
## Clone the Cloak Repository
```
git clone https://github.com/HavocFramework/Havoc.git
cd Havoc
```

## Install Dependencies
```
sudo apt install -y make mingw-w64 nasm
```

## Build Cloak
From the cloned repository folder
```
go build .
```

## Running Cloak
```
./cloak -h
usage: cloak [-h|--help] [-l|--lhost "<value>"] [-p|--lport <integer>]

             generate secure stagers

Arguments:

  -h  --help   Print help information
  -l  --lhost  host for Cloak to listen on. Default: 127.0.0.1
  -p  --lport  port for Cloak to listen on. Default: 8080
```