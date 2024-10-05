# Using RYU SDN via docker

Ryu Framework is The Software-defined networking written in python 3.9

**RYU NOT CURRENTLY MAINTAINED** is the cause you need to use python 3.9;

You may have problem installing python 3.9 on your linux, and Docker is answer;


## How to run

### use alias

setup alias add this line below to your `~/.bashrc` or `~/.zshrc` or just run in your terminal

```bash
alias ryu-manager="docker run -it --rm -v .:/run --net=host --name ryu arikato111/ryu"
```

run RYU

```
ryu-manager ryu.app.simple_switch_13
```

### Or run directly via docker command

```
docker run -it --rm -v .:/run --net=host --name ryu arikato111/ryu
```