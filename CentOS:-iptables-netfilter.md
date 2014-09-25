Filters: IP addresses, protocols (tcp, udp, icmp) and ports (22, 80, 443, 8080)

INPUT - All packets destined for the host computer. 

FORWARD - All packets neither destined for nor originating from the host computer, but passing through (routed by) the host computer. This chain is used if you are using your computer as a router. 

OUTPUT - All packets originating from the host computer.

Rules are added in a list to each chain. **A packet is checked against each rule in turn, starting at the top,** and if it matches that rule, then an action is taken such as accepting (ACCEPT) or dropping (DROP) the packet. DEFAULT POLICY (if none of rules matched). So, the structure is: **iptables -> Tables -> Chains -> Rules.** This is defined in the following diagram.

1. **iptables -P INPUT ACCEPT** If connecting remotely we must first temporarily set the default policy on the INPUT chain to ACCEPT otherwise once we flush the current rules we will be locked out of our server.

2. **iptables -F** We used the -F switch to flush all existing rules so we start with a clean state from which to add new rules.

3. **iptables -A INPUT -i lo -j ACCEPT** Now it's time to start adding some rules. We use the -A switch to append (or add) a rule to a specific chain, the INPUT chain in this instance. Then we use the -i switch (for interface) to specify packets matching or destined for the lo (localhost, 127.0.0.1) interface and finally -j (jump) to the target action for packets matching the rule - in this case ACCEPT. So this rule will allow all incoming packets destined for the localhost interface to be accepted. This is generally required as many software applications expect to be able to communicate with the localhost adaptor.

4. **iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT** This is the rule that does most of the work, and again we are adding (-A) it to the INPUT chain. Here we're using the -m switch to load a module (state). The state module is able to examine the state of a packet and determine if it is NEW, ESTABLISHED or RELATED. NEW refers to incoming packets that are new incoming connections that weren't initiated by the host system. ESTABLISHED and RELATED refers to incoming packets that are part of an already established connection or related to and already established connection.

5. **iptables -A INPUT -p tcp --dport 22 -j ACCEPT** Here we add a rule allowing SSH connections over tcp port 22. This is to prevent accidental lockouts when working on remote systems over an SSH connection. We will explain this rule in more detail later.

6. **iptables -P INPUT DROP** The -P switch sets the default policy on the specified chain. So now we can set the default policy on the INPUT chain to DROP. This means that if an incoming packet does not match one of the following rules it will be dropped. If we were connecting remotely via SSH and had not added the rule above, we would have just locked ourself out of the system at this point.

7. **iptables -P FORWARD DROP** Similarly, here we've set the default policy on the FORWARD chain to DROP as we're not using our computer as a router so there should not be any packets passing through our computer.

8. **iptables -P OUTPUT ACCEPT** and finally, we've set the default policy on the OUTPUT chain to ACCEPT as we want to allow all outgoing traffic (as we trust our users).

9. **iptables -L -v** Finally, we can list (-L) the rules we've just added to check they've been loaded correctly. 

## Some practical examples

A list of common iptables administration tasks. 

Before changing iptables rules, **make a backup**:

* `iptables-save > $HOME/iptables_$(date +"%m_%d_%y-%H-%M-%N").txt`

### Show current iptables setup 

* `-L, --list. List all rules in the selected chain.  If no chain is selected, all chains are  listed.`
* `-v, --verbose. Verbose output` 
* `-n, --numeric. Numeric output`
* `--line-numbers Shows line numbers in the chains`

Examples:

* show entire configuration `iptables -L -v -n` 
* show configuration for INPUT chain `iptables -L INPUT -v -n`  (or FORWARD/OUTPUT)
* show nat table `iptables -t nat -L -n -v`

### Managing iptables

You can manage either iptables rules or chains.

Rules


* Append rules to the bottom of the chain `iptables -A chain`
* Insert in chain as rulenum (default at the top or 1) `iptables -I chain [rulenum]` 
* Replace rules with rules specified for the rulnum `iptables -R chain rulenum`
* Delete rules matching rulenum (default 1) `iptables -D chain rulenum`
* Delete matching rules `iptables -D chain`

Chains

* Create a chain `iptables -N new_chain`
* Edit a chain `iptables -E new_chain old_chain`
* Delete a chain `iptables -X old_chain`


`service iptables save`



### Manage iptable rules

2 ways to manage the rules:

**Using iptables file itself**

*  
*
*

Practical example: