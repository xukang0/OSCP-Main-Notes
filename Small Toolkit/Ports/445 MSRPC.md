[[RPCClient]]
# Null session RPC
```dataviewjs
const page = dv.page("Synced OSCP Notes/Top/Active Machine");const ip = page?.IP ?? "NO IP FOUND";

const command = `rpcclient -U "" -N ${ip}`;

dv.paragraph("```bash\n" + command + "\n```");
```
```dataviewjs
const page = dv.page("Synced OSCP Notes/Top/Active Machine");const ip = page?.IP ?? "NO IP FOUND";

const command = `rpcclient -U '%' ${ip}`;

dv.paragraph("```bash\n" + command + "\n```");
```
#### Domain user creds login
```
rpcclient -U 'DOMAIN/USER%PASS' <DC_IP>
```

```
rpcclient> enumdomusers
```

```
rpcclient> queryuser 0x1f4
```

|                           |                                                                    |
| ------------------------- | ------------------------------------------------------------------ |
| `srvinfo`                 | Server information.                                                |
| `enumdomains`             | Enumerate all domains that are deployed in the network.            |
| `querydominfo`            | Provides domain, server, and user information of deployed domains. |
| `netshareenumall`         | Enumerates all available shares.                                   |
| `netsharegetinfo <share>` | Provides information about a specific share.                       |
| `enumdomusers`            | Enumerates all domain users.                                       |
| `queryuser <RID>`         | Provides information about a specific user.                        |
| `querygroup <RID>`        | Provides information about a specific group                        |

# Brute Forcing User RIDs
```dataviewjs
const page = dv.page("Synced OSCP Notes/Top/Active Machine");

const KaliIP = page?.["KALI IP"] ?? "NO KALI IP FOUND";
const IP = page?.IP ?? "NO IP FOUND";const discoveredDomain = page?.["Discovered Web Domain"] ?? "NO DOMAIN FOUND";

const command = `impacket-samrdump ${IP}`;

const button = dv.container.createEl("button", {
    text: command
});

button.style.cssText = `
    font-family: monospace;
    font-size: 0.85em;
    padding: 2px 6px;
    border: 1px solid var(--background-modifier-border);
    border-radius: 4px;
    background: var(--code-background);
    color: var(--text-normal);
    cursor: pointer;
`;

button.addEventListener("click", async () => {
    try {
        await navigator.clipboard.writeText(command);
        button.textContent = "Copied!";
        setTimeout(() => button.textContent = command, 250);
    } catch {
        button.textContent = "Copy failed";
    }
});
```

---

# Net RPC Cmds
# 1. Enumerate domain users

List domain users

```
net rpc user -U 'DOMAIN/USER%PASSWORD' -S DC_IP
```

View information about a specific user

```
net rpc user info USERNAME -U 'DOMAIN/USER%PASSWORD' -S DC_IP
```

# 2. Enumerate domain groups

List domain groups

```
net rpc group -U 'DOMAIN/USER%PASSWORD' -S DC_IP
```

List members of a specific group

```
net rpc group members "Domain Admins" -U 'DOMAIN/USER%PASSWORD' -S DC_IP
```

Other useful groups to enumerate:

```
net rpc group members "Domain Users" -U 'DOMAIN/USER%PASSWORD' -S DC_IP

net rpc group members "Domain Admins" -U 'DOMAIN/USER%PASSWORD' -S DC_IP

net rpc group members "Enterprise Admins" -U 'DOMAIN/USER%PASSWORD' -S DC_IP

net rpc group members "Account Operators" -U 'DOMAIN/USER%PASSWORD' -S DC_IP

net rpc group members "Backup Operators" -U 'DOMAIN/USER%PASSWORD' -S DC_IP

net rpc group members "Server Operators" -U 'DOMAIN/USER%PASSWORD' -S DC_IP
```

Important: `net rpc group members` enumerates domain group membership. It is not the same as enumerating local groups on a member machine.

# 3. Enumerate shares

For share enumeration, use `net rpc`'s share command:

```
net rpc share list -U 'DOMAIN/USER%PASSWORD' -S TARGET_IP
```

# 4. Password operations

Change a domain user's password

```
net rpc password USERNAME 'NewPassword123!' \
-U 'DOMAIN/ADMINUSER%ADMINPASSWORD' \
-S DC_IP
```

Here:

- `USERNAME` = account whose password you want to change.
- `DOMAIN` = AD domain.
- `ADMINUSER` = account performing the operation.
- `DC_IP` = Domain Controller IP.

Requires appropriate password-change or reset permissions.

# 5. Group membership operations

Add a user to a domain group

```
net rpc group addmem "GROUPNAME" USERNAME \
-U 'DOMAIN/ADMINUSER%ADMINPASSWORD' \
-S DC_IP
```

Remove a user from a domain group

```
net rpc group delmem "GROUPNAME" USERNAME \
-U 'DOMAIN/ADMINUSER%ADMINPASSWORD' \
-S DC_IP
```

These operations require sufficient permissions over the group.

# 6. Account operations

Create a domain user

```
net rpc user add USERNAME PASSWORD \
-U 'DOMAIN/ADMINUSER%ADMINPASSWORD' \
-S DC_IP
```

Delete a domain user

```
net rpc user delete USERNAME \
-U 'DOMAIN/ADMINUSER%ADMINPASSWORD' \
-S D
```