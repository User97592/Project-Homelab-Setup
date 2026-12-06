# Project: Homelab Setup

> I used generative AI to help me create this project documentation. Specifically I used it to help with formatting and readability. The ideas and project presented here are my own.
>
> *My own personal, tangential commentary will be italicized.*

## 1. Project Overview & Objective

**Goal:** Set up an Optiplex 9020 PC for use as a personal homelab server. Setup and install a WiFi card, and setup and install Docker.

**Hardware:** Optiplex 9020 Workstation, TP-Link AX3000 Wi-Fi 6 Bluetooth 5.3 PCIe Adapter

**Software/Tools:**
- Debian 13 Command Line
- Risk of Rain 2 Soundtrack
- Project Wingman soundtrack
- Super Mario Galaxy soundtrack

> *These are my three favorite video game soundtracks of all time. Risk of Rain being my top choice and, in my opinion, the best soundtrack in a game I've ever heard.*

Post-Project Summary:
[I took a hand-me-down work PC with a dead hard drive and no internet connection and breathed new life into it. I replaced its SSD, installed a Wi-Fi card, installed Debian twice (I fucked up the first time), and then got into the software side. I set up SSH on the PC so I could work on it without keeping a keyboard and monitor attached to it at all times. I then set the PC's IP address to a static one, which took a long time but I figured it out. Setting the IP address that way broke DNS, so I had to fix that in a config file as well. Then I used Docker's official website documentation to install the Docker engine.]
[Topics covered include OS installation, a bit of hardware, SSH, DHCP, DNS, config files (but only a little bit), and Docker (also only a little bit).]
[I plan to delve into docker properly later on, but this project is meant to ensure that I *can* use Docker.]

### Project Steps

1. Install Wi-Fi card hardware
2. Install Wi-Fi card software
3. Make sure Wi-Fi works
4. Debian Check-up and update
5. Installing Docker

> *I wrote these steps at the start of the project. If something goes wrong we may need more steps.*
>
> *Also, I have no idea who is going to read this project file. It could be anyone from a potential employer to someone who's completely new to github and Docker.8
> 
> *Because of this, I will be spending quite a bit of time explaining computing concepts. For example, this project write-up has a very sarcastic explanation of SSH.*
> 
> *I don't mean to insult anyone's intelligence. These explanations are for me to keep my knowledge up, and to try to make sure as many people as possible can understand what I'm doing.*

## 2. Installing Wi-Fi Card Hardware

