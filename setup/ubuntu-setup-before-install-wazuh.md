# ubuntu setup before installing Wazuh

## update ubuntu

first I have opened the terminal and run:

- sudo apt update

- sudo apt upgrade -y

## check ubuntu version

# command: 

- lsb_release -a

-----This checks the ubuntu version------

why i checked the ubuntu version ? 

Ans: becuase only 2 or 3 versions of software compatible with the wazuh manager index and dashboard.

## check ip address

- Command : ip addr/ifconfig/ip address

## check internet Connectivity

-Command : ping -c 4 google.com 

It's checks the network connectivity by sending four raw packets to google's ip and get them back. that's mean our internet is working properly.


## next step

I checked the ubuntu it's properly running on my vm. and i checked all the things are working properly
and then

i started downloading the wazuh in ubuntu
