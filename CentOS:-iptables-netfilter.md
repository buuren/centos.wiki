**iptables **is a command line utility for configuring Linux kernel firewall implemented within the Netfilter project.

_INPUT_ - All packets destined for the host computer. 

_FORWARD_ - All packets neither destined for nor originating from the host computer, but passing through (routed by) the host computer. This chain is used if you are using your computer as a router. 

_OUTPUT_ - All packets originating from the host computer.

Rules are added in a list to each chain. **A packet is checked against each rule in turn, starting at the top,** and if it matches that rule, then an action is taken such as accepting (ACCEPT) or dropping (DROP) the packet. DEFAULT POLICY (if none of rules matched). So, the structure is: **iptables -> Tables -> Chains -> Rules.** This is defined in the following diagram.
 
## Some practical examples

A list of common iptables administration tasks. 

Before changing iptables rules, **make a backup**:

* `iptables-save > $HOME/iptables_$(date +"%m_%d_%y-%H-%M-%N").txt`

### Show current iptables setup 

* `-L, --list`List all rules in the selected chain.  If no chain is selected, all chains are  listed.
* `-v, --verbose` Verbose output
* `-n, --numeric` Numeric output`
* `--line-numbers` Shows line numbers in the chains`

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