This was, overall, pretty simple. The PC is a Dell Optiplex 9020. The card itself fit in a PCIe x1 slot on the motherboard. The antennae were easy to screw in and position.
I did have some trouble with the internal cable. It goes from the card itself to a INT_USB slot on the motherboard. The INT_USB slot end of the cable had a rectangular bit on the side, meant to keep the cable secure in the socket once mounted. However, its size made it impossible to plug in the cable in the first place. Because it was around 10PM that night, I immediately chose a destructive path. I got my hands on some rather big pliers (double check if they're called pliers) and snapped the plastic piece off of the cable. I doubt my warranty survived. But, it did work. The cable fits. Now it's time to get the software ready. I'll come back once there's an update to tell about.



## 3. Installing Wi-Fi Card Software

I have not powered on the Optiplex for a hot minute. College schedule, recently getting hired and my own laziness make a nasty combo. Now, it's worth noting that this PC has Debian 13 installed on it with no GUI. I set it up this way on purpose to force myself to learn more about server management, command line and hopefully SSH down the line.

What's more important for right now is that I set it up this way in, perhaps, August or September? I don't exactly remember when. I also don't remember my login or password, and I can't find it written down anywhere for my life. So now I need to go find the USB stick I set up to install Debian with.


### 3.1. Re-Installing Debian 13

I've installed Debian a few times now. Once on the Optiplex and several other times on virtual machines. For me, it's pretty straightforward. Pretty much all the default options will get me where I need to go, in most cases.

Now, in "Configure the network", I see two network interfaces. They are labeled:
eno1: Intel Coeporation Ethernet Connection I217-LM
wlp4s0: MEDIATEK Corp. MT7922 802.1ax PCI Express Wireless Network Adapter (wireless).

Turns out selecting the Wireless interface just let me plug-and-play and get on my home Wi-Fi.

After installing only the core system utilities and the SSH server (so I can SSH into it on other devices), I'm greeted with the minimalist command line that I've come to enjoy.

> *Remember that bit about SSH, it'll get important pretty soon.*

The command "ip a" (short for "ip address") shows me I have an IP address on my network. In my case it's a standard 192.168 address, because that's the IP address your device will get when it's on a normal home network. Having this knowledge alone has convinced several of my friends that I'm a computer wizard hacker man.

> *Side tangent time! Let's talk about Linux distros. Why did I choose Debian? It's for several reasons.*
>
> *First, I already have the file and the bootable USB for it. The setup took maybe 20 minutes because I didn't have to get the iso file and make the bootable USB, and that time is even with me almost ruining the entire operating system.*
>
> *Second, Debian fills a very important role within Linux distros. It's incredibly stable and comes with almost no extra frills. That's why people made Ubuntu from copying and modifying a version of Debian. In fact, there are hundreds of distros made from Debian for this exact reason.*
>
> *Third, I use Linux Mint all the time for my own personal stuff, like gaming. Mint comes from Ubuntu, which comes from Debian. Because of this, Mint has a lot of things borrowed from Debian, especially command-line and terminal stuff. That's important because as of right now the server is only a command-line. The familiarity will definitely come in handy for me.*
>
> *Fourth, I've already installed Debian plenty of times. It's straightforward and easy compared to many Linux distros and especially to Windows and Mac.*

## 4. Final Check-up Before Building a Dock

I could simply start with installing docker and finish this project write-up, but I'd like to be ever so slightly more careful than that. Before getting started, I want to make sure:
1. Internet works
2. I can access root
3. I can SSH into the Optiplex
4. The homelab PC gets a static address
5. Check some local system stuff

### 4.1. Does the Internet work?

I do have an IP address, as established earlier. This means the PC and the router can communicate with each other. This is very good but I'm going to need a bit more. I need the PC to be able to communicate with the wider internet. The best way to test this is with a network admin's best friend: the ping command.

So, pinging 1.1.1.1 (Cloudflare) like so:

```bash
ping -c 4 1.1.1.1
```

will give us this:
```bash
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=251 time=21.5 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=251 time=18.2 ms
64 bytes from 1.1.1.1: icmp_seq=3 ttl=251 time=29.3 ms
64 bytes from 1.1.1.1: icmp_seq=4 ttl=251 time=22.3 ms

--- 1.1.1.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 18.246/22.834/29.306/4.031 ms

```

The results are saying how much data is coming back from 1.1.1.1, and wouldn't you know it, that's the exact amount I sent to them. That's enough to tell me that I can go out to the internet and back on this PC.

>*Today's Tangent Time is targeted towards technical trainees.*
>
>*The ping command is one of the first things I learned when I was taught about Linux.*
>
>*What ping does is pretty simple. It sends out some stuff to an address, and waits for whatever lives there to send that same stuff back to you.*
>
>*That function alone has saved me many times throughout college and other projects like this.*
>
>*Also, Cloudflare is a big tech company that does a lot of stuff, but one of them is having 1.1.1.1 publicly available for DNS reasons. I can ping it all day every day and it won't really do anything to their system or mine. So it's a safe address to practice pinging with.*


### 4.2. Can I act as root?

When I installed Debian I accidentally left the root password blank. This means that, by default, I'm not going to be running around as root to do my important commands. Instead, I'll be using the sudo (superuser do) modifier when I need to. Sudo tells Debian to treat the one specific command like it's coming from root, even if it's not. Usually this comes with a password authentication.

I tested whether or not sudo works by running:

```bash
sudo whoami
```

If sudo works, this command returns "root". Otherwise, it returns whatever account name you're using sudo from.

In my case, it returned "root". So, we're all good there. Root access or sudo, whichever you use, gets important when you start messing around with Docker, which is exactly what I'm going to be doing.


### 4.3 Remote Control my PC

In the 1950s, God said "let there be computers", and so it was.

Then, God said "let there be two computers connected by a wire, and let them communicate with each other", and thus ARPANET was born.

Then, God said "let there be two computers connected by a wire, but take out the wire and put the two computers on entirely different networks, and also put one of them in the most dangerous coffee shop internet you've ever seen", and so it was. People got to work solving this problem, and we got things like Telnet and remote shell. These solved the different networks and the no wire part, but it wasn't safe. Enter the mind of Tatu Ylönen. This madman made an encrypted version of remote shell.

This bad boy came to be known as Secure Shell, or SSH. It was made specifically to make a secure connection from your computer to another computer in a different network, while one or both computers are in unsafe networks. Coincidentally, it's also the undisputed best way to remote control a Linux server. It's so good that no one's made a widespread replacement for it since it was released in 1995, 31 years ago. People have instead been improving it for 31 entire years.

So naturally, that's what I'm going to be using.

As of now, there's a monitor and keyboard connected to the homelab PC. I don't want to keep it that way. I'd rather open up the laptop I'm typing on, or the PC I mentioned in the Android website self-hosting project, open up the terminal and remote control my server from there. A lot of real businesses run their own servers this way as well.

The most basic version of the ssh command looks like this:

```bash
ssh username@123.456.789.0
```

> *Fun fact: There's nothing at 123.456.789.0. IPv4 addresses can't have any numbers above 255, so for our example, it's a substitute for a real IP address.*

Remember back when I installed Debian on the PC and said that the SSH server will get important soon? This is when it gets important. If I didn't install that earlier I wouldn't be able to use ssh on the server. That would mean I'd need to keep a keyboard and monitor attached to the homelab PC all the time, and I don't want to do that. In fact, that's specifically what I'm trying to avoid.

All that to say, I did some off-screen testing and SSH works now. Yippee!

> *Hey kids! My full IP address is 127.192.168.25*
>
> *Go on, hit me with your best malware! I dare you!*

### 4.4 Making my PC Stop Accidentally Moving

While we're on the topic of SSH and not needing a monitor, it's time to talk about IP addresses and how your home network works. Normally, whenever a device like your phone, anything vaguely labeled "smart", any Apple product, or a computer connects to your network, the router gives it a private IP address. This lets it talk to the router, and the router talks to the rest of the internet on behalf of the device. In reality, what the router does is more complex, but that's a topic for another time.

The thing is, the IP address you get from your router is randomized. This is called DHCP. The homelab PC currently uses DHCP beause that's the default for everything on my home network, and probably yours too. For any normal device, this is perfectly fine. However, the homelab server is not a normal device. I need to access it via SSH regularly, and in order to get to it by SSH I need to know its IP address. With DHCP on for the PC, it's not unlike me trying to visit my friend's house, but they live in a different house every day. I need to give them one house, which means one IP address.

> *Just want to address a security concern here. DHCP is a security measure that I'll be disabling for the sake of my own convenience. However, it's okay in my case, because everything in my home network uses a private IP address. These addresses don't go out to the internet, they only work with the router and with each other. This is perfect for my needs. This is also why pretty much any home network will have 192.168.x.x IP addresses. Since none of them go to the internet, having the same numbers doesn't cause any problems.*
>
> *TL;DR, a static IP address is not really a security issue as long as your network is safe.*

In order to set a static IP address on my PC, I need to do a fancy magic spell called a DHCP reservation. This basically means I tell the router: "When my homelab PC asks you for an IP address, you can assign it any address you want as long as it's 123.456.789.0"

With that, I'm going to go log on to my home network router and do the fancy magic spell. I'll be back once there's more to report on.


What's good, kids. I'm back. It's actually been quite a while since I wrote the last part. I can't log in to the router, so I'm going to instead do a different bit of trickery known as brainwashing the PC.

Linux PC's come with instructions in the form of text files. The thing that my homelab uses is a networking configuration file. In Debian, that's stored in /etc/network/interfaces.

This tells the PC to set its own IP address on the network instead of asking the router for one. There is a potential problem, however. On any router with DHCP going, there's a range of addresses it can give. The average private home wifi has 254 addresses available, total. The router might be able to choose randomly from all 254 of these addreses, or only half, or maybe fewer. Since I can't get into my router, I can't see the DHCP settings, and thus I can't see what exactly the range is. So, in this case, it's time to go gambling.

I'm going to pick an address, tell the homelab PC to only pick that one when it's on the WiFi, and then start gambling. Since the static address comes from the PC and not the router, there's a risk of the router assigning the same address to another device. I'm going to research a plan to deal with this, but for right now I'm going to pick an address not in use right now and hope the router doesn't decide it's my time, anytime soon.

I'm going to paste the text from the config files into the config folder so you can see what it looks like.



> *If you try this at home, please do the DHCP reservation on the router if it's at all possible.*


## 5. Building a Dock
It has been a fat minute since I've written here, yet again. But now I'm working on installing docker. Since I'm basically on a fresh debian install, I'm going to be pulling my docker install steps from Docker's website, which tells me how to install Docker on a fresh debian box.
https://docs.docker.com/engine/install/debian/

Fortunately for me, the website lists its own steps. Here we go.

### 5.1 The part of the zombie movie where we search the building and find no zombies
Probably not a great title but I'm keeping it because it's my project write-up and I can do what I want. This step involves removing any duplicate or outdated packages so that Docker can install correctly. Hence the zombie metaphor in the section title.

The website even gives us the command for it:
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-doc docker-buildx podman-docker containerd runc | cut -f1)

