# Final Project deliverable 1


# Linux File and Directory Commands


---

## 1. Web Servers and Web Server Applications

### What is a web server?
Software (such as Apache) web servers operate on computers and receive requests from clients (typically web browsers) using communication protocols such as HTTP and/or HTTPS. Upon receiving a user’s request to view a website, a web server will analyze this and then respond by sending back relevant information such as HTML, CSS, and image or application files.

### Web Server Applications

| Application Name | Definition | Project Website / Download | Supported Operating Systems | Latest Stable Version |
| :--- | :--- | :--- | :--- | :--- |
| **Apache HTTP Server** | An adaptable and open-source web server application which also has the added functionality of supporting `.htaccess` files to further customize a server. | [httpd.apache.org](https://httpd.apache.org/) | Linux, Windows, macOS, Unix/BSD | `2.4.66` |
| **Nginx** | A highly effective open-source web server and reverse proxy. As it utilizes an event-driven model, it is particularly good at efficiently managing large levels of network traffic, as well as static content. | [nginx.org](https://nginx.org/) | Linux, Windows, macOS, FreeBSD | `1.28.2` |
| **Caddy** | A relatively new, open-source Go language web server. It has easy-to-understand configuration and can automatically generate HTTPS connections. | [caddyserver.com](https://caddyserver.com/) | Linux, Windows, macOS, BSD | `2.10.2` |
| **Microsoft IIS** | Microsoft’s web server (Internet Information Services) is integrated within Windows and can be used to host websites as well as ASP.NET web applications. | [iis.net](https://www.iis.net/) (Enabled via Windows Features / Server Manager) | Windows, Windows Server | `10.0` (Integrated within Windows 10/11 & Windows Server 2016–2025) |

---

## 2. Virtualisation and Virtual Machines

### What is virtualisation?
Virtualisation is used to create "virtual" replicas of physical components such as servers, operating systems, and networks. Rather than only one computer being able to utilize a single operating system, virtualisation enables several independent virtualised environments to simultaneously make use of the same physical equipment.

### What is VirtualBox?
VirtualBox is an open-source, type 2 hypervisor which can be installed onto an existing operating system. It can be used to build, set up, and operate virtual machines.

### What is a virtual machine?
A virtual machine is essentially a simulated computer. Within it there exists a virtual central processing unit (CPU), random access memory (RAM), hard disk, and network card. This means that an operating system can be installed and independently operated upon a virtual machine, separate to a user’s main computer.

### Host Machine vs. Guest Machine
* **Host Machine:** The physical computer (and main operating system) which executes virtualisation software (such as VirtualBox) and has access to the computer hardware.
* **Guest Machine:** The virtual machine which is hosted within a host machine’s virtualisation software. Within this virtual machine an operating system can also be installed.

---

## 3. Operating System and Security

### What is Debian?
Debian is a popular open-source Linux operating system distribution. It is well recognized for being secure and stable, as well as providing users with access to a wide variety of software which can be installed using the apt package management tool. Many Linux distributions, including Ubuntu, are derived from Debian.

### What is a firewall?
A firewall is part of a computer’s network security. It may be either software or hardware and analyses both incoming and outgoing data. It can then prevent or allow data packets to pass depending upon a series of security guidelines.

### What is SSH?
SSH (Secure Shell) is a network protocol which enables a user to securely interact with and control a remote computer even across an insecure network. All data transmitted between the client and server is encrypted. As such, it is commonly used for remote command-line control of Linux servers.

---

## 4. Networking

### What is an IP address?
Each device on a network has a unique IP (Internet Protocol) address. This allows data to correctly be transmitted to and from designated devices.

### What is a network mask?
Alongside an IPv4 address, a network mask is a 32-bit number which divides an address into two sections: one for a network and one for individual devices. For instance, a network mask of 255.255.255.0 demonstrates that the first 3 octets define a network and the last octet identifies specific devices on this network.

### What is a port?
Within a computer network, ports are numbered from 0 to 65535. They are used to specify to which application or service on a device data should be sent. Often port 22 is used for SSH, port 80 for HTTP, and port 443 for HTTPS.

### What is port forwarding?
Port forwarding is a process which re-routes data destined for a given IP address and port on one computer or router to a different IP address and port on another computer. For instance, it can be employed to re-direct data to a web server or SSH service which is operating within a VirtualBox guest virtual machine from a host machine.

### What is localhost?
localhost is a hostname which points to the precise computer or device which is currently being used. It is frequently utilized by developers to locally test web and network-related applications without requiring an external internet connection.

### What is 127.0.0.1?
**127.0.0.1** is a default IPv4 loopback address. Data sent to this address does not actually transmit out of a device’s network interface. Rather, it is immediately returned to the device and is equivalent to accessing **localhost**.

---

## 5. Version Control

### What is Git?
Git is a form of version control which records the evolution of files and source code. It enables people to save versions of their work and develop new features within branched-off sections of code. Changes can be combined and also rolled back to previous versions where necessary.

### What is GitHub?
GitHub is an online cloud-based service which is used to host Git. In addition to remote code storage, it facilitates teamwork through features such as pull requests, issue logging, and exploration of a project’s version control history. It also supports the hosting of documentation using a Markdown file format.

---

## 6. Tutorial Information and Further Research

While studying the project tutorial, I noted down and investigated further information and procedures which initially were unclear to me. These included:

### VirtualBox NAT and Bridged Networking
Initially, I was confused as to why my host machine was unable to automatically browse to a virtual machine which had internet access. Investigation of VirtualBox networking options showed that **NAT (Network Address Translation)** places a guest virtual machine behind a virtual router. Thus, while this allows a VM to access the internet, if a user wishes to access the VM from their host machine they must manually establish port forwarding. Alternatively, a **Bridged Adapter** links a virtual machine directly to a host machine’s physical network. It thereby receives its own IP address, just as a distinct physical device would from a router.

### Reverse Proxy
While investigating Nginx, I repeatedly encountered reference to it functioning as a "reverse proxy" as well as a web server. Whereas a forward proxy conceals a client’s identity from external sites, a **reverse proxy** is positioned in front of one or more servers. It receives client requests and then passes these on to the appropriate internal service. Advantages of employing a reverse proxy include enhanced security, the ability to implement SSL encryption, and improved load sharing.

## Table Reference for Question 1

* https://www.youtube.com/watch?v=-GjjvQHjI4o