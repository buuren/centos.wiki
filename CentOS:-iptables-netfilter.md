**iptables** is a command line utility for configuring Linux kernel firewall implemented within the Netfilter project.

On a high-level iptables might contain multiple tables. Tables might contain multiple chains. Chains can be built-in or user-defined. Chains might contain multiple rules. Rules are defined for the packets. So, the structure is: **iptables -> Tables -> Chains -> Rules.** 
 
http://static.thegeekstuff.com/wp-content/uploads/2011/01/iptables-table-chain-rule-structure.png

## iptables TABLES and CHAINS

IPTables has the following 4 built-in tables.

### Filter Table

Filter is default table for iptables. So, if you don’t define you own table, you’ll be using filter table. Iptables’s filter table has the following built-in chains.

* **INPUT** chain – Incoming to firewall. For packets coming to the local server.
* **OUTPUT** chain – Outgoing from firewall. For packets generated locally and going out of the local server.
* **FORWARD** chain – Packet for another NIC on the local server. For packets routed through the local server.

### NAT table

Iptable’s NAT table has the following built-in chains.

* **PREROUTING** chain – Alters packets before routing. i.e Packet translation happens immediately after the packet comes to the system (and before routing). This helps to translate the destination ip address of the packets to something that matches the routing on the local server. This is used for DNAT (destination NAT).
* **POSTROUTING** chain – Alters packets after routing. i.e Packet translation happens when the packets are leaving the system. This helps to translate the source ip address of the packets to something that might match the routing on the desintation server. This is used for SNAT (source NAT).
* **OUTPUT** chain – NAT for locally generated packets on the firewall.

### Mangle table

Iptables’s Mangle table is for specialized packet alteration. This alters QOS bits in the TCP header. Mangle table has the following built-in chains.

* **PREROUTING** chain
* **OUTPUT** chain
* **FORWARD** chain
* **INPUT** chain
* **POSTROUTING** chain 

### Raw table

Iptable’s Raw table is for configuration excemptions. Raw table has the following built-in chains.

* **PREROUTING** chain
* **OUTPUT** chain

### iptables RULES

Some things to remember:

* Rules contain a criteria and a target.
* If the criteria is matched, it goes to the rules specified in the target (or) executes the special values mentioned in the target.
* If the criteria is not matached, it moves on to the next rule.

Following are the possible special values that you can specify in the target.

* ACCEPT – Firewall will accept the packet.
* DROP – Firewall will drop the packet.
* QUEUE – Firewall will pass the packet to the userspace.
* RETURN – Firewall will stop executing the next set of rules in the current chain for this packet. The control will be returned to the calling chain.

### Managing iptables

You can manage either iptables rules or chains.

Rules

* Append rules to the bottom of the selected chain `iptables -A INPUT/OUTPUT/FORWARD ...`
* Insert in selected chain as rulenum (default at the top or 1) `iptables -I INPUT/OUTPUT/FORWARD 1/2/3/4/5/etc ...` 
* Replace rules with rules specified for the rulnum `iptables -R INPUT/OUTPUT/FORWARD 1/2/3/4/5/etc ...`
* Delete rules matching # of rule (default 1) `iptables -D INPUT/OUTPUT/FORWARD 1/2/3/4/5/etc ...` or delete specific rule `iptables -D INPUT/OUTPUT/FORWARD --dport 80 -j DROP`

Chains

* Create a chain `iptables -N new_chain`
* Edit a chain `iptables -E new_chain old_chain`
* Delete a chain `iptables -X old_chain`
* Default policy for a chain `iptables -P INPUT DROP`

***

## Some practical examples

Before changing iptables rules, **make a backup**:

`iptables-save > $HOME/iptables_$(date +"%m_%d_%y-%H-%M-%N").txt`

To restore saved configuration:

`iptables-restore -c < iptables_DATE.txt`

### Erase all current rules (blank list, everything is allowed)

* `iptables -F` #Flush aka delete all rules in all chains
* `iptables -X` #Delete all chains
* `iptables -Z` #reset counters

### Basic configuration:

1) Setting default filter policy (If a packet doesn't match any of the rules in a relevant chain, it will match the default policy and will be handled accordingly)

* `iptables -P INPUT DROP`
* `iptables -P OUTPUT DROP`
* `iptables -P FORWARD DROP`

2) Allow traffic in localhost interface

* `iptables -A INPUT -i lo -j ACCEPT`
* `iptables -A OUTPUT -o lo -j ACCEPT`

3) Strict SSH: allow incoming SSH traffic only from specific IP: 

* `iptables -A INPUT -p tcp -s $YOUR_IP -d $SERVER_IP --sport 513:65535 --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT`
* `iptables -A OUTPUT -p tcp -s $SERVER_IP -d $YOUR_IP --sport 22 --dport 513:65535 -m state --state ESTABLISHED -j ACCEPT`

4) drop all incoming packets with tcp-flag NONE

`iptables -A INPUT -p tcp --tcp-flags ALL NONE -j DROP`

5) anti-syn-flood attack (block new connections without any FLAGS (SYN, ACK, SYN-ACK)

`iptables -A INPUT -p tcp ! --syn -m state --state NEW -j DROP`

6) Make sure nothing comes or goes out of this box

* `iptables -A INPUT -j DROP`
* `iptables -A OUTPUT -j DROP`

Script: https://github.com/buuren/centos/blob/master/iptables_script.sh

7) Apply changes and restart:

`service iptables save` -> `service iptables restart`

### Show current iptables setup 

* `-L, --list`List all rules in the selected chain.  If no chain is selected, all chains are  listed.
* `-v, --verbose` Verbose output
* `-n, --numeric` Numeric output`
* `--line-numbers` Shows line numbers in the chains`

Examples:

* show entire configuration `iptables -L -v -n` or `iptables -vnL --line`
* show configuration for INPUT chain `iptables -L INPUT -vn --line` (or FORWARD/OUTPUT)
* show nat table `iptables -t nat -vnL --line`

### More stuff:

https://github.com/buuren/centos/blob/master/iptables_commands.sh