Because I haven't really done anything with my Debian machine yet, there weren't any conflicting packages to uninstall. I can safely move on to the next part now.

### 5.1 Turns out paralyzing my PC has downsides
The long and short of it is that DNS isn't working. The only time I messed with DNS was when I put the homelab PC on a static IP address.

I know this because the next step in installing the docker engine on the homelab is the following two commands:
sudo apt update
sudo apt install ca-certificates curl

sudo apt update is pretty straightforward. It goes and finds all the updates for the things installed on your machine.

sudo apt install ca-certificates curl is also not terribly complex. Curl is used to get data from computers using URLs. Normally these computers are servers.

The thing is, both of these commands depend on DNS working. The updates for Debian usually come from servers hosted by the people who maintain Debian, and the certificates for curl also seem to come from Debian's servers, based on the error messages.

The error messages all say "Temporary failure resolving 'deb.debian.org'". I'll explain what DNS does in a minute but I'm first going to solve the problem. I know the only time I could have messed with DNS was when I put the PC on a static IP.

Now, just saying "DNS isn't working" is all well and good, but we need to get more specific.

I know that internet connection works because I can ping the internet. On top of that, the config file I wrote for the network interface is also fine. It has two nameservers listed: one that goes to my ISP and another that goes to Cloudflare. I know I didn't mess up the router because I can't actually do anything with the router unless I unplug it. I'm going to go do some research and tell you, dear reader, what I find.

I'm back. As far as I can tell, the mistake definitely happened when I switched the homelab PC over to a static IP. I set up the config file correctly, but I think there was another config file that needs to be set up for DNS to work.

I found the file. It's called "/etc/resolv.conf". Looks like it's auto generated whenever the PC boots because it expects DHCP, and because DNS settings normally come from DHCP on the router instead of the config file on the computer, the file is empty. The homelab has no idea where to go to translate a website name to an actual computer-readable address.

Therefore, the fix is to write the correct information into "/etc/resolv.conf".

> *I'm tired right now so I'm going to paste here what I put into the file, and then go back and actually make the files in the config folder later*
> *nameserver 192.168.0.1\n
>  nameserver 1.1.1.1\n*
>

> *Update: I pasted the text into a file in the config folder. Wheee!*

And with that, DNS works again! Time to go install the docker engine!

### 5.1 I Would Have Been Your Daddy

I couldn't think of a title so I went with the Halo reference.

The idea behind this last part is that it's really just "sudo apt install docker" with some extra steps. I had to look this up to see how it works but I'll relay the basics here.

Whenever you "sudo apt install" anything, apt (Advanced Package Tool) looks at a list of available packages. Before running the instructions from Docker's website, that list was a bunch of packages for Debian that was already on the machine. Installing docker engine needs us to tell apt to look at Docker's website as well. That's what the following commands do. The GPG key is used for authorization so Docker's systems will let me install docker engine. 

```bash
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```


Then the next part is the sudo apt install. Since apt now knows to look around in Docker's list of packages as well as the local one for Debian, the install works.

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

The install worked for me. No error messages or anything. That's quite satisfying after the mess of DNS and config files from earlier (editing two config files but it was my first time). Now for the last step, actually double checking that it works. The last three commands use systemctl to check the docker program's status, turn it on and then run a demo image named "hello world".

```bash
 sudo systemctl status docker
 sudo systemctl start docker
 sudo docker run hello-world
```

Here's what the "hello-world" docker command gave me:

```bash
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4f55086f7dd0: Pull complete 
d5e71e642bf5: Download complete 
Digest: sha256:1e4c05b897a751332ce85c7e9449da2d93514ea2dea6dbb0e2753c9e949b2bfa
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```


And with that, the project is done! I'm going to put the big summary up at the top of the document now. Thanks for sticking with me all the way through three hundred something lines of this text file!

### Accessing / Unpacking the Files

[Describe how the project files were moved, extracted, or accessed.]

```bash
# Example commands
```

> *[Optional note about what you discovered while preparing the files.]*

## 4. Configuring the System / Script

### What the Script / Setup Does

- [Describe the primary action]
- [Describe any required paths, variables, or dependencies]
- [Describe the end result]

### Creating the Configuration / Script

```bash
# Example bash script or command block
```

## 5. Accessing and Testing

[Explain how the project was started or accessed.]

```bash
# Example command to run the project
```

### Checking the Results

[Explain what success looks like and how you verified it.]

> *[Optional personal reaction, issue, or observation while testing.]*

## 6. Challenges & Solutions

### Problem

[Describe the main issue or challenge encountered.]

### Solution

[Explain the fix that solved the problem and why it worked.]

```bash
# Example command or configuration change
```

### Testing the Fix

[Describe how the fix was validated.]

## 7. Conclusion

Here's what I did in this project:

### Environment Preparation & Setup

- [Bullet point summarizing setup work]
- [Bullet point summarizing configuration work]

### File Management & Preparation

- [Bullet point summarizing file acquisition or extraction]
- [Bullet point summarizing organization or access steps]

### Configuration & Automation

- [Bullet point summarizing the script or system setup]
- [Bullet point summarizing any automation or improvements]

### Testing

- [Bullet point summarizing validation steps]
- [Bullet point summarizing final outcome